# ABP + 黑盒调参（Black-box Tuning）实验方案

> 状态：设计文档，待实现
> 日期：2026-09-05
> 定位：**对照实验**——验证"C++ 译码器作为黑盒 + Python 端无梯度调参"这条最简路线的真实效果，
> 为后续可微训练路线（见 [ABP_NEURAL_INTEGRATION.md](ABP_NEURAL_INTEGRATION.md)）提供 baseline。

## 1. 实验目的与假设

原想法：Python 端持有一组 α/β 参数 → 传给 C++ ABP 译码器 → C++ 按当前校验矩阵
mask 使用参数完成译码 → 译码结果（FER/BER）返回 Python → Python 更新参数。

已明确的缺陷：**梯度无法穿过 C++ 黑盒**，`∂loss/∂θ` 不存在，无法反向传播。
本实验要量化回答的问题是：

> 放弃梯度后，只靠"评估—比较—更新"的搜索，能把 α/β 调到什么程度？
> 与手工调参（全局 2 参数）和可微训练（未来工作）各差多少？

预期结论（先验判断，实验验证）：
- 全局 α/β 两个标量：黑盒搜索 ≈ 手工网格搜索，应能持平或略优（搜索更系统）；
- 降维结构化参数（每节点 / 低秩）：黑盒可挖出手工调不出的增益，但收敛慢；
- 全 N×M 表（6656 参数）：黑盒搜索**不可行**（评估次数爆炸），这是本路线的天花板。

## 2. 为什么没有梯度也值得一试

两个对黑盒搜索极其有利的代码事实（已核实）：

### 2.1 公共随机数（CRN）天然成立

三个随机源互相独立，且都与译码过程和 β 参数无关：

