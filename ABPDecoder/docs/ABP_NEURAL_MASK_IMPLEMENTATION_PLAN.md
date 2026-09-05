# PAC ABP 神经 α/β：动态 mask 方案评估与实现规格

日期：2026-09-05。

本文是后续代码改造的实施依据，不是已经完成改造的说明。路径 A 指 `D:/D_SCI_Research/PAC Code/Code/ABP_and_SCL_for_PAC_vs/ABPDecoder`，路径 B 指 `D:/D_SCI_Research/PAC Code/neural-min-sum-decoding`。A 负责真实 PAC ABP 前向译码和部署推理，B 负责参数模型、损失、反向传播和优化。

## 1. 决策结论

**用户最初提出的“为所有候选连接提供 α/β，每轮根据真实 H 使用 mask，再执行 C++ ABP”是可行的，适合作为第一版。** 不需要先换成节点嵌入，不需要先把高斯消元改成可微运算。

必须补全两点：

1. C++ 返回每轮 N 位码字域的软 LLR，不能只返回硬判决、信息比特、FER 或通过/失败标志。
2. 为 C++ 前向提供梯度接口。普通 DLL/ctypes/pybind 调用和文件交换不会自动保留 autograd 计算图；Python 收到数值后调用 `loss.backward()` 不会自动训练产生 α/β 的网络。

**推荐首版路线：全候选 α/β 参数表 + 真实动态 mask + C++ 完整训练前向 + 当前轨迹的 PyTorch 可微重放 backward。** 每次优化前向都使用当前参数重新运行排序、GE 和 Deg-2；只在同一次 backward 中固定刚刚观测到的离散轨迹。

这保留了“C++ 做实际译码”的分工。backward 需要在 Python 中重算消息运算以求导，存在额外训练成本；部署时全部使用 C++，不需要 Python/PyTorch。待梯度验证通过，再决定是否将 backward 迁移到 C++。

不要把两种独立问题混为一谈：

| 问题 | 可选方法 | 本文首版选择 |
|---|---|---|
| 用什么模型产生 α/β | 全局参数、全候选表、嵌入 MLP、图特征网络 | 全候选表，先共享所有迭代 |
| 怎样把 loss 的梯度传回参数 | 自动微分、轨迹重放、自定义 C++ backward、无梯度优化 | 自定义 autograd + PyTorch 轨迹重放 |

节点嵌入只改变第一项，不能替代第二项。

## 2. 动态 H 与可微性的准确解释

### 2.1 不需要对二进制 H 本身求导

对固定码和随机种子，每轮的图由当前 LLR 决定：

```text
L_t → SortLLR → GE → Deg-2 → H_t
(L_t, H_t, alpha_theta, beta_theta) → L_(t+1)
```

H 的 GF(2) 消元、整数索引、排序分支是离散的。这里 H 不是需要被梯度更新的浮点权重；可学习的是 α/β。

在输入/参数小扰动不改变排序、GE 分支、符号和最小值选择的邻域，执行路径固定，LLR 更新对 α/β 是可微的或分段可微的。反传可以沿当前路径经过乘法、减法、ReLU、求和以及 gather/scatter。

图改变时，新前向会执行新 mask，随后在新路径上反传。**动态连接不是整个网络无法训练的充分理由。**

### 2.2 这种梯度的边界

本文使用“当前执行分支的梯度”：不对 mask/排序索引求导，不为 GE 设计 straight-through estimator。严格离散路由在分支内部局部不变；在排序相等、符号为零、min 并列、ReLU 拐点等位置，导数可能不存在或需要约定。

ABP 图切换还可能造成输出不连续。因此不能宣称此方法完整优化了跨图跳变效应，也不能保证所得样本梯度是含跳变期望目标的无偏梯度。这是优化局限，不是实现不可行。以真实闭环验证集结果决定有效性。

必须区分：

- **本次前向的图固定后反传**：推荐做法；下一次前向重新选图。
- **一次导出旧图，整个训练始终使用旧图**：只能作为固定调度预训练，存在训练/部署分布偏移。
- **把每轮旧 LLR/min 值也全部当常量**：会丢失跨迭代梯度，只能算单步局部训练，不是本文完整方案。

### 2.3 一个具体的非零梯度

固定一条当前存在的边，消息为 `r = s * alpha * max(u - beta, 0)`，s 为排除目标 VN 后的符号乘积，u 为相应绝对值最小值。u>beta 时：

```text
dr/dalpha = s * (u-beta)
dr/dbeta  = -s * alpha
```

例如 s=1、u=2、alpha=0.8、beta=0.3：r=1.36，两个偏导分别为 1.7 和 -0.8。这个计算不需要 `dH/dtheta`。

本轮不存在的候选边不产生本轮直接消息梯度；同一参数仍可能因其他帧/迭代中的使用、正则项而得到梯度。嵌入模型的共享参数也可能间接改变未使用候选对的输出。

## 3. “全连接”怎样实现才符合原意

### 3.1 首版使用全候选参数表

这里的全连接应理解为“覆盖全部 VN–CN 候选对的参数空间”，不必实现一个把 N 维 LLR 任意映射成 N 维输出的全连接网络。可训练的参数表加上展开的译码运算，本身就构成神经译码器。

定义统一张量形状：

```text
alpha, beta: float64 [S, N, M_ABP]
S=1：所有内/外迭代共享参数，首版默认
S=N1：每个内迭代 k 使用一层，所有外迭代共享同一组 N1 层
layer(k) = 0 if S==1 else k
```

首版不支持每帧不同参数表，也不支持 S=N1*N2。以后添加时必须升级协议，不允许解释歧义。

参数大小并非首要阻碍：当前 N=128、M_ABP=52，一组 α+β 只有 13,312 个标量，双精度约 104 KiB。N=128、M_ABP=64 时是 16,384 个标量。先证明训练有效，再通过参数共享/嵌入优化样本效率；不能仅凭这个大小断言不可训练。

### 3.2 索引与 mask 的唯一约定

所有对外参数采用 **原始 VN 编号 v + 当前自适应矩阵行槽位 c**，不是 GE 后的列编号，也不是原始 H 的校验方程身份。

令 `pi[j] = ReliabilityOrderGE[j]`，是 GE 列 j → 原始 VN v。对 GE 且 Deg-2 完成后的 H：

```text
mask_original[v,c] = H_adaptive[c,j], where v=pi[j]
alpha_edge = alpha[layer(k), pi[j], c]
beta_edge  = beta [layer(k), pi[j], c]
```

