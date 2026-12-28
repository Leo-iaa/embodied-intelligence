# 多智能体具身规划 — 基准引用量与刷榜论文记录

> **更新时间**：2026-12-28 · **数据源**：OpenAlex + Semantic Scholar 实时引文图谱（共扫描 900 篇施引文献）+ 25 篇基准与 24 篇刷榜方法原文表格逐字核验 · **离线交互总榜**：[Planning_Benchmark_SOTA_Report.html](Planning_Benchmark_SOTA_Report.html) · **每篇基准页内嵌三线表**：全部 25 篇基准 HTML 均已新增「⑥ 刷榜展示」（共 69 张子表 / 597 条零编造实测行）

## 一、全库 25 篇基准实时引用量排名

| # | 基准 | 年份/会议 | 展示状态 | 所属考场 | 实时引用量 | 已核实刷榜方法数 | arXiv |
|---|---|---|---|---|---:|---:|---|
| 1 | **TDW-MAT & C-WAH** | ICLR 2024 | 展示 | 室内多机物体操作类 | 556 | 14 | 2307.02485 |
| 2 | **MultiAgentBench (Minecraft)** | ACL 2025 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 471 | 1 | 2503.01935 |
| 3 | **PARTNR** | ICLR 2025 | 展示 | 室内多机物体操作类 | 176 | 6 | 2411.00081 |
| 4 | **OmniDrones** | IEEE RA-L 2024 | 展示 | 多足/人形/无人机物理集群控制类 | 118 | 2 | 2309.12825 |
| 5 | **MineCollab** | NeurIPS 2025 Workshop | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 39 | 2 | 2504.17950 |
| 6 | **TeamCraft** | arXiv 2024 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 35 | 0 | 2412.05255 |
| 7 | **MineLand** | arXiv 2024 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 28 | 1 | 2403.19267 |
| 8 | **CHAIC** | NeurIPS 2024 D&B | 展示 | 室内多机物体操作类 | 22 | 0 | 2411.01796 |
| 9 | **MQE** | IROS 2024 | 展示 | 多足/人形/无人机物理集群控制类 | 21 | 1 | 2403.16015 |
| 10 | **Ella** | arXiv 2025 | 展示 | 开放城市多机汇合与社交协作类 | 14 | 0 | 2506.24019 |
| 11 | **EnactToM** | arXiv 2026 | 展示 | 室内多机物体操作类 | 12 | 0 | 2605.09826 |
| 12 | **PillagerBench** | IEEE CoG 2025 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 10 | 0 | 2509.06235 |
| 13 | **DeliveryBench** | arXiv 2025 | 展示 | 开放城市多机汇合与社交协作类 | 10 | 1 | 2512.19234 |
| 14 | **MECoBench** | arXiv 2026 | 展示 | 室内多机物体操作类 | 6 | 0 | 2606.31966 |
| 15 | **AGOS-Bench** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 5 | 0 | 2609.08402 |
| 16 | **CoLMDriver (InterDrive)** | ICCV 2025 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 5 | 2 | 2410.17535 |
| 17 | **DroneCATS** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 4 | 0 | 2609.01404 |
| 18 | **HARL-A** | arXiv 2025 | 展示 | 多足/人形/无人机物理集群控制类 | 4 | 0 | 2510.01264 |
| 19 | **Lies-We-Can-See** | arXiv 2026 | 隐藏保留 | 可编辑体素沙盒类（Minecraft） | 3 | 0 | 2608.30428 |
| 20 | **Sentinel Challenge** | ECCV 2026 | 展示 | 开放城市多机汇合与社交协作类 | 2 | 0 | 2605.26239 |
| 21 | **VehicleArena** | arXiv 2026 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 1 | 0 | 2609.35916 |
| 22 | **CoCoBench** | arXiv 2026 | 展示 | 室内多机物体操作类 | 0 | 0 | 2608.28266 |
| 23 | **HM3D-M3** | arXiv 2026 | 展示 | 多机广域协同目标搜索类 | 0 | 0 | 2610.20121 |
| 24 | **MDrive** | arXiv 2026 | 隐藏保留 | 连续动力学多车闭环驾驶类 | 0 | 0 | 2605.10904 |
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
| **COMBO** | ICLR 2025 | 去中心化（零通信视觉脑补） | 视频扩散世界模型 + LLM | TDW-Game / TDW-Cook（独立零通信协议，靠组合世界模型与束搜索推演队友意图） | 在零通信条件下显著提升多机协作完成率并逼近有通信基线（详见 `TDW-MAT-CWAH.html` Table 6F 单列对照） | arXiv:2404.10775 Table 1 |
| **CaPo** | ICLR 2025 (32引) | 去中心化元计划讨论 ⚠️无源码 | GPT-4 / GPT-4o-mini | TDW-MAT（w/o & w/ Oracle）& C-WAH；多轮讨论生成共享 Meta-Plan + 进度自适应重排 | TDW-MAT TR 约 73.3%–84.0%（较 CoELA +25% 效率增益，1000 步紧预算优势更明显）；C-WAH ~60.82 步（4o-mini） | arXiv:2411.04679 Table 1 |
| **CoTS** | CVPR 2025 (34引) | ⚠️ 高层 MCTS 仅 Alice 全局运行 | GPT-4 / GPT-4o-mini | TDW-MAT & C-WAH（协作蒙特卡洛树搜索 + 下游双机独立规划） | TDW-MAT TR 达 75.0%+（对比 CoELA 稳定提效）；C-WAH ~64.0 步（4o-mini） | CVPR 2025 Table 1 |
| **LIET (Learn as Individuals, Evolve as a Team)** | arXiv 2025 (9引) | 去中心化（关键帧广播 + 演化记忆） | GPT-4 / 开源 LLM | C-WAH（Vis. Obs. & Sym. Obs.）& TDW-MAT（仅在关键时间步广播通信） | C-WAH 视觉与符号感知下均刷新平均完成步数（↓），并在 TDW-MAT 保持高 TR | arXiv:2506.07232 Table 1–2 |
| **CoBel-World** | arXiv 2025 | 去中心化贝叶斯协作信念世界 | GPT-4o / Qwen3-32B | TDW-MAT & C-WAH（联合追踪物理环境与队友信念状态，零样本贝叶斯更新） | 相比 CoELA / CaPo：任务效率提升 +4% ~ +28%，同时通信 Token 开销暴降 22% ~ 79% | arXiv:2509.21981 Table 1–3 |
| **ELHPlan** | IROS 2026 (10引) | 去中心化长程高效规划 | GPT-4o / 开源 LLM | TDW-MAT & C-WAH（真值世界状态观测；指标 TR / Move Distance / Sim Steps / Token） | 在保持相当成功率/TR 下，仅消耗 SOTA 基线 30%–40% 的 Token 并显著减少冗余重叠路径 | arXiv:2509.24230 §IV Table 1–2 |
| **PCE** | ICLR 2026 (12引) | 真去中心化双脑（概率信念熵最小化） | 多 LLM 底座 | TDW-MAT & C-WAH（无内存作弊，以信念树与不确定性感知规划减少冗余通信） | 跨多款 LLM 底座在 TDW-MAT 与 C-WAH 的成功率与步数效率均稳定超越通信中心基线（Token 开销持平） | arXiv:2602.04326 Table 1–2 |
| **AgenticCache** | MLSys 2026 (9引) | 真去中心化双脑（语义动作缓存） | GPT-5 / 多模型 | TDW-MAT（面向 CoELA 构建逐机独立语义缓存 + 异步规划；源码仅发模板消息） | TDW-MAT (GPT-5)：端到端时延 41.34h → 22.27h（-46%），Token 5.8M → 4.1M，花费 $40.50 → $27.70；跨 4 基准均提 +22% SR / -65% 时延 | arXiv:2604.24039 Table 1–3 |
| **LLawCo** | ICML 2026 (4引) | 真去中心化双脑（协作法则微调） | 4 款开源/闭源 LLM | TDW-MAT & PARTNR-Dialog（从失败轨迹提炼 5 条结构化协作法则微调双脑） | 跨 4 款底座在 TDW-MAT 平均成功率 +6.8%（优于 SOTA 开源通信框架），显著降低冲突与废话 | arXiv:2606.28182 Table 1–2 |

