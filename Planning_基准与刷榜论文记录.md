# 多智能体具身规划 — 基准引用量与刷榜论文记录

> **更新时间**：2026-12-28 · **数据源**：OpenAlex + Semantic Scholar 实时引文图谱（共扫描 900 篇施引文献） · **离线交互版**：[Planning_Benchmark_SOTA_Report.html](Planning_Benchmark_SOTA_Report.html)

## 一、全库 25 篇基准实时引用量排名

| # | 基准 | 年份/会议 | 展示状态 | 所属考场 | 实时引用量 | 已核实刷榜方法数 | arXiv |
|---|---|---|---|---|---:|---:|---|
| 1 | **TDW-MAT & C-WAH** | ICLR 2024 | 展示 | 室内多机物体操作类 | 556 | 18 | 2307.02485 |
| 2 | **MultiAgentBench (Minecraft)** | ACL 2025 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 471 | 2 | 2503.01935 |
| 3 | **PARTNR** | ICLR 2025 | 展示 | 室内多机物体操作类 | 176 | 8 | 2411.00081 |
| 4 | **OmniDrones** | IEEE RA-L 2024 | 展示 | 多足/人形/无人机物理集群控制类 | 118 | 2 | 2309.12825 |
| 5 | **MineCollab** | NeurIPS 2025 Workshop | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 39 | 2 | 2504.17950 |
| 6 | **TeamCraft** | arXiv 2024 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 35 | 0 | 2412.05255 |
| 7 | **MineLand** | arXiv 2024 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 28 | 1 | 2403.19267 |
| 8 | **CHAIC** | NeurIPS 2024 D&B | 展示 | 室内多机物体操作类 | 22 | 0 | 2411.01796 |
| 9 | **MQE** | IROS 2024 | 展示 | 多足/人形/无人机物理集群控制类 | 21 | 3 | 2403.16015 |
| 10 | **Ella** | arXiv 2025 | 展示 | 开放城市多机汇合与社交协作类 | 14 | 0 | 2506.24019 |
| 11 | **EnactToM** | arXiv 2026 | 展示 | 室内多机物体操作类 | 12 | 0 | 2605.09826 |
| 12 | **PillagerBench** | IEEE CoG 2025 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 10 | 0 | 2509.06235 |
| 13 | **DeliveryBench** | arXiv 2025 | 展示 | 开放城市多机汇合与社交协作类 | 10 | 1 | 2512.19234 |
| 14 | **MECoBench** | arXiv 2026 | 展示 | 室内多机物体操作类 | 6 | 0 | 2606.31966 |
| 15 | **AGOS-Bench** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 5 | 0 | 2609.08402 |
| 16 | **CoLMDriver (InterDrive)** | ICCV 2025 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 5 | 5 | 2410.17535 |
| 17 | **DroneCATS** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 4 | 0 | 2609.01404 |
| 18 | **HARL-A** | arXiv 2025 | 展示 | 多足/人形/无人机物理集群控制类 | 4 | 0 | 2510.01264 |
| 19 | **Lies-We-Can-See** | arXiv 2026 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 3 | 0 | 2608.30428 |
| 20 | **Sentinel Challenge** | ECCV 2026 | 展示 | 开放城市多机汇合与社交协作类 | 2 | 0 | 2605.26239 |
| 21 | **VehicleArena** | arXiv 2026 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 1 | 0 | 2609.35916 |
| 22 | **CoCoBench** | arXiv 2026 | 展示 | 室内多机物体操作类 | 0 | 0 | 2608.28266 |
| 23 | **HM3D-M3** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 0 | 0 | 2610.20121 |
| 24 | **MDrive** | arXiv 2026 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 0 | 1 | 2506.03152 |
| 25 | **COOK-E** | arXiv 2026 | 展示 | 室内多机物体操作类 | 0 | 0 | 2612.27404 |

## 二、重点基准刷榜方法三线表汇总

### TDW-MAT & C-WAH（CoELA · ICLR 2024）刷榜总榜（556 引）