内存展开：`((layer*N + v)*M_ABP + c)`，0-based，C-order。训练与推理一律同样处理。动态图必须在 Deg-2 完成后记录。

**mask 应过滤边和消息，而不是只把 β 乘零。** 若不存在的边仍参与 min/sign/sum，只将该边 β 置零会产生错误消息；min 计算也必须排除不相邻 VN。实现时直接遍历真实边，语义等价于完整正确的 masked 运算，并避免 `0*inf`。

### 3.3 节点绑定的评价

VN 经 pi 映射后有稳定身份；CN 行经过异或线性组合，编号相同不代表原方程相同。`H_t = U_t H P_t` 保持码的约束空间，不保持单条校验方程身份。当前 Deg-2 进一步强化了这种变化。

因此全候选表和 `MLP(E_v[v], E_c[c])` 都只能把 c 当行槽位。如果同一槽位没有有用的统计规律，模型可能学到接近行共享的值；这不使梯度“无意义”。

嵌入 + MLP 可以减少参数、共享信息，但未必更有效，也不保证泛化到未见图。将其作为相同训练框架下的消融项，不能用“CN 身份永远不变”作为理论依据。

### 3.4 α/β 的范围、初始化和模式

模型负责将 raw 参数变成物理参数；传入 C++ 的已经是变换后的 alpha/beta，C++ 不再重复做 Softplus。

建议首版：

```text
alpha = 2 * sigmoid(raw_alpha)      # 0<alpha<2，raw_alpha=0 对应 alpha=1
beta  = softplus(raw_beta)          # beta>0
```

α 的上限 2 是可配置的工程约束，不是译码理论常数；更严格 NMS 范围可以作为实验配置，但不要无意排除所选初始化值。

优先从独立验证集调优的固定 α0/β0 初始化所有候选对。尚无基线时，功能测试用 α0=1、β0=0.05，`raw_beta=log(expm1(beta0))`；这不是性能最优参数承诺。不要用 raw_beta=0 误以为 β=0，此时实际为 ln(2)。

| ms_type | α 使用方式 | β 使用方式 |
|---|---|---|
| 0 MS | 精确常数 1 | 精确常数 0 |
| 1 NMS | 模型 α 或配置固定 α | 精确常数 0 |
| 2 OMS | 精确常数 1 | 模型 β 或配置固定 β |
| 3 NMS+OMS | 模型 α 或配置固定 α | 模型 β 或配置固定 β |

可分别冻结 α、β。首个有效实验先做 OMS，仅学习 β；随后开放 α。Softplus 不能有限参数精确达到 β=0；MS 等价测试通过直接输入常数表实现。

## 4. 必须对齐的实际 ABP 运算

仅改造 `ABP_MSA`（当前 `DecodingMethod=2`），其他译码方法未支持时显式拒绝 Neural 配置。

令当前一轮输入为原始 VN 顺序的 x，当前 CN c 的邻居集合为 V(c)。对目标边 e=(v,c)：

```text
u_e = min(MAXVALUE, min_{w in V(c), w!=v} abs(x[w]))
s_e = product_{w in V(c), w!=v} sign_cpp(x[w])
r_e = s_e * alpha[layer,v,c] * relu(u_e-beta[layer,v,c])
q[v] = sum_{c: (v,c) is active} r_(v,c)

if use_channel_LLR == 0:
    x_next[v] = x[v] + damping[k] * q[v]
else:
    x_next[v] = L_channel[v] + q[v]
```

`sign_cpp(z)=-1 if z<0 else +1`；CN 输入零取 +1，而最终硬判决沿用现有 `LLR>0→0，否则→1`。不要用 `torch.sign(0)=0` 替换。

现有 ABP 用整节点 x 作为每条边的输入，不维护标准 BP 的排除目标 CN 的 V2C。训练端不能照搬 B/main.py 的固定图 extrinsic VN 更新。

每个外迭代 o 开始时，**x 重置为 L_channel**；不是上一外迭代末尾 LLR 的延续。仅 o>0 且 k=0 时执行现有 Interchange，其余规则保持。第一版训练用 N2=1 验证，最终必须覆盖实际部署的 N2。

特殊情况约定：

- CN 度数 0：没有消息。
- CN 度数 1：为兼容现有实现，排除目标后 u 使用 `MAXVALUE=1e20`，s=+1，u 的输入梯度为零；必须有单独测试。若真实训练图频繁出现此情况，记录并评估数值影响，不得静默更换译码规则。
- 现有 min1/min2 以 MAXVALUE 初始化，也会把所有其余输入幅度均不小于 MAXVALUE 的消息最小值留在该常数。trace 用 min_source_v=-1 表示这类哨兵值，符号仍记录实际乘积；这是继承原实现的行为，不是新增消息裁剪。
- min 并列：记录 C++ 实际选中的排除目标后的输入位置，按该位置路由次梯度；禁止 Python 默认 reduce_min 平均分配梯度而 C++ 选择单位置。
- u=β 的 ReLU 拐点选择梯度 0；abs(0) 的梯度也为 0。有限差分主测试避开这些边界。
- 初版不新增 LLR 裁剪。出现溢出立即报错并保存复现输入，先调学习率/梯度裁剪。若增加消息/LLR 裁剪，训练与推理必须同时实现并记入模型元数据。

## 5. 推荐架构：C++ 前向 + 当前轨迹重放 backward

```mermaid
flowchart LR
    P[Python 参数模型] -->|alpha / beta 表| F[C++ 动态 ABP 前向]
    D[LLR 与码字数据] --> F
    F -->|各轮软 LLR| L[Python loss]
    F -->|本次离散轨迹| R[PyTorch 可微重放]
    L -->|对各轮 LLR 的梯度| R
    R -->|对 alpha / beta 的梯度| P
    P -->|optimizer.step 后新参数| F
```

### 5.1 两种执行模式分开定义

**`train_fixed_budget`**：运行 N2×N1 次更新；关闭初始硬判决校验提前返回、CRC/ML 阈值 break、停滞 break。保留每轮真实排序/GE/Deg-2/外循环分组与重置。返回全部软状态。硬判决可以用于日志，不能影响是否继续训练前向。

**`eval_original`**：保留当前 ABP 的初始校验、内外循环早停、CRC/ML 判据、候选与失败回退、信息位恢复及误码统计语义；只替换 α/β 取值。评估时不需要 tape。