#### B. 协议变体 / 扩展设定（单独列出，不与标准 2 机协议混比）

> 遵循仓库规范：以下 3 篇在任务人数（N≥3）、隐藏强协作约束（HiddenCoop）或多性格在线 RL 设定上改动了评测协议，故单独建表。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **Organized-LLM-Agents** | IEEE TCSS 2025 (140引) | 分层/多组织结构演化（N≥3） | GPT-4 / AutoGen | C-WAH 扩展至 N≥3 智能体 + 多种人类组织层级（树/链/平级）+ 自动批评演化 | 在 N≥3 多机家务场景显著降低总步数与领导者消息冗余，验证动态组织结构优于固定拓扑 | arXiv:2403.12482 Table 1–3 |
| **DPGP** | arXiv 2026 | 真去中心化交替领航联合 A* | LLM 0–4 发现先验 + 联合 A* | HiddenCoop 变体：C-WAH 100 题 & TDW-MAT 48 题（隐藏强双人协作搬运约束） | 强协作任务成功率：C-WAH 达 99.3%、TDW-MAT 达 58.3%，同时大幅压缩执行时间与 Token | arXiv:2610.26359 Table 1–2 |
| **CollabBench (GiGPO)** | ICML 2026 | 在线多脑 RL（策略 LLM + 30 性格队友 + 裁判） | Qwen RL 微调 (32路 Ray GiGPO) | C-WAH-MultiPlayer（引入 30 类大五人格独立 LLM 队友 + 情感/交互性裁判） | 通过 GiGPO 在线强化学习同时提升任务完成率与 5 分制 Helpfulness / Trustfulness / Empathy 得分 | ICML 2026 Table 1–2 |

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
| **Evaluation of Habitat Robotics using LLMs** | IEEE HPEC 2025 (2引) | LLM 规划评测与对比分析 | 多款商用/推理 LLM | Habitat / PARTNR 评测管线横评不同 LLM 推理耗时与完成率权衡 | 给出不同规模 LLM 在 Habitat 人机协作中的成功率—延迟帕累托曲线与失效分类 | arXiv:2507.06157 §IV |