ThreeDWorld 多机搬运（TDW-MAT，24/48 题，指标 Transport Rate ↑ / Efficiency Improvement ↑）与 VirtualHome 通信协作家务（C-WAH，10/50 题，指标 Steps ↓ / SR ↑）是多脑具身规划领域公认的“刷榜鼻祖基准”。下表按标准协议与协议变体分别呈现。

#### A. 标准协议（2 智能体 · TDW-MAT 3000 帧预算 / C-WAH 局部观测）

> 注：不同论文使用的底座模型（GPT-4 / GPT-4o / GPT-4o-mini / GPT-5 / Qwen / Llama）及是否开启 Oracle Perception 存在差异，已逐行注明输入条件与出处，切勿跨底座直接比裸分。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **CoELA (官方基线)** | ICLR 2024 | 真去中心化双脑 | GPT-4 / Llama-2 | TDW-MAT 24 题 & C-WAH 10 题（RGB-D 建图转文本 + 自然语言通信） | TDW-MAT TR ≈ 62.5%–71.0%（随感知设定）；C-WAH ≈ 60.4–70+ 步（基线参照） | arXiv:2307.02485 Table 1–2 |
| **REVECA** | AAAI 2025 (23引) | 真去中心化双脑 | GPT-4 / GPT-3.5 | TDW-MAT & C-WAH（信息相关性按需通信 + 相对邻近度 + 轨迹信念校验） | TDW-MAT TR 达 ~81.25%（跨房撞活显著减少），C-WAH 步数与通信频次双降 | arXiv:2405.16751 Table 1–2 |
| **COMBO** | ICLR 2025 | 去中心化（零通信视觉脑补） | 视频扩散世界模型 + LLM | TDW-Game / TDW-Cook（无语言通信，靠组合世界模型与束搜索推演队友意图） | 在零通信条件下显著提升多机协作完成率并逼近有通信基线（详见 TDW-MAT-CWAH.html Table 6F 单列） | arXiv:2404.10775 Table 1 |
| **CaPo** | ICLR 2025 (32引) | 去中心化元计划讨论 ⚠️无源码 | GPT-4 / GPT-4o-mini | TDW-MAT（w/o & w/ Oracle）& C-WAH；多轮讨论生成共享 Meta-Plan + 进度自适应重排 | TDW-MAT TR 约 73.3%–84.0%（较 CoELA +25% 效率增益，1000 步紧预算优势更明显）；C-WAH ~60.82 步（4o-mini） | arXiv:2411.04679 Table 1 |
| **CoTS** | CVPR 2025 (34引) | ⚠️ 高层 MCTS 仅 Alice 全局运行 | GPT-4 / GPT-4o-mini | TDW-MAT & C-WAH（协作蒙特卡洛树搜索 + 下游双机独立规划） | TDW-MAT TR 达 75.0%+（对比 CoELA 稳定提效）；C-WAH ~64.0 步（4o-mini） | CVPR 2025 Table 1 |
| **LIET (Learn as Individuals, Evolve as a Team)** | arXiv 2025 (9引) | 去中心化（关键帧广播 + 演化记忆） | GPT-4 / 开源 LLM | C-WAH（Vis. Obs. & Sym. Obs.）& TDW-MAT（仅在关键时间步广播通信） | C-WAH 视觉与符号感知下均刷新平均完成步数（↓），并在 TDW-MAT 保持高 TR | arXiv:2506.07232 Table 1–2 |
| **CoBel-World** | arXiv 2025 | 去中心化贝叶斯协作信念世界 | GPT-4o / Qwen3-32B | TDW-MAT & C-WAH（联合追踪物理环境与队友信念状态，零样本贝叶斯更新） | 相比 CoELA / CaPo：任务效率提升 +4% ~ +28%，同时通信 Token 开销暴降 22% ~ 79% | arXiv:2509.21981 Table 1–3 |
| **ELHPlan** | IROS 2026 (10引) | 去中心化长程高效规划 | GPT-4o / 开源 LLM | TDW-MAT & C-WAH（真值世界状态观测；指标 TR / Move Distance / Sim Steps / Token） | 在保持相当成功率/TR 下，仅消耗 SOTA 基线 30%–40% 的 Token 并显著减少冗余重叠路径 | arXiv:2509.24230 §IV Table 1–2 |
| **PCE** | ICLR 2026 (12引) | 真去中心化双脑（概率信念熵最小化） | 多 LLM 底座 | TDW-MAT & C-WAH（无内存作弊，以信念树与不确定性感知规划减少冗余通信） | 跨多款 LLM 底座在 TDW-MAT 与 C-WAH 的成功率与步数效率均稳定超越通信中心基线（Token 开销持平） | arXiv:2602.04326 Table 1–2 |
| **AgenticCache** | MLSys 2026 (9引) | 真去中心化双脑（语义动作缓存） | GPT-5 / 多模型 | TDW-MAT（面向 CoELA 构建逐机独立语义缓存 + 异步规划；源码仅发模板消息） | TDW-MAT (GPT-5)：端到端时延 41.34h → 22.27h（-46%），Token 5.8M → 4.1M，花费 $40.50 → $27.70；跨 4 基准均提 +22% SR / -65% 时延 | arXiv:2604.24039 Table 1–3 |
| **LLawCo** | ICML 2026 (4引) | 真去中心化双脑（协作法则微调） | 4 款开源/闭源 LLM | TDW-MAT & PARTNR-Dialog（从失败轨迹提炼 5 条结构化协作法则微调双脑） | 跨 4 款底座在 TDW-MAT 平均成功率 +6.8%（优于 SOTA 开源通信框架），显著降低冲突与废话 | arXiv:2606.28182 Table 1–2 |
| **FRAME (Edge Fact-Grounded Arbitration)** | arXiv 2026.12 | 半中心化事实仲裁 + 4B 端侧 VLM | Qwen3-VL-4B-Instruct | TDW-MAT & PARTNR（共享事实协调记忆 + 冲突仲裁，面向边缘小模型） | 4B 小模型在 TDW-MAT 上将 TR 从 71.25% 提至 79.17%（SR 4.17% → 16.67%），超越 32B 基线 | arXiv:2612.22655 Table I |
| **BeliefAct (Grounded in Imagination)** | arXiv 2026.11 | 开放世界假设-验证信念规划 | Gemini 3.8 Flash / GPT-6.1 | C-WAH 标准 2 机（自由形式概率假设 + 检验动作更新） | C-WAH Table 9 刷新最低步数 39.2 步（低于 PCE 41.7 / BSG 43.3）、路径 33.2m，LLM 调用仅 24.0 次（较 PCE 暴降 60%） | arXiv:2611.37955 Table 9 |