训练模式优化的是固定预算下的软损失，评估执行生产决策。这是明确的代理目标差异，必须在 eval_original 上验证收益。不要声称训练 loss 就是带早停 FER 的梯度。暂不对硬候选选择设计梯度。

### 5.2 Trace 必须记录什么

每次 batch 的 C++ 前向返回一个只读 `TraceBatch`。每帧每轮 `StepTrace` 至少包括：

| 字段 | 类型/形状 | 作用 |
|---|---|---|
| frame_id, outer, inner, layer | int64/int32 | 关联帧和参数层 |
| reset_to_channel | bool | 是否外循环开头重置 |
| ge_to_orig | int32[N] | GE 列到原始 VN 的置换 |
| cn_ptr | int64[M_ABP+1] | CSR 校验行起止位置 |
| edge_v_orig | int32[E_t] | 每条真实边的原始 VN |
| min_source_v | int32[E_t] | 每条消息排除目标后的最小值来源；常数 MAXVALUE 哨兵为 -1，含度 1 情形 |
| message_sign | int8[E_t] | C++ 实际使用的符号乘积，值为 ±1 |
| damping, use_channel_LLR | float64/bool | 实际 VN 更新规则 |
| branch_hash | 字符串/整数摘要 | 图、min 来源、符号、激活状态的比较辅助 |

cn_ptr 与 edge_v_orig 已完整表示 mask；无需逐轮导出稠密 H。顺序保持 C++ 当前 CN 及其内部边遍历顺序。非负 `min_source_v` 必须属于同 CN 的其他邻居；并列遵循 C++ min1/min2 逻辑的实际选取。记录来源需要在原 min1/min2 逻辑中同时跟踪位置，不能只事后重新 argmin 而改变并列策略。

debug 模式另存 `x_before, u_e, r_e, x_after, Deg2 排列, relu_active`，用于逐步对齐；这些浮点快照是比较对象，**不能直接代替重放中的可微 x/u**。

Trace 必须归当前 forward 独占，不能引用随后被 DecodePool 覆盖的裸指针。返回后复制成 Python 自有数组/Tensor；同一个 engine 多次前向不能修改旧 trace。关闭 engine 也不应使已复制 trace 失效。

### 5.3 backward 如何执行

从本次输入 L_channel 及 alpha/beta 重新建立 PyTorch 计算图。按 tape 中顺序执行所有轮次，只重放数值运算，不再调用排序、GE、Permute：

```python
# 伪代码：按帧处理动态图，先保证正确性再向量化。
for frame in batch:
    x = channel[frame]
    states = []
    for step in trace[frame]:
        if step.reset_to_channel:
            x = channel[frame]  # 不能接上上一外循环，也不能 detach channel
        # 正常边从当前可微 x 中 gather 最小值来源；-1 单独分支处理。
        u = gather_abs_or_maxvalue_constant(x, step.min_source_v)
        a = alpha[step.layer, step.edge_v_orig, step.edge_c]
        b = beta [step.layer, step.edge_v_orig, step.edge_c]
        r = step.message_sign * a * relu(u - b)
        q = zeros_like(x).index_add(0, step.edge_v_orig, r)
        x = channel[frame] + q if step.use_channel_LLR else x + step.damping*q
        states.append(x)
    result.append(stack(states).reshape(N2, N1, N))
return stack(result)  # [B,N2,N1,N]
```

`edge_c` 由 cn_ptr 确定性展开；`message_sign` 和 min 选取索引是离散常量，但 u 的数值来自当前可微 x。正常步骤之间不许 `detach(x)`。共享表多次访问的梯度由 autograd 累加。

冻结 message_sign/min_source 只给本次选择的分支梯度；前向数值必须复现 C++。ReLU 从重算 u-b 求值，若接近边界发生精度不一致，debug 必须报告，不得忽略。

### 5.4 跨语言 autograd 边界