### OmniDrones（118 引）· MQE（21 引）· HARL-A（4 引）物理集群基准刷榜状态（143 引）

3 个 NVIDIA Isaac 物理多机集群基准均以原生分布式 MARL 算法库提供标准排行榜，后续引用论文主要在真机迁移（Sim-to-Real）与异构策略优化方向展开评测。

#### 官方 MARL 排行榜与高引后续实证研究

> 均为非 LLM 的连续物理策略多脑（独立 actor_params 或按 agent_id 切分观测/动作）。

| 方法论文 | 年份/会议 | 多脑核验属性 | 底座模型 | 测试划分与输入条件 | 核心刷榜指标 | 出处 |
|---|---|---|---|---|---|---|
| **OmniDrones 官方基准套件 (HAPPO / MAPPO / QMIX / MATD3)** | IEEE RA-L 2024 (118引) | 去中心化独立策略参数（非 LLM） | TorchRL MLP/Attention/GRU | Formation (7机) / TransportHover (4机缆绳吊运) / PayloadTrack / Rearrange（含下洗气流） | 建立 10+ 无人机物理任务标准基线：HAPPO 在异构与强耦合吊运任务中稳定性优于共享权重 MAPPO | arXiv:2309.12825 Table II–IV |
| **What Matters in Zero-Shot Sim-to-Real RL for Quadrotor Control?** | IEEE RA-L 2025 (47引) | 基于 OmniDrones 物理引擎系统实证 | PPO / 域随机化 + 动作空间消融 | 基于 OmniDrones 仿真到真机零样本迁移系统消融（观测/动作空间/延迟/下洗动力学） | 量化对比 4 种动作空间（CTBR vs 电机推力）与域随机化因素对真机零样本追踪误差的决定性影响 | arXiv:2412.11764 Table I–III |
| **MQE 官方多四足套件 (DPPO / JRPO / MAT / PPO)** | IROS 2024 (21引) | 分层多四足 MARL（非 LLM） | OpenRL + 冻结 Go1 步态底盘 | 11 类 Go1 任务（赶羊 / 推箱 / 跷跷板 / 开门 / 足球 / 拔河 / 摔跤） | JRPO 与 MAT 在强耦合合作推箱与多狗赶羊中显著优于独立 PPO；目前 21 篇引用以相关工作提及为主，外部刷榜仍在早期 | arXiv:2403.16015 Table II |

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
| **MindForge** | NeurIPS 2025 (15引) | 双线程双世界模型 ToM（⚠️ 线程串扰 bug） | GPT-4o / DSPy | Minecraft (MineCollab / MineLand 协作建房与生存) | 通过对话实时维护自我/队友双世界模型显著提升协作完成率 | arXiv:2411.12977 Table 1 |
| **CoLMIN & LangCoop** | TMM 2026 / arXiv 2025 | CARLA 多车协商 / 异构双 VLM | GPT-4o-mini / Gemini / Qwen-VL | 基于 CoLMDriver-InterDrive 46 条高危交互路线闭环扩展评测（2–8 车） | CoLMIN 引入逐车 4 策略提案 + 反思器；LangCoop 验证跨模型异构双 VLM 协同驾驶（源码详查见各自独立页） | IEEE TMM 2026 / arXiv 2025 |