#### B. 协议变体 / 扩展设定（单独列出，不与标准 2 机协议混比）

> 遵循仓库规范：以下 3 篇在任务人数（N≥3）、隐藏强协作约束（HiddenCoop）或多性格在线 RL 设定上改动了评测协议，故单独建表。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **Organized-LLM-Agents** | IEEE TCSS 2025 (140引) | 分层/多组织结构演化（N≥3） | GPT-4 / AutoGen | C-WAH 扩展至 N≥3 智能体 + 多种人类组织层级（树/链/平级）+ 自动批评演化 | 在 N≥3 多机家务场景显著降低总步数与领导者消息冗余，验证动态组织结构优于固定拓扑 | arXiv:2403.12482 Table 1–3 |
| **DPGP** | arXiv 2026 | 真去中心化交替领航联合 A* | LLM 0–4 发现先验 + 联合 A* | HiddenCoop 变体：C-WAH 100 题 & TDW-MAT 48 题（隐藏强双人协作搬运约束） | 强协作任务成功率：C-WAH 达 99.3%、TDW-MAT 达 58.3%，同时大幅压缩执行时间与 Token | arXiv:2610.26359 Table 1–2 |
| **CollabBench (GiGPO)** | ICML 2026 | 在线多脑 RL（策略 LLM + 30 性格队友 + 裁判） | Qwen RL 微调 (32路 Ray GiGPO) | C-WAH-MultiPlayer（引入 30 类大五人格独立 LLM 队友 + 情感/交互性裁判） | 通过 GiGPO 在线强化学习同时提升任务完成率与 5 分制 Helpfulness / Trustfulness / Empathy 得分 | ICML 2026 Table 1–2 |
| **QD-Plan (Quality-Diversity Policy Archive)** | ACM MM 2026 | 质量-多样性策略库 + 卡死回滚切换 | GPT-4 / LLaMA-2 / CoLLaMA-2 | 单机 TDW-MAT（2000 步预算上限，行为空间归档 + 停滞检查点切换） | GPT-4 w/ QD 达 Food 51% / Stuff 43% / Total 47%（优于 CoELA 39%、ReAct 24%、Reflexion 27%）且省 Token | arXiv:2608.08523 Table 1–2 |
| **From Belief Inference to Task Action** | arXiv 2026.10 | C-WAH 非对称 ToM 信念-行动断层评测 | Qwen3.5 / Claude 5.5 / Gemini 3.1 / GPT-6.1 | C-WAH 218 固定节点 + 40 闭环续写任务（对比直接决策与注入真值信念） | 揭示心智推断与执行断层：注入真值信念可令 Qwen3.5-27B 从 55.0% 升至 75.0%，GPT-6.1 Sol 达 100% | arXiv:2610.34759 Table 1 |