使用 `torch.autograd.Function` 封装非 PyTorch 前向，并提供 backward，是官方支持的扩展方式；仅把 C++ 返回数组包装成 Tensor 不够。[PyTorch 扩展文档](https://docs.pytorch.org/docs/2.14/notes/extending.html#extending-torch-autograd)

```python
class ABPDecodeFunction(torch.autograd.Function):
    @staticmethod
    def forward(ctx, llr, alpha, beta, engine, frame_seeds):
        # 首版全部 CPU float64 contiguous；to_numpy_copy 不保留图属预期。
        states, trace = engine.decode_train_trace(
            to_numpy_copy(llr), to_numpy_copy(alpha), to_numpy_copy(beta),
            frame_seeds)
        ctx.save_for_backward(llr, alpha, beta)
        ctx.trace = trace  # 自有、只读，不引用 C++ 池
        return torch.from_numpy(states.copy())

    @staticmethod
    @once_differentiable  # 首版只承诺一阶梯度
    def backward(ctx, grad_states):
        l0, a0, b0 = ctx.saved_tensors
        with torch.enable_grad():
            llr = l0.detach().requires_grad_(True)
            a = a0.detach().requires_grad_(True)
            b = b0.detach().requires_grad_(True)
            states = replay_torch(llr, a, b, ctx.trace)
            grads = torch.autograd.grad(
                states, (llr, a, b), grad_outputs=grad_states,
                allow_unused=True, create_graph=False)
        # 极小图/无边批次的 None 梯度转换成同形状零；不得漏传输入项。
        gl, ga, gb = zeros_for_unused(grads, (l0, a0, b0))
        return gl, ga, gb, None, None
```

伪代码省略导入和异常处理；`once_differentiable` 来自 `torch.autograd.function`。alpha/beta 必须作为 `apply` 的直接 Tensor 参数传入，不能只藏在 engine 或 dict 中。外侧模型的 sigmoid/Softplus/MLP 图保留，由返回的 ga/gb 继续反传至 raw 参数。

不要在外部先 `.detach().numpy()` 再调用 apply；detach 只发生在 Function.forward 的外部库边界内部。不能使用 `retain_graph=True` 掩盖错误，也不能把梯度硬编码成常数/单位映射。

首版即使 α 冻结也可让重放 a 临时 requires_grad，然后由外部无梯度常量自然截断；优化版再根据 needs_input_grad 跳过工作。代码要处理无有效边输出没有任何可微依赖的特殊情形，返回零 VJP。

### 5.5 如果后续改成 C++ backward

保留上述 replay_torch 作为 oracle。对活跃消息记录 `I=(u>beta)`，其局部导数为：

```text
dr/da = s * relu(u-beta)
dr/db = -s * a * I
dr/dx[min_source] = s * a * I * sign_abs(x[min_source])
```

sign_abs(0)=0；min_source=-1 时不向任何输入传 u 梯度。VN 反传按第 4 节的 identity/channel 和 damping 路径分配。由全部输出轮次收到的伴随梯度必须在倒序迭代中累加；外循环重置处向 L_channel 回传，切断对上一外循环末状态的依赖。不能只算最后一轮对 β 的局部偏导。

不需要显式构造完整 Jacobian，计算 VJP 即可。C++ backward 与 PyTorch replay 梯度、有限差分全部一致后才替换首版路径。

## 6. 跨项目接口与构建规格

### 6.1 首版技术选择

- B 新增独立 PyTorch 训练入口，继承原项目学习 α/β 的方法，不直接复用其固定图模型/checkpoint。保留 TF1 `main.py` 和 `helper_functions.py` 作为历史基线。
- 使用独立 Python 环境并锁定实际测试过的 Python、PyTorch、NumPy 版本；不要向现有 Python 3.7/TF1 环境强塞新依赖。首版 CPU float64、eager、单训练进程；CUDA/AMP/torch.compile 后续再做。
- A 构建 C++17 核心库、现有 CLI 和导出 C ABI 的 `abp_bridge.dll`；B 用 ctypes 调用，避免要求 MinGW C++ ABI 与 Python 扩展 ABI 直接兼容。也可后续迁移 pybind，但不得把梯度功能等同于 binding 本身。
- 模型在每个训练 batch 前生成一次表并传到 C++；C++ 内部自行逐轮选取真实边。不要逐条边跨语言调用，不要每次优化启动一个 EXE。

### 6.2 Python 高层接口：以下是待实现的稳定契约

```python
engine = ABPEngine(config_path, dll_path)
meta = engine.metadata()
batch = engine.sample_batch(snr_db, frame_seeds, source_mode="random")
# snr_db: float64[B]，frame_seeds: uint64[B]
# batch.llr: float64[B,N]；batch.y: float64[B,N]
# batch.codeword: uint8[B,N]；batch.info_bits: uint8[B,K]

states, trace = engine.decode_train_trace(llr, alpha, beta, frame_seeds)
# states: float64[B,N2,N1,N]，N 位原始码字坐标，固定预算

metrics_input = engine.decode_eval(llr, y, alpha, beta, frame_seeds)
# info_bits: uint8[B,K]，codeword: uint8[B,N]
# iterations: int32[B]，success/check_flag: uint8[B]
# selected_outer/inner: int32[B]，无候选/回退用 -1，并返回 fallback_used
# 可选 selected_soft_llr：没有与最终回退结果相应的软状态时明确标为缺失

engine.close()
```

`success` 只表示校验/停止状态，不等于信息比特一定正确；FER 必须对真实发送信息逐帧比较。现有失败回退行为以实际代码为准，eval 重构不得随意“改良”。

metadata 至少返回：schema/engine 版本、N/K/M_ABP、CRC 总长度/ABP 使用长度、有效载荷长度、完整码定义、H_ABP 与 H_full（原始 VN 坐标，前者做消息更新，后者做最终校验）、信息位集合、码定义哈希、全部调度/信道约定。可初始化时一次性输出小型矩阵，不需要逐帧重复。

输入必须检查 CPU float64 C-contiguous、形状/长度、数值有限、α/β 合法、S∈{1,N1}、N/M 匹配、seed 长度；不允许隐式改 N/K 或截断数组。首版仅输入已经过 puncture/shorten 处理的 `llr`；`sample_batch` 负责这一步，`decode_*` 不再次处理，外部自建输入必须遵守同一约定。

如果 global/per-iteration 模型通过 expand 生成表，在进入 apply 前使用 Tensor.contiguous() 得到连续表并保留 autograd 关系。ABI 中 table_count 表示每张表的元素数，不是 alpha 与 beta 长度之和。

### 6.3 C ABI 最小集合

仅跨 ABI 传 UTF-8 字符串、固定宽度整数、基本数值缓冲区、opaque handles，不传 ADPStruct、std::vector 或 C++ 异常。接口声明放在 `bridge/abp_bridge.h`，使用 `extern "C"` 和 Windows 导出宏。

```c
int32_t abp_create(const char* config_json_utf8, void** engine_out);
int32_t abp_metadata_json(void* engine, char* dst, uint64_t capacity,
                          uint64_t* required_bytes);
int32_t abp_sample_batch(void* engine, uint64_t batch_size,
                         const double* snr_db, const uint64_t* seeds,
                         int32_t source_mode, void** result_out);
int32_t abp_decode_train_trace(void* engine, uint64_t batch_size,
                               const double* llr, uint64_t llr_count,
                               const double* alpha, const double* beta,
                               uint64_t table_count, uint32_t layers,
                               const uint64_t* seeds, void** result_out);
int32_t abp_decode_eval(void* engine, uint64_t batch_size,
                        const double* llr, const double* y,
                        uint64_t sample_count,
                        const double* alpha, const double* beta,
                        uint64_t table_count, uint32_t layers,
                        const uint64_t* seeds, void** result_out);
int32_t abp_result_metadata_json(void* result, char* dst, uint64_t capacity,
                                 uint64_t* required_bytes);
int32_t abp_result_copy_field(void* result, const char* field_name,
                              void* dst, uint64_t exact_bytes);
void abp_result_free(void* result);
void abp_destroy(void* engine);
const char* abp_last_error(void);  /* 当前调用线程，下一次调用前复制 */
```

约定：0 成功，非零错误；失败时输出 handle=nullptr；所有 C++ 异常转换成错误码/文字，不 exit/getch。`source_mode=0` 全零，`1` 随机。

两个 metadata_json 接口支持 `dst=NULL, capacity=0` 查询所需字节数（含终止零），再分配并读取。结果 metadata 列出字段名、dtype、shape、byte_count、trace 版本，copy_field 只接受匹配长度。batch/seeds 指针必须可读 B 项；ctypes wrapper 在调用前验证 NumPy 缓冲区长度，不能允许用户任意裸指针进入高层 API。

训练结果固定字段：`states`；逐步 trace 字段使用 `trace/{b}/{o}/{k}/{field}`，field 为第 5.2 节名称。该逐字段复制格式便于首版调试；通过验证后可改为打包 CSR offsets 的少量连续数组，保持相同语义并增加版本号。不要逐边调用 getter。

Python wrapper 在 try/finally 中复制完结果后 `abp_result_free`；trace 由 Python 自有内存继续持有。engine 不能在持有内部工作指针时并发调用；首版每个 worker 一个 engine，禁止多个线程同时修改同一 engine。无需 Python GC 才能释放 C++ 资源。

### 6.4 从现有代码抽取核心的边界

复用现有 `SortLLR`、`OSD_GE_H`、Deg-2、CN/VN 和码构造逻辑，形成供 CLI、train_trace、eval 共用的内核。建议内部函数边界：

```text
BuildAdaptiveGraph(x_original, outer, inner, frame_state) -> GraphView
RunCNUpdate(x_original, graph, parameter_view, optional_trace) -> q_original
RunVNUpdate(channel, x_original, q_original, damping, use_channel) -> x_next
RunFrame(policy=train_fixed_budget|eval_original) -> states/result
```

先抽取再对齐，不复制出两份之后各自演化的 ABP。允许首版保留原 ABP_MSA 作为回归 oracle；完成对齐后 CLI 也调用同一内核。

配置路径全部显式解析，相对路径以配置文件目录为基准；库不使用全局 `chdir`、固定 `Profile.txt`、终端交互、signal handler 或性能文件输出。CLI 自行处理这些用户界面行为。码初始化和仿真循环解耦，不从 bridge 调用 `Simulation()`。

代码资源归不可变 `CodeContext`，每帧的 pool、候选、迭代状态、随机状态归 `FrameState`；参数只读共享。补齐新增及历史码资源在 engine.close 时的释放，不使用当前空的 `FreeMemory()` 作为有效清理实现。

### 6.5 随机性、排序与外循环必须可重放

当前 `CTool.cpp::Permute` 用 thread_local RNG，状态随历史调用推进；只设置 Python seed 无法复现 C++。新增显式帧 seed/随机状态，保持现有“随机交换 length/2 次”的算法，不擅自换成 Fisher-Yates。

帧 seed 派生出信道、信息比特、Deg-2 的独立子流；不能让训练关闭早停导致下一帧的噪声变化。训练和验证集使用不重叠 seed 区间。RNG 算法、seed 派生版本记录在元数据。

首版回归可用记录的信道样本和 Deg-2 轨迹对齐旧实现，避免把随机流变化误认为译码变化。评估旧、新参数用完全相同的帧 seed 和输入；不依赖 OpenMP 线程编号决定图。

当前 SortLLR 相等值没有显式 tie-break。建立确定规则：先 abs(LLR) 降序，相等时原始 VN 编号升序。该规则需 CLI/训练/评估共同使用，并记录为行为变更；等值用例单独比较，不要求与未指定 tie-break 的旧输出逐位相同。

Interchange 边界要求 `(N2-1)*Interchange <= N-M_ABP`，并逐次检查区间，不允许负下标。现有重叠内存搬运应使用 memmove 或等价安全移动，避免原 memcpy 重叠行为进入训练接口。允许的结果变化只限于纠正未定义行为，并记录回归依据。

## 7. 数据、损失和训练流程

### 7.1 训练样本

首版通过 C++ sample_batch 生成 PAC 编码、CRC、BPSK、AWGN 和真实标签；避免在 Python 重写编码器造成另一组不一致。

每批包含 N 位真实发送 codeword、K 位信息/CRC 序列、LLR、y、SNR、帧 seed、码配置哈希。LLR 正号代表 bit=0；LLR 的 BCE 目标是 **N 位编码码字**，不是 K 位信息序列。

先用全零发送帧完成功能测试，随后默认用真实随机码字训练/验证。若采用全零训练作为正式加速策略，必须验证当前变换、参数函数及停止规则满足所需对称性，并用随机码字作最终评估。仅依赖静态索引/绝对值的 α/β 有利于保持符号对称性；任意把有符号 LLR 输入 MLP 可能破坏它。

从 A 实际 rate/SNRtype 获取噪声方差，禁止自行把 K/N 改成 `(K-CRC)/N`。当前代码 Eb/N0 配置的 rate 使用 K/(N-puncture-shorten)，净载荷率另记；模型数据清单同时记录使用的 rate、sigma² 和 `LLR=2*y/sigma²`。未来若统一净码率口径，先独立修改并重建全部基线。

SNR 范围先沿用当前研究配置或显式 experiment JSON；训练按每帧在该范围采样，验证使用固定网格及独立噪声。不要声称仅单一 SNR 训练就自动泛化。

不必依赖现有 training_data_f*.csv。需要离线复现时保存 NPZ+JSON manifest（或等价带 schema 的格式），包含 llr/y/codeword/info/seed/config；trace 可另存调试文件，注明所用模型哈希，不作为永久训练图。

### 7.2 首版损失

默认仅 CE，先验证梯度和性能，后续再加 syndrome：

```text
loss_ce = mean_{batch, outer, inner, v}
          BCEWithLogits(-states[batch,outer,inner,v], codeword[batch,v])
```

等价全零标签损失为 `softplus(-LLR)`。对全部轮次取平均可提供中间监督；权重若改为后期更大，需归一化并记录。N2>1 是多个从 channel 重启的轨迹，默认平均训练各轨迹，不使用“只挑最好成功的一条”的不可微筛选。

可选正则：物理参数相对初值的均方偏离，默认权重 0；不能因只优化正则导致梯度非零就误判译码链路接通。syndrome 作为后续选项使用原始固定 H_full：每行 `1-prod(tanh(L/2))` 平均；它只约束属于码空间，不保证恢复发送码字，不能单独替代 CE。高行度的乘积梯度可能很弱，需记录有效梯度。

### 7.3 一次优化步骤的顺序

```python
batch = engine.sample_batch(snr_db, seeds, source_mode)
alpha, beta = model.tables()          # Tensor[S,N,M]，图连接到模型参数
states = ABPDecodeFunction.apply(batch.llr_tensor, alpha, beta, engine, seeds)
loss = multilayer_ce(states, batch.codeword_tensor)
optimizer.zero_grad(set_to_none=True)
loss.backward()
check_finite_and_connected_gradients(model)
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
optimizer.step()                     # 译码整个 batch 完成后更新一次
```

帧内 N1/N2 是译码迭代；训练 step/epoch 是参数优化循环，不能混淆。一个 C++ forward 内不更改模型权重，不能先 step 再 backward 旧 tape。初版 Adam lr=1e-3 可作为功能测试默认值，失败时根据日志调整，不作为最优超参。

验证每隔指定 optimizer step 用导出表调用 eval_original；按独立验证 FER 选最佳 checkpoint，同时保存 loss、BER、迭代数、wall time。checkpoint 保存 raw/model state、optimizer、step、模型配置、seed/RNG 与元数据；部署 JSON 仅包含实际推理表。

先 B=1、N1=2/N2=1，随后小批次和实际迭代预算。轨迹和 PyTorch 图的内存随真实边总数增长，按总边数设置 batch 上限；不要一开始按 N1=20/N2=15 展开大量帧。内存优化不得通过每轮 detach 偷换成局部训练；可后续增加 checkpoint/recompute。

## 8. 参数导出与 C++ 推理

首版统一部署格式为 **物理 α/β 表**，避免在 C++ 再实现新 MLP 后引入权重布局差异。即使后续训练模型采用静态嵌入 MLP，也在 Python 预计算完整表，部署路径不变。

建议 JSON v1 必需字段：

```json
{
  "schema_version": "pac-abp-params-v1",
  "parameterization": "dense_pair_shared",
  "value_space": "physical",
  "axes": ["layer", "v_original", "c_adaptive_slot"],
  "N": 128,
  "M_ABP": 52,
  "layers": 1,
  "layer_policy": "shared_all",
  "ms_type": 2,
  "code_hash": "REQUIRED_ACTUAL_HASH",
  "decoder_config": {},
  "channel_convention": {},
  "alpha": [],
  "beta": [],
  "training_provenance": {}
}
```

上例是字段示意，空数组/空配置不是合法模型。alpha/beta 必须各含 `layers*N*M_ABP` 个 float64 数值，按第 3 节展开。OMS 的 alpha 也输出完整的常数 1，NMS 的 beta 为完整的 0，避免在加载器中猜默认模式。

decoder_config 必须含训练/目标推理 N1/N2、Interchange、Deg2、RNG/tie-break 版本、use_channel_LLR、阻尼配置、CRC/ML 停止规则及训练早停关闭说明；channel_convention 含 SNRtype、rate 口径、LLR 定义、puncture/shorten 约定；provenance 含训练代码版本/未提交 diff 标识、数据/验证 seed 范围、step、最佳验证指标、是否随机初始化。

code_hash 来自实际生成的 H_ABP/H_full、PAC 配置、N/K、CRC、信息位集合和 puncture/shorten 索引的规范序列化，不能只 hash 文件名。哈希算法和字节顺序固定，例如 SHA-256 + schema 规定的 UTF-8 canonical JSON。

加载器严格验证：schema、形状、索引语义、码定义、有限数值、α/β 范围、模式与层策略、目标译码配置。训练 budget 与推理 budget 不同只允许显式实验覆盖并完整记录；S=N1 的模型不允许不匹配 N1。旧 embedding JSON 显式走 legacy loader，不能自动误读为 v1。

C++ 每帧/运行前加载一次只读表，逐条真实边查询；不能逐帧重新解析 JSON。参数表共享只读，frame pool 线程独立。支持从内存表推理和从文件加载后推理，两者输出必须一致。

使用严格 JSON 库或完善现有解析器，拒绝空权重/缺字段/截断数组/NaN/Inf；模型不存在时 Neural 模式明确报错，不悄悄回退固定 β。默认配置保持固定模式可运行，Neural 独立启用。训练采样与是否加载部署模型是两个开关。

## 9. 文件级改造清单

下表路径均相对 A 或 B。实施 AI 应先确认工作区最新状态，保留已有未提交工作；本文不授权用旧版本覆盖整个文件。

| 路径 | 具体职责 |
|---|---|
| A/Decode.cpp | 抽取 ABP_MSA 共用图构造、CN/VN 与 frame 内核；使用 ParameterView；增加 policy 和可选 trace；eval 行为回归 |
| A/CTool.cpp | 给 GE/排序/Permute 提供确定接口，显式 RNG；保留原 Deg-2 随机交换算法；禁止在 backward 重新运行这些操作 |
| A/Struct.h | 新增初始化完整的 CodeContext/FrameState/ParameterView/StepTrace；使用 RAII 管理新资源，避免浅拷贝裸指针所有权 |
| A/Initial.cpp | 拆分配置解析、码构造、内存分配；库路径不依赖 cwd；字段校验；去掉 neural 重复分配；补齐资源释放 |
| A/NeuralBeta.cpp/.h | 保留 legacy 兼容入口，或将 v1 表加载拆到 NeuralParams.cpp/.h；严格校验并提供共享的 α/β 查询 |
| A/Simulation.cpp | 复用同一采样、eval 内核；分别记录固定/神经参数来源；固定输入和随机流进行比较；保留既有统计定义 |
| A/main.cpp | CLI 配置与日志入口，显式初始化资源；不承担 bridge 或 backward 功能 |
| A/bridge/abp_bridge.h/.cpp（新） | C ABI、opaque handle、输入检查、metadata/trace 复制、异常转错误码、显式 destroy |
| A/CMakeLists.txt | 核心库 + 原 CLI + SHARED bridge；链接 OpenMP::OpenMP_CXX；按编译器设置标志，避免向 MSVC 传 -march/-fopenmp |
| A/ABPDecoder.vcxproj/.filters | 同步 CLI 所需新源文件；声明桥接 DLL 首版以 CMake 构建，或另建相应 VS 项目，不留未解析符号 |
| A/tests/（新或现有） | 核心数学、索引、常数回归、配置、桥接和资源生命周期测试 |
| B/abp_neural/bridge.py（新） | ctypes 包装、dtype/shape 校验、结果所有权、engine context manager |
| B/abp_neural/params.py（新） | global/shared_pair/per_iteration_pair 参数模块；物理值转换、初始化、freeze 和表导出 |
| B/abp_neural/replay.py（新） | 第 5 节轨迹重放，纯 PyTorch，支持变长 CSR、min/符号/重置约定 |
| B/abp_neural/autograd_bridge.py（新） | ABPDecodeFunction，一阶 VJP；对齐 debug；不把生成的表 detach 在 apply 外部 |
| B/abp_neural/data.py, losses.py（新） | 采样/缓存契约、码字标签、CE 和可选 syndrome；如果实现 Dataset，完整实现取样方法 |
| B/abp_neural/train.py, evaluate.py, export.py（新） | 训练循环、真实 C++ 评估、checkpoint、v1 部署表；分别可独立执行 |
| B/train_abp_neural.py（新） | 统一 CLI 入口，调用包内模块，不把核心逻辑堆在脚本中 |
| B/configs/abp_neural_*.json（新） | 固定基线、功能测试、正式实验配置；所有路径可配置 |
| B/tests/test_abp_*.py（新） | 两端逐步对齐、梯度、真实训练更新、导出重载、动态路由测试 |
| B/requirements-abp-neural.txt, docs/ABP_NEURAL_RUNNING.md（新） | 实测依赖锁定、DLL 构建及运行、模型与数据目录、复现命令 |

A 根目录现有 `train_neural_beta.py` 不应继续作为正式训练端。可保留并标注旧原型、或改成指向 B 入口的薄包装，避免出现两套不同训练实现。现有仅含 soft_output 的 CSV 不作为新链路必需输入。

不把原 B/main.py 的固定边 `B_cv/W_cv` checkpoint 直接 reshape 成全候选表。其边语义、图和 VN 更新都不一致；如需要迁移初始化，应另做明确映射或蒸馏实验，首版采用固定参数初始化即可。

## 10. 分阶段实施与退出条件

### P0：建立可复现固定基线与干净内核

保存当前码定义、配置、若干随机/全零发送帧、y/LLR、随机图轨迹和原始译码结果。修复配置错位、未初始化指针、重复分配、缺失编译单元及重叠 memcpy 等阻断问题。对每项会影响确定性/历史行为的修复记录原因。

抽取公共内核，固定参数 eval 在非边界有效输入上对齐原实现。阻尼固定为所选基线；本轮不联合学习阻尼与 α，以免两者乘性补偿掩盖作用。若恢复历史动态阻尼，单独提交并在两端使用同一配置，不与 Neural 开关耦合。

退出条件：纯 C++ 固定参数回归通过，bridge 能创建/采样/运行/关闭，支持多次生命周期，无数据依赖 cwd。

### P1：全候选表与 mask 前向

实现所有 ms_type 的 ParameterView 和 v1 表加载；支持 S=1。加入训练固定预算、trace、软状态输出。先用人工常数/非均匀表，覆盖 GE 列交换、Deg-2 和不同帧 mask。

退出条件：全 1 α/全 0 β 对齐 MS；常数 β 对齐固定 OMS；非均匀表在列交换后索引正确；trace 与实际图完全一致。

### P2：可微重放与跨语言梯度

实现 replay_torch 和 ABPDecodeFunction。先小图、1 帧、2 轮、N2=1，无 early stop；再加入 Deg-2 和 N2>1。

退出条件：逐轮前向对齐，固定分支 gradcheck、稳定路由有限差分通过；至少一个二轮用例证明保留了前一轮参数到后一轮损失的链式梯度；一次 optimizer.step 确实改变真实数据损失及参数。

### P3：在指定 B 项目完成端到端训练

先 global β 验证优化逻辑，再 dense_pair_shared β，随后加入 α 与 S=N1。每次 forward 都动态重算图。小数据过拟合作为连通性验证，不作为正式性能结论。

退出条件：可保存/恢复 optimizer checkpoint；导出 v1；A 独立 CLI 加载后与训练桥接 eval 对齐；Random Codewords 标签正确；正式预算/外循环配置能训练并评估。

### P4：独立验证与消融

相同码定义、信道、帧输入/seed、停止规则、阻尼和迭代预算，至少比较：

1. 标准 MS。
2. 调优固定 OMS/NMS+OMS。
3. 学习全局/每迭代标量参数。
4. 全候选 pair 参数 + 动态 mask。
5. 可选相同框架下的 VN-only 或 VN+行槽位嵌入模型。

如果 pair 表不优于全局/每迭代参数，应报告没有证实更复杂模型的收益，分析行槽位不稳定、样本覆盖、梯度饱和和过拟合，而不是默认加入更大的 MLP。

退出条件：独立测试集上输出 BER/FER、错误帧数、总帧数、区间估计、平均迭代与 wall time。可设每个 SNR 至少 200 错误帧或达到显式最大帧数/时间；达到上限但错误不足时标注统计精度，不得宣称有确定增益。零错误不写成真实 FER=0，应报告有限样本上界。训练成功和性能提升分别验收。

## 11. 必须具备的验收测试

| 测试 | 必须证明什么 |
|---|---|
| 参数索引与置换 | H 的 GE 列 j 使用 v=pi[j]，不能把表跟着错误列编号走；验证非均匀表和非方形 N/M |
| mask 隔离 | 改动本次全部轨迹未使用的 pair 参数，不改变前向；不考虑正则时其直接表梯度为零 |
| 真正动态图 | 至少一个用例前后迭代 H 不同；另一个参数扰动用例让路由改变，确认新 forward 更新 tape 而非缓存旧图 |
| 常数等价 | MS、固定 OMS、固定 NMS、固定联合模式分别与常数表逐轮一致 |
| replay 前向 | float64 小图逐边 r、逐轮 LLR 满足 atol=1e-9、rtol=1e-9；真实长展开误差单独记录和解释，不能只比较最终硬比特 |
| 固定轨迹梯度 | 小图/非零输入/非并列 min/远离 ReLU 拐点，中心差分 eps=1e-6，初始 atol=1e-5、rtol=1e-3；失败定位到具体边和状态 |
| 稳定路由全前向梯度 | 扰动±eps重新运行 C++，确认路由/符号/min/激活 hash 不变后再比较梯度；切换边界样本另列，不用来强迫 gradcheck 通过 |
| 跨轮链式梯度 | ≥2 内迭代，早期参数改变后期 loss；与把前一轮 x detach 的错误实现结果不同 |
| 外循环重置 | 新 outer 从 channel 开始；loss 对 channel 累加所有 outer，不能连错上一 outer 的最终 x |
| 消息边界 | 零 LLR、min 并列、u=β、CN 度0/1、负 LLR，C++/Python forward 与约定次梯度一致 |
| 原始生产模式 | 初始校验通过、内轮校验早停、ML 阈值、外循环、失败回退、CRC 信息恢复，保持现有规则 |
| 模型连通性 | 有效样本上 raw 参数梯度有限且非零；记录激活消息比例、pair 覆盖率；一次 step 参数变化，禁用正则仍有译码梯度 |
| 真实训练 | 固定小样本适量训练能降低数据损失；换独立验证样本报告结果，不承诺每个随机 batch loss 单调 |
| 导出一致性 | Python 物理表 → 文件 → C++ 与内存传表一致；若引入 MLP，先比较其全候选输出表 |
| 输入/格式错误 | 空权重、错误维度、NaN/Inf、错误码哈希、S/N1 不匹配、错误 ms_type、越界 interchange 均明确失败 |
| 配置开关 | Neural=0 保留/移除 neural 可选字段时均正确读取其他配置；训练采样不要求模型文件存在 |
| 生命周期/线程 | create/decode/free 重复、异常路径、多 engine 并行、先释放 engine 后读取已复制 trace，结果正确且无持续内存增长 |
| seed/恢复 | 同帧 seed 与输入重复得到相同图；改变 batch 分组/线程数仍按帧复现；checkpoint 恢复再继续的下一步可对齐 |

梯度有限差分遵循 [PyTorch gradcheck 的解析/数值导数比较原则](https://docs.pytorch.org/docs/2.14/notes/gradcheck.html)。固定图 gradcheck 通过不代替真实动态路由检查，两项都做。

第一版首选 CPU float64 和单线程完成数学验收。后续引入并行/CUDA/float32 时重新校验数值和 tie-break 差异，不能沿用双精度通过的结论。

## 12. 后续模型与可行替代方案

### 12.1 静态嵌入 MLP：作为 pair 表的替代参数化

在主路径通过后，实现 `alpha/beta = f(E_v[v], E_slot[c], optional_iteration_embedding[k])`，由模型一次生成 [S,N,M] 表；无需改 C++ mask 或 autograd 接口。命名 E_slot 明确它是自适应行槽位，不暗示固定校验方程。

模型输入不依赖当前 LLR/图时，可以在部署前全部预计算成表。参数共享能否提高泛化由独立数据决定，不能写进验收前提。

### 12.2 动态图特征模型：不作为首版

若行槽位信息不足，可用当前 CN 度数、邻居 VN embedding 的置换不变聚合、当前可靠度绝对值和迭代位置产生消息参数。它显式利用实际方程结构，研究动机更充分。

但该模型不能在 batch 开始就生成一个静态全表覆盖所有后续状态，需要逐轮 `prepare_graph → Python模型生成当前参数 → C++执行当前步` 的 step API，或在 C++ 内实现参数网络。完整梯度还要经过其对 LLR 的依赖；不能沿用“静态表一次传入”的契约声称已支持。作为独立协议 v2 设计。

### 12.3 如果不愿实现完整 C++ 前向的 backward

可降低首版工程工作量：C++ 只负责 `prepare_graph(x.detach(), state)`，Python 用可微 tensor 运算完成 CN/VN；下一轮把新 x 交给 C++ 选图。训练不需要整帧自定义 backward，模型由普通 autograd 训练；部署仍用 C++ 完整译码。

这个替代方案数学上同样使用当前分支梯度，但训练时消息前向有一部分在 Python，不完全满足“训练前向全部在 C++”的偏好。仍需逐轮与生产 C++ 对齐，不能重新实现成标准固定图 BP。若主路径过重，优先采用此方案，而非伪造跨 DLL 梯度。

### 12.4 如果坚持 C++ 完全黑盒且不提供软轨迹/梯度

只能采用不依赖反向传播的参数搜索，例如有限差分、SPSA 或进化搜索。应将参数限制为全局或每迭代少量 α/β，使用相同随机帧对不同参数进行评价，控制噪声。

逐坐标有限差分每步成本随参数量增长；SPSA 每次方向估计虽只需两次目标评价，高维下的估计方差和调参成本仍可能很高。对一万余 pair 参数通常不是优先路径，也不能称为原 NOMS 的反向传播训练。硬 FER 目标需要大量帧才能分辨微小改动；能提供软损失更合适。

因此，原始想法的必要补充是梯度机制，不是“必须节点绑定”，也不是“必须可微高斯消元”。

## 13. 交付物与实施约束

完整代码改造结束时应交付：

- A 可独立运行的原 CLI、bridge DLL 与构建说明，固定/神经模式均可用。
- B 独立训练/评估/导出入口、锁定环境、示例配置和可恢复 checkpoint。
- 至少一个真实训练生成、带 provenance 的 v1 参数文件；随机初始化文件单独命名，不充当训练成果。
- 两端数学对齐和梯度测试日志、固定基线回归结果、独立验证 BER/FER 及统计量。
- 可复现数据/seed/config/model 哈希清单；原审查中的阻断问题逐项关闭。

建议实现后的命令形式（以下是待实现 CLI，不表示当前已存在）：

```powershell
# 在 A 构建 CLI 与 DLL，生成器按本机 MinGW/MSVC 选择
cmake -S . -B build-neural -DCMAKE_BUILD_TYPE=Release
cmake --build build-neural --config Release

# 在 B 的独立训练环境；配置中写入 DLL/码配置的明确路径
python -m pytest tests -k abp
python train_abp_neural.py --config configs/abp_neural_smoke.json
python -m abp_neural.evaluate --checkpoint runs/abp/best.pt --config configs/abp_neural_eval.json
python -m abp_neural.export --checkpoint runs/abp/best.pt --output runs/abp/params_v1.json
```

文档编写阶段没有安装依赖、实现 bridge 或运行上述训练命令。本文给出的是可实施且可验证的设计，不能保证具体码和配置上一定有 FER 增益；必须通过第 11 节测试及独立性能实验确认。

## 14. 依据与适用范围

- [Neural Offset Min-Sum Decoding](https://arxiv.org/html/1701.05931v3)：学习消息偏移及使用软输出损失的来源；本文动态 ABP 扩展与实现规格是针对本地代码的设计推导，不是该论文已经证明的结论。
- [PyTorch 自定义 autograd](https://docs.pytorch.org/docs/2.14/notes/extending.html#extending-torch-autograd)：外部前向接入反向传播的机制。
- [PyTorch gradcheck](https://docs.pytorch.org/docs/2.14/notes/gradcheck.html)：有限差分验收依据。
- [本地代码审查](ABP_NEURAL_REVIEW_2026-09-05.md)：已验证的 C++ 数值路径、训练断点、行变换反例与配置问题。

本文修正旧 `ABP_NEURAL_INTEGRATION.md` 中“校验节点身份不变”的论证，并补全其未规定的反向传播机制；不覆盖 PAC 编码构造理论、不改其他译码算法，也不把已有固定图训练结果作为本方案完成证据。