| 随机源 | 实现 | 种子 | 位置 |
|--------|------|------|------|
| AWGN 噪声 | 每线程独立 LCG | `173 + tid*1000` | [Simulation.cpp:308-311](../Simulation.cpp#L308-L311) |
| 信息比特 | 每线程 `mt19937` | `731 + tid*10000` | [Simulation.cpp:315](../Simulation.cpp#L315) |
| Deg-2 行置换 | thread_local `mt19937` | `173 + tid*10000` | [CTool.cpp:225-227](../CTool.cpp#L225-L227) |

帧→线程的分配是 `omp for schedule(static)`，固定不变。因此**同一台机器、同一线程数、
同一 SNR 下，两组不同 β 参数看到的是完全相同的 N 个信道实现**。
成对比较（A 的 FER vs B 的 FER 在同一噪声集上）的方差远小于独立采样的方差——
这是黑盒搜索唯一但重要的方差抑制手段，实验设计必须围绕它展开（见 §5.3）。

### 2.2 推理端链路已 100% 建成

`neural_params.json` → `load_neural_params` → `precompute_beta_lookup` →
`ABP_MSA` 内查表（[Decode.cpp:923-929](../Decode.cpp#L923-L929)）这条链路已实现并验证。
黑盒路线只是把"这张表由 MLP 生成"改成"这张表由搜索算法直接给出"，**C++ 译码核心零改动**。

## 3. 架构

```
┌──────────────────────────────────────────────────────┐
│  Python 驱动 (blackbox_tune.py)                       │
│                                                        │
│   参数向量 θ ──展开──> beta_table [128×52]            │
│        │                            │                  │
│        │                    写 neural_params.json      │
│        │                    重写 Profile.txt           │
│        │                    (固定 SNR、固定帧数)        │
│        ▼                            │                  │
│   优化器: 成对比较坐标下降  ───────> subprocess 调用    │
│   (CRN 下 A/B 对比)                  ABPDecoder.exe    │
│        ▲                            │                  │
│        │                            ▼                  │
│   更新 θ  <──── 解析 FER/BER  <── stdout / 结果文件     │
└──────────────────────────────────────────────────────┘
```

每个"评估"= 一次完整的 exe 运行（固定 SNR、固定帧数、一组 β 表）。

## 4. C++ 端改动（仅 1 个文件，约 25 行）

**只需改 [NeuralBeta.cpp](../NeuralBeta.cpp)，其余文件不动。**

### 4.1 改动一：`load_neural_params` 支持 `beta_table` 直载

新增 JSON 格式（黑盒专用，与 embedding/MLP 格式互斥）：

```json
{
  "N": 128,
  "M_ABP": 52,
  "beta_table": [[0.15, 0.15, ...52列], ...128行]
}
```

在 `load_neural_params` 的维度校验（N/M_ABP mismatch 检查）之后、
embedding 内存分配之前插入：

```cpp
// ===== 黑盒模式: 直接加载 N x M_ABP 的 β 表（无 embedding/MLP）=====
const JsonVal* btab = obj_get(root, "beta_table");
if (btab != nullptr) {
    ADP->beta_lookup = new double[ADP->N * ADP->M_ABP];
    int got = fill_double_2d(*btab, ADP->beta_lookup, ADP->N, ADP->M_ABP);
    if (got != ADP->N * ADP->M_ABP) {
        printf("NeuralBeta: beta_table incomplete (%d/%d entries)\n",
               got, ADP->N * ADP->M_ABP);
        free_neural_params(ADP);
        return -1;
    }
    printf("NeuralBeta: loaded beta_table %dx%d (blackbox mode)\n",
           ADP->N, ADP->M_ABP);
    return 0;   // E_v/E_c/MLP 保持 nullptr，不会用到
}
```

### 4.2 改动二（必须，否则崩溃）：`precompute_beta_lookup` 跳过已填充的表

[Initial.cpp:741](../Initial.cpp#L741) 在 load 成功后**无条件**调用
`precompute_beta_lookup`，它会重新 `new beta_lookup`（泄漏）并调用
`mlp_forward`（读 `E_v == nullptr` → 段错误）。函数开头加一行守卫：

```cpp
void precompute_beta_lookup(struct ADPStruct* ADP) {
    if (ADP->beta_lookup != nullptr) return;  // beta_table 模式已直接填充
    ...  // 原有逻辑
}
```

### 4.3 可选清理（不影响功能）

- [Initial.cpp:729-734](../Initial.cpp#L729-L734) 中 load 前的 6 行 `new` 预分配是
  多余的（load 内部会重新分配，当前存在一次性泄漏），可删；黑盒模式下无害。
- α 的逐边学习（`alpha_table`，对应 ms_type=1/3 的乘法项）本期**不做**，
  保持全局 `alpha_factor`；如果 β 路线有效再扩展，改法完全对称。

### 4.4 不需要改的部分

| 文件 | 原因 |
|------|------|
| Decode.cpp | 查表代码已存在，`beta_lookup` 有值即生效 |
| Simulation.cpp | 结果输出格式可被 Python 直接解析 |
| Initial.cpp / Struct.h / define.h | 无新字段需求 |

## 5. Python 端设计（新文件 `blackbox_tune.py`，约 300 行）

### 5.1 一次评估的流程

```python
def evaluate(theta, snr, frames, workdir) -> dict:
    table = expand(theta)                      # 参数向量 → 128×52 表
    write_params_json(workdir / "neural_params.json", table)
    write_profile(workdir / "Profile.txt", snr=snr, frames=frames)
    # Profile 关键行:
    #   Neural Beta: 1 / Model File: <绝对路径> / Train Mode: 0
    #   Start SNR == End SNR（单点）, Least Test Frame: frames,
    #   Least Error Frame: 10**9（禁止错误帧提前停，保证 CRN 帧数一致）
    run([exe, str(workdir / "eval_out")], cwd=workdir)
    return parse_stdout(...)                   # 取最后的 "SNR NTF NEF ... FER BER" 行
```

注意：
- 每次 eval 用独立的 output prefix（`WriteResult2File` 是 append 模式），避免解析到历史行；
- `Least Error Frame` 必须设大——它触发的提前停止会让不同参数在不同帧数停，
  **破坏 CRN 可比性**；
- 评估期间不要改线程数（帧→线程映射随线程数变化）。

### 5.2 参数化层级（实验自底向上推进）

| 层级 | θ 维度 | 展开 β(v,c) | 说明 |
|------|:---:|------------|------|
| L0 | 1 | `β`（全表常数） | 等价手工调 β，管线正确性验证 |
| L1 | 2 | `α`（全局）+ `β`（全局） | 等价手工调 α/β 网格 |
| L2 | 128 | `β_v`（每变量节点一个） | `β(v,c) = β_v[v]` |
| L3 | 128+52 | `β_v[v] + γ_c[c]` | 行列可分结构（低秩一阶） |
| L4 | 6656 | `β_table` 全自由 | **不在黑盒路线做**，留给可微训练 |

β 经 `softplus` 保证非负：`β(v,c) = softplus(raw_θ)`。

### 5.3 优化器：CRN 成对比较坐标下降

不用遗传/ES 这类种群算法（每次评估 1~3 分钟，种群预算爆炸）。
坐标下降在 CRN 下效率最高：

```
初始化 θ（L0/L1 用网格扫描定初值；L2/L3 用 L1 最优解广播初始化）
repeat:
    for 每个坐标 i:
        for δ in {+step, -step}:
            θ' = θ; θ'[i] += δ
            r = evaluate(θ')          # 与 θ 的当前最优 eval 同帧数同 SNR
            if r.FER < best.FER - margin:   # margin: 防噪声假下降，见下
                θ = θ'; best = r
    step *= 0.5（衰减）
until step < step_min 或预算耗尽
```

要点：
- **margin（不跌阈值）**：只有 FER 下降超过统计噪声才接受。20000 帧下
  FER≈7e-3 期望 ~140 错误帧，独立采样相对 σ≈8.5%；CRN 成对比较下有效方差更小，
  实践上 margin 取 3%~5% 相对降幅即可；
- **确定性优先**：所有 evaluate 用完全相同的 SNR 和帧数，保证成对可比；
- **断点续跑**：每轮 θ/best/history 落盘 JSON，脚本可中断重启。

### 5.4 预算估算（基于实测 ~120 帧/秒 @ 28 线程）

| 配置 | 单次评估 | L0 网格(21点) | L1 网格(21×21) | L2 一轮坐标下降 |
|------|---------|--------------|----------------|----------------|
| 20000 帧 | ~3 min | 1 h | **过慢，改坐标下降 ~1 h** | 256 次 ≈ 13 h |
| 5000 帧（粗调） | ~45 s | 15 min | ~30 min | 256 次 ≈ 3.2 h |

推荐流程：L0/L1 网格（20000 帧确认基线）→ L2/L3 粗调（5000 帧）→
Top-3 候选用 20000 帧复评 → 最终候选跑完整 SNR 扫描曲线对比。
**总预算约 1~2 天墙钟时间**，可夜间挂机。

### 5.5 结果判读

1. **L1 vs 手工调参**：应基本持平（同是全局参数），验证管线；
2. **L2/L3 vs L1**：增益主要来自"可靠/不可靠比特需要的 β 不同"——
   这正是上一轮 git 历史里"可靠/不可靠分组 α/β"（commit bc73d0d 移除的机制）的
   神经化版本，有理由期待可测的增益（目标 >0.1 dB）；
3. **L2/L3 vs 未来可微训练**：差值即"梯度信息的价值"，是本实验最重要的产出；
4. **失败模式判读**：若 L2/L3 在 CRN 下都无法稳定优于 L1，说明 β 的节点间差异
   信号弱于评估噪声，结论同样是有效的（说明必须上梯度）。

## 6. 已知限制与风险

| 风险 | 影响 | 缓解 |
|------|------|------|
| 评估噪声 vs 参数信号 | 坐标下降卡在噪声里 | CRN + margin + 两级帧数（粗/精） |
| 单 SNR 点过拟合 | β 只对该点最优 | 主调 2.0 dB，2.5/1.5 dB 抽查；或 L* 联合两点目标 |
| CN 侧行身份漂移（GE 行变换+Deg2，见评审文档） | L3 的 γ_c 学到的是"平均行为" | 接受；这也是与可微路线对比时两法共同的天花板 |
| 墙钟时间长 | — | 夜间挂机 + 断点续跑 |
| Profile 解析错位坑（use_neural_beta=0 时不消费 Neural 行） | 脚本切换模式时 | 驱动脚本始终写 use_neural_beta=1，不触发 |

## 7. 实施清单

- [ ] C++：`NeuralBeta.cpp` 两处改动（§4.1、§4.2），重编译验证
- [ ] Python：`blackbox_tune.py`（评估函数 + Profile 生成 + stdout 解析 + 坐标下降 + 断点续跑）
- [ ] L0 网格：验证端到端管线 + 与手工 β 复现一致性（β=0 应精确复现当前 FER）
- [ ] L1 网格：全局 α/β 最优值（对照手工调参结果）
- [ ] L2/L3 坐标下降：主体实验
- [ ] 汇总报告：各层级 FER 曲线 + 与手工调参/固定参数的对比结论