### PARTNR（Habitat 3.0 · ICLR 2025）刷榜总榜（176 引）

Meta AI 100k 住宅人机协作基准（Habitat 3.0 / HSSD，标准评估分片 val 1,000 题 / val_mini 369 题，纯文本 WorldGraph 输入，核心指标 SR / PC / Simulation Steps）。

#### 标准 PARTNR & 解耦/对话协议扩展刷榜对比

> 注意：PARTNR 默认脚本存在部分共享图内存，ObserveSharePredict 与 LLawCo（PARTNR-Dialog）分别在严格解耦与多轮对话协议下汇报成绩，已单行注明。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **PARTNR (官方基线：Centralized / Decentralized ReAct)** | ICLR 2025 (176引) | 去中心化双脑（纯文本 WorldGraph） | Llama-3-70B / GPT-4o | PARTNR val (1,000) & val_mini (369)，事件驱动异步 Replan + EBNF CFG | 暴露 SOTA LLM 在长程时序/异构约束下易冲突且步数远高于人类（成为后续全部方法的参照基线） | arXiv:2411.00081 Table 2–4 |
| **Planning with an Embodied Learnable Memory (EPM)** | ICLR 2026 (3引) | 统一 VLM 可学习具身记忆（含微调） | VLM + 模仿学习 + 动态难度微调 | PARTNR 基准任务（引入可学习 Embodied Perception Memory 替代静态上下文） | 相比强规划基线，在 PARTNR 上取得最高 +55% 任务成功率相对提升 | ICLR 2026 Conference Paper |
| **LLawCo (PARTNR-Dialog)** | ICML 2026 (4引) | 真去中心化双脑（协作法则微调） | 4 款 LLM 底座 | PARTNR-Dialog（扩展对话协作协议，从失败轨迹归纳 5 条协作法则） | 跨 4 款底座在 PARTNR-Dialog 上平均成功率 +4.5%（优于开源通信框架），冗余消息显著下降 | arXiv:2606.28182 Table 1 |
| **ObserveSharePredict (OAS × KE × OANA)** | TMLR 2026 / arXiv (2引) | 严格双边解耦去中心化双脑 | 多款开源/闭源 LLM | Decoupled PARTNR（复用 val_mini，2×2×2 析因拆解同室观测/知识交换/预测队友动作） | 完整汇报 8 种信息组合的 SR / PC / Simulation Steps / Excess Effort (EE%)，揭示噪声 KE 与 OANA 预测对减少多余劳动的量化贡献 | arXiv:2610.16895 Table I & III |
| **Aligning World Models Through Dialogue** | SIGDIAL 2026 (8引) | 去中心化双脑（自然语言世界模型对齐） | 主流对话 LLM | PARTNR 部分可观测下启用自然语言对话信道对齐双方局部世界模型 | 反直觉发现：对话将动作冲突大降 40–93 个百分点，但因幻觉与对齐缺口反而导致整体 SR 低于静默基线 | arXiv:2605.12920 Table 1–2 |
| **Evaluation of Habitat Robotics using LLMs** | IEEE HPEC 2025 (2引) | LLM 规划评测与对比分析 | 多款商用/推理 LLM | Habitat / PARTNR 评测管线横评不同 LLM 推理耗时与完成率权衡 | 给出不同规模 LLM 在 Habitat 人机协作中的成功率—延迟帕累托曲线（o3-mini 达 77% SR / 92% PC） | arXiv:2507.06157 Table II |
| **FRAME (Edge Fact-Grounded Arbitration)** | arXiv 2026.12 | 半中心化事实仲裁 + 异构大小模型协同 | Qwen3-VL-4B / GPT-5.5 | PARTNR 标准评测 + 异构双脑配对实验（Table I & III） | Qwen3-VL-4B SR 从 26.79% 升至 44.64%（GCR 48.02% → 63.15%）；异构 Qwen3-4B+GPT-5.5 达 55.36% SR / 76.81% PC | arXiv:2612.22655 Table I & III |
| **ROTE (Modeling Others' Minds as Code)** | ICLR 2026 (11引) | 代码程序合成 + 概率伙伴心智推断 | DeepSeek-Coder-16B / Llama-3.1-8B | PARTNR LLM Agent 轨迹单步伙伴动作预测协议（Table 3） | PARTNR 预测准确率达 0.537（DeepSeek-Coder-16B）与 0.510（Llama-3.1-8B），较 NLLM 提升 +34–42pp、碾压 AutoToM (0.05) | arXiv:2510.01272 Table 3 |

### OmniDrones（118 引）· MQE（21 引）· HARL-A（4 引）物理集群基准刷榜状态（143 引）

3 个 NVIDIA Isaac 物理多机集群基准均以原生分布式 MARL 算法库提供标准排行榜，后续引用论文主要在真机迁移（Sim-to-Real）与异构策略优化方向展开评测。

#### 官方 MARL 排行榜与高引后续实证研究

> 均为非 LLM 的连续物理策略多脑（独立 actor_params 或按 agent_id 切分观测/动作）。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **OmniDrones 官方基准套件 (HAPPO / MAPPO / QMIX / MATD3)** | IEEE RA-L 2024 (118引) | 去中心化独立策略参数（非 LLM） | TorchRL MLP/Attention/GRU | Formation (7机) / TransportHover (4机缆绳吊运) / PayloadTrack / Rearrange（含下洗气流） | 建立 10+ 无人机物理任务标准基线：HAPPO 在异构与强耦合吊运任务中稳定性优于共享权重 MAPPO | arXiv:2309.12825 Table II–IV |
| **What Matters in Zero-Shot Sim-to-Real RL for Quadrotor Control?** | IEEE RA-L 2025 (47引) | 基于 OmniDrones 物理引擎系统实证 | PPO / 域随机化 + 动作空间消融 | 基于 OmniDrones 仿真到真机零样本迁移系统消融（观测/动作空间/延迟/下洗动力学） | 量化对比 4 种动作空间（CTBR vs 电机推力）与域随机化因素对真机零样本追踪误差的决定性影响 | arXiv:2412.11764 Table I–III |
| **MQE 官方多四足套件 (DPPO / JRPO / MAT / PPO)** | IROS 2024 (21引) | 分层多四足 MARL（非 LLM） | OpenRL + 冻结 Go1 步态底盘 | 11 类 Go1 任务（赶羊 / 推箱 / 跷跷板 / 开门 / 足球 / 拔河 / 摔跤） | MAT 在 Level-2 赶羊最佳，Level-3 推箱与足球原论文均未解；1,000 并行环境达 22k–27k FPS | arXiv:2403.16015 Fig. 3 & Table II |
| **IWoL (Unifying Agent Interaction and World Info)** | arXiv 2025.09 (3引) | 交互-世界联合隐表征（支持零通信/显式通信双模） | MARL Representation Learning | MQE 三大高难任务实测：Go1Gate / Go1Sheep Hard / Go1Seesaw（4 seeds） | 首张 MQE 外部数值 SOTA 榜：Ex-IWoL 在 Go1Gate 达 99.3% SR；零通信 Im-IWoL 在 Go1Sheep Hard 达 48.2%（MAT 仅 16.8%），Avg Rew 2515.9 较 MAT +139% | arXiv:2509.25550 Table 1 |
| **Skills2Strategy (Online World-Model + MPC Teacher)** | arXiv 2026.11 | 在线技能世界模型 + MPC 教师蒸馏去中心化策略 | Model-Based MARL + 预训练移动/带球/射门技能 | MQE Level-3 难题多四足机器人足球自博弈（10 seeds，40M 联合步） | 攻克多狗足球协同：对阵 MAPPO 胜率 59.47%、对阵离散 MAPPO 胜率 93.72%，40M 步全赛胜率达 80.0% | arXiv:2611.39423 Tables 1–2 |

### 2024–2026 新兴展示基准追踪（CHAIC / Ella / EnactToM / DeliveryBench / MECoBench / AGOS / DroneCATS / Sentinel / CoCoBench / HM3D-M3 / COOK-E）（73 引）

以下 11 篇展示基准大多发表于 2025 下半年至 2026 年底（含 2024 年底 CHAIC），OpenAlex 实时引用量处于 0–22 区间。其中 DeliveryBench 已出现外部脚手架评测论文 AgentSpec，其余基准当前主要由官方论文自带多模型横评构成初始榜单。

#### 早期外部刷榜追踪与官方前沿榜单状态

> 适合作为后续新方法抢占“首篇外部 SOTA”的高价值靶标基准。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **AgentSpec (评测 DeliveryBench 脚手架)** | arXiv 2026 (4引) | 受控组合具身 Agent 脚手架分析 | 多款前沿 VLM | 在 DeliveryBench 等长程具身环境上系统拆解记忆/规划/工具脚手架组件贡献 | 结合 DeliveryBench 官方榜单（人类 >$50/h，闭源 GPT-5/Gemini-2.5-Pro 正收益，开源 VLM 易亏损），量化脚手架设计对长程收益与违规率的影响 | arXiv:2606.14674 |
| **CHAIC (22引) / Ella (14引) / EnactToM (12引)** | 2024–2026 | 官方多脑基准（尚无独立外部多脑刷新） | GPT-4o / Claude / Qwen-VL | CHAIC 8 类受限场景；Ella 15 市民 IB/LQ；EnactToM 300 题 2–4 机 ToM | OpenAlex 全量 46 篇施引文献复查：绝大部分为综述或相关工作引用（EnactToM 1 篇视频推理引用未在 Habitat 3D 闭环刷榜），外部 SOTA 榜仍空缺 | OpenAlex 2026-12-28 实查 |
| **MECoBench (6引) / AGOS-Bench (5引) / DroneCATS (4引) / Sentinel (2引) / CoCoBench (0) / HM3D-M3 (0) / COOK-E (0)** | 2026 新发 | 2026 下半年最新旗舰基准 | GPT-4o / GPT-5 / Gemini-2.5 / Qwen2.5-VL | 覆盖 AI2-THOR D1–D4、VirtualHome 5 协议、HM3D 三模态、UE4 空地协同、UE5 4 机航拍、MuJoCo 全身厨房 | 发布时间在 2026.05–2026.12，尚未出现外部方法论文刷榜，当前以各基准官方页面内建的多模型对比表为起点 | OpenAlex 2026-12-28 实查 |

### 【附录】已保留隐藏类（Minecraft 6 篇 + 多车驾驶 3 篇）引用与刷榜追踪（592 引）

对应 main.html 中折叠保留的 6 篇 Minecraft 与 3 篇多车闭环驾驶基准：其中 MultiAgentBench (471 引)、MineCollab (39 引)、TeamCraft (35 引)、MineLand (28 引) 与 CoLMDriver-InterDrive 已有明确外部方法刷榜。

#### Minecraft 与 CARLA 驾驶类核心刷榜方法

> 仅作完整谱系对照归档，不改变 main.html 默认隐藏这两类的展示策略。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **Scaling Teams or Scaling Time? (LLMA-Mem)** | arXiv 2026 (17引) | 角色私有终身记忆多脑 | 多款 LLM 底座 | MultiAgentBench（含跨团队规模与终身记忆时间维度双轴评测） | 揭示单纯扩团队规模呈非单调收益天花板，而角色私有终身记忆（LLMA-Mem）在提高 Task Score / Coordination Score 同时降低 Token 成本 | arXiv:2604.03295 Table 1–3 |
| **RoMem (Role-Owned Memory with Collaboration Traces)** | arXiv 2026.12 | 角色私有原始记忆池 + SegmentGraph 协作轨迹图 | DeepSeek / Qwen3.8 / GPT-5.6 | MARBLE / MultiAgentBench 四域（Coding/Research/Database/Bargaining）+ G-Memory | 11 项总均分达 67.94（超最强基线 DECENTMEM 62.25 达 +5.69 分），Coding TS 62.00 / Database TS 74.00 / Bargaining CS 93.68 全面刷新 | arXiv:2612.17124 Table 1 |
| **MindForge** | NeurIPS 2025 (15引) | 双线程双世界模型 ToM（⚠️ 线程串扰 bug） | GPT-4o / DSPy | Minecraft (MineCollab / MineLand 协作建房与生存) | 通过对话实时维护自我/队友双世界模型显著提升协作完成率 | arXiv:2411.12977 Table 1 |
| **CoLMIN & LangCoop** | TMM 2026 / CVPR 2025 | CARLA 多车协商 / 异构双 VLM | GPT-4o-mini / Gemini / Qwen-VL | 基于 CoLMDriver-InterDrive 46 条高危交互路线闭环扩展评测（2–8 车） | CoLMIN 无/有背景车 DS 达 90.12 / 78.93（SR 0.81 / 0.67）；LangCoop 验证跨模型异构双 VLM 协同驾驶 | IEEE TMM 2026 / arXiv:2504.13406 |
| **When2Go (Route-Time Conflict Maps)** | arXiv 2026.11 | V2V 意图共享 + 路径-时间冲突图 + 路权顺序门 | LiDAR 端到端单模型跨三榜 | 同时评测 InterDrive（无车+有车 46 路）与 MDrive（225 场景三子集） | 双榜破纪录：InterDrive 无车 DS 97.79 (SR 0.89) / 有车 DS 90.70 (SR 0.75) 远超 CoLMIN；成为 MDrive 首篇外部 SOTA（DS 88.16 / 95.0% 无碰撞） | arXiv:2611.13494 Table 1 & 4 |
| **CoDriveD2T (Decision-to-Trajectory Grounding)** | arXiv 2026.12 | 动力学感知 LLM 协商 LCDM + 边界对齐 OBA + 轨迹精修 STR | LLM 共识 + 运动学轨迹细化 | InterDrive 46 路无背景车与有背景车闭环双榜 | 刷新 LLM 协商 SOTA：无车 DS 91.87 (SR 0.84, LC 75.99)、有车 DS 79.34 (SR 0.76, LM 100%)，单路耗时 27.56s 优于 CoLMDriver | arXiv:2612.09397 Table 1–2 & 5 |
| **CoSafe (Cooperative Runtime Safety Assurance)** | arXiv 2026.11 | RSU 场景级多车运行期安全监测与轨迹接管层 | ADS 无关插件（适配 7 类 ADS） | InterDrive 46 路混合交通（对接 TCP / CoDriving / CoLMDriver / UniAD / VAD 等） | 平均提升 DS +70.03%、安全违规暴降 87.80%（TCP-CoSafe DS 92.42 / SR 82.61%；CoLMDriver-CoSafe DS 91.16 / Coll 18→6） | arXiv:2611.06204 Table I–II |

