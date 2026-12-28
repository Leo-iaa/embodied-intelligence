# 论文基本信息

- **英文标题：** *Beyond the Cartesian Illusion: Testing Two-Stage Multi-Modal Theory of Mind under Perceptual Bottlenecks*
- **核心框架与评测任务：** Observe-to-Believe Pipeline（基于现有 SAVVY 视听数据集重构的“感知瓶颈下二阶多模态空间心智理论”评测任务与无训练两阶段推理框架；论文未为该评测集另立独立缩写名称）
- **作者：** Yajing Zhou†、Xiangyu Kong†（通讯作者：`xykong@bistu.edu.cn`），北京信息科技大学计算机学院（College of Computer Science, Beijing Information Science and Technology University）
- **发表情况：** arXiv 预印本，[arXiv:2605.18194v1](https://arxiv.org/abs/2605.18194v1) `[cs.AI]`，2026 年 5 月 18 日（受 NSFC-62406034 资助）
- **一句话概括：** 论文揭示了多模态大模型在多智能体空间推理中普遍陷入的“笛卡尔幻觉”——错误假设双方共享全向对称的全局坐标系；为此，作者基于 SAVVY 室内双人视听数据集提出感知瓶颈下的二阶空间心智理论（2nd-Order ToM）评测任务，并设计无需训练的两阶段 Observe-to-Believe 流水线（Gemini-2.5-Pro 外化结构化观测 + DeepSeek-V4-Flash 依据视锥约束动态切换视觉/听觉-自运动通路），以预测“目标智能体 B 认为观察者 A 位于自己的哪个方位”。

# 任务场景

## 具体任务背景与“笛卡尔幻觉”

在真实物理环境的双人或人机交互中（例如走廊相向错身时的“hallway dance”，或客厅、厨房中的日常协作），两个具身智能体——**观察者 Agent A**（佩戴第一视角相机、空间音频麦克风与位姿/自运动传感器）和**目标对象 Agent B**（场景中的另一位参与者）——各自受限于有限的视野范围（Field of View, FoV）、遮挡以及感知退化，并不存在共享的“上帝视角”或精确 GPS 坐标。

传统具身问答（EQA，如 OpenEQA、SQA3D）和第一阶视听定位（如 SAVVY 原任务）只考察**一阶空间推理（First-Order）**：Agent A 利用自身第一视角观测流 $O_A = \{V_A, A_A, M_A\}$（视频帧、空间音频、自运动/IMU 位姿）估计物体或 B 相对于 A 的位置 $S_{A \to B}$（即回答“B 在我哪边？”）。本文将其推进到更具社会认知挑战性的**递归/二阶空间心智理论（Recursive / Second-Order Spatial Theory of Mind）**：Agent A **完全无法读取** Agent B 的传感器流 $O_B$，只能仅凭自己的残缺第一视角多模态观测 $O_A$，反向模拟 B 的感官局限，推断**“B 认为 A 位于 B 自身的哪个相对方位”**，即估计 B 的内部信念状态 $B_B(S_{B \to A})$：

$$B_B(S_{B \to A}) = \arg\max_{S} P\big(S \mid \pi_{A \to B}(O_A), \Phi_B\big)$$

其中 $\pi_{A \to B}$ 是从 A 到 B 的视角转换，$\Phi_B$ 代表 B 的物理感知约束（如视觉视锥角度与遮挡条件）。

作者指出，当现有端到端多模态大模型直接面对这一二阶任务时，往往会陷入**笛卡尔幻觉（Cartesian Illusion）**——隐式假设 A 与 B 共享同一个全向、对称、无遮挡的全局笛卡尔坐标系，由此触发两类灾难性错误：

1. **空间翻转诅咒（Spatial Flip Curse）：** 在从 A 切换到 B 的局部坐标系时忘记根据 B 的朝向做旋转，直接把 A 看到的左右位置照搬成 B 的视角，导致左右颠倒。
2. **全向视觉幻觉（Omnidirectional Hallucination）：** 即使 B 背对 A 或双方被墙体/家具完全遮挡，端到端模型依然假定 B 能够通过视觉精确定位 A，或者在画面里找不到 B 时彻底退化为盲目猜测。

## 真实样例完整走查

结合论文 Table 4 与附录 A.1 的真实室内测试样例，可以直观看到不同感知瓶颈下任务的具体形态：

- **样例一：非对称可见（`A Only Sees B`，Table 4 行 1）**  
  在真实客厅交互视频中，Agent A 的第一视角相机清晰拍到了前方的 Agent B，但 B 的朝向和站位构成视角翻转陷阱（A 落在 B 的视锥边缘或盲区）。端到端基线 Baseline 1（Ego）直接复制 A 看到的视觉方位，忘记根据 B 的朝向翻转左右，错答 `front-right`。而 Observe-to-Believe 先由 Stage I 从视频抽取出 B 相对于相机的朝向（`b_orientation_to_camera`）与可见性状态，再由 Stage II 以 B 的前向矢量建立局部坐标系并完成视角旋转，正确输出 `front-left`。
- **样例二：严重遮挡下的上下文纠错（`BOnlySeeA`，Appendix Case 3）**  
  在时间点 `0:06.666`，目标人物转身离开房间，随后在 `0:31.251` 走向厨房橱柜拿取杯子，在 A 的第一视角镜头中遭到严重遮挡，该片段的真实标注（Gold）为 `back-right`。由于画面遮挡严重，Stage I 的视觉模型误判 B 的朝向为 `front-right`，端到端 Baseline 1 也随之被误导输出 `front-right`。但 Stage II 并未盲从单帧错误，而是结合前序关键帧轨迹、时间上下文与环境地标逻辑识别出感知矛盾，覆盖了 Stage I 的视觉错误，最终输出正确的 `back-right`。
- **样例三：完全互不可见（`Mutually Invisible`，Table 4 行 2–4）**  
  A 与 B 处于客厅或厨房的不同隔断/背对区域，双方画面中均完全看不到对方（视觉信息彻底缺失，$M_v = 0$）。端到端 Baseline 1 失去视觉锚点后只能随机猜测（例如将真实答案 `front-left` 猜成 `back-right`，或将 `back-right` 猜成 `back-left`）。Observe-to-Believe 在 Stage I 确认目标不可见后，由 Stage II 显式关闭视觉先验，转而联合结构化空间音频线索（如说话声/脚步声的方向与能量变化）及 A 的自运动位姿轨迹推断 B 靠听觉形成的空间信念，成功输出正确方位。

## 基准到底测什么、不测什么

**核心评测维度（测什么）：**

1. **跨视角几何变换能力：** 能否从第一视角观测先建立目标智能体 B 的局部坐标系，再准确完成 $\pi_{A \to B}$ 视角转换，克服左右镜像混淆。
2. **认知感知瓶颈建模（Epistemic Sensory Bottleneck）：** 能否区分四种物理可见性条件——**双向可见（Mutually Visible / BothVisible）**、**仅 A 见 B（AOnlySeeB）**、**仅 B 见 A（BOnlySeeA）**、**互不可见（Mutually Invisible）**，并在 A 跌出 B 的视锥时从视觉主导推理平稳切换至空间音频与自运动推理。
3. **几何选项复杂度适应性：** 同时覆盖较简单的 3 选 1（Simple Task, 3-Way）与更困难的 4 选 1（Hard Task, 4-Way）方向推理配置。

**明确不在评测范围内（不测什么）：**

1. **不测连续度量级的运动控制与闭环执行：** 输出是离散的相对方向类别标签（Prompt 与案例中为 4 个象限 `front-left`、`front-right`、`back-left`、`back-right`；第 6 节局限性中亦指出离散空间表示不足以支撑连续控制），不涉及真实机器人的路径规划、底盘避障或机械臂操作。
2. **不测主动感知（Active Perception）：** 所有测试样本均为预先录制的离线视频片段，Agent A 不能在不确定时主动移动身体、转动相机或发声试探以获取新信息（作者将其列为未来工作）。
3. **不测更高阶（$N$-order）嵌套博弈：** 仅测二阶（“A 推断 B 认为 A 在哪”），不涉及三阶及以上的递归心智推理（如“A 认为 B 知道 A 正在躲藏”）或对抗欺骗。
4. **不测模型微调与表征训练：** 聚焦于免训练（training-free）的推理评测与框架验证，不训练新的视觉/音频骨干网络。

## 模型输入与输出规范

| 阶段 / 对象 | 看到的输入 | 需要输出的内容 |
| :--- | :--- | :--- |
| **原始评测样本** | SAVVY 真实室内第一视角视频片段（`ego_direction`，带时间窗 `start_time`–`end_time`）、自然语言问题 `QUESTION_TEXT`、方向候选项、对应空间音频特征及 A 的世界坐标/朝向轨迹（`a_world`、`a_orientation_deg`）；Baseline 2 另用外视角 `exo_direction` 数据。 | 目标时间片段内 B 对 A 位置的信念方向标签。 |
| **Stage I（Gemini-2.5-Pro）** | 原始第一视角视频（纯视频或带音轨视频）、问题文本、时间区间与候选方向上下文。 | 严格 JSON 格式的逐关键帧物理证据 `key_frames[TIMESTAMP]`：包含 `is_static`（布尔）、`distance`（米）、`direction`（相对 A 的带符号水平角度，右正）、`b_orientation_to_camera`（B 头部朝向相机的象限）、`b_orientation_confidence`（`0.0`–`1.0`）、`visibility_to_camera`（`visible`/`occluded`/`uncertain`）以及完整上下文下的 `description.event_summary`（周边地标与事件）。 |
| **Stage II（DeepSeek-V4-Flash）** | **不看原始视频像素。** 仅输入两部分结构化 JSON：① `[A sees B]`（片段起止时间、片段末 A 的世界坐标 `a_world_at_clip_end` 与朝向 `a_orientation_deg_at_clip_end`，以及叠加了每帧 `a_world`、`a_orientation_deg` 的 Stage I 视觉证据）；② `[Structured audio evidence]`（`audio_features`、`audio_summary`、`spatial_fps`）。 | 严格单键 JSON：`{"belief_direction": "<方位>"}`，取值为 `front-left`、`front-right`、`back-left` 或 `back-right` 之一。 |

## 数据构造、真值来源与正确性判定

- **数据与标注来源：** 论文并未从零采集新视频，而是全部复用 **SAVVY 数据集**（Chen et al., 2025，`arXiv:2506.05414`）的真实双人室内音视频数据、真值标注与评测基础。主实验采用第一视角子集 `ego_direction`，并利用第三视角子集 `exo_direction` 构造外视角基线（Baseline 2）。由于 SAVVY 原始采集了双人交互场景中各方的视角视频与空间标注，作者据此将样本按双方的可见关系划分为 `Mutually Visible`、`AOnlySeeB`、`BOnlySeeA`、`Mutually Invisible` 四类认知约束条件，并把原本一阶的方向问答任务重构为“仅给 A 的观测，预测 B 视角下 A 的方位”的二阶心智理论任务。
- **正确性判定与指标：** 每个测试片段在 `[start_time, end_time]` 区间内有唯一的离散方向真值标签（Gold label）。模型输出结构化 JSON 字段 `belief_direction` 后，与真值做**精确匹配（Exact Match）**计算**总体分类准确率（Overall Accuracy）**（将 3-Way Simple 与 4-Way Hard 题型合并报告总体得分，同时在六维雷达图中按 4 类可见性子集和 2 类难度分别汇报准确率）。此外，实验还单独评测了 Stage I 抽取 `b_orientation_to_camera` 的准确率以及各阶段单样本平均推理时间（秒）。

# 流程与架构

## 图 1：笛卡尔幻觉困境 vs. 感知瓶颈下的二阶空间心智理论

![笛卡尔幻觉困境与多模态二阶心智理论任务对比](./assets/BeyondCartesianIllusion/fig1_cartesian_illusion_vs_tom.png)

图 1 通过对比左右两大板块，直观解释了传统一阶思维为何在多智能体场景中失效，以及引入感知瓶颈后的二阶推理如何运作：

- **左图（A）1st order approach for 2nd order egocentric spatial reasoning（笛卡尔幻觉困境）：**  
  走廊里 A 在后、B 在前且背朝 A 向前走。左上方蓝色思考气泡展示的是 A 的自我中心坐标系——A 能看见 B，于是陷入笛卡尔幻觉，直接推论“既然我能看见 B，那 B 也应该能看见我（*B should see me, since I can see him*）”。而右侧橙色思考气泡展示了 B 真实的认知状态：由于背对 A，B 周围布满问号（*Where is A?*），根本无法用视觉定位 A。因为 A 把 B 当作静态一阶物体而非有视野局限的认知主体，双方缺乏对彼此信念的建模，最终引发**碰撞与死锁（Collision & Deadlock）**。
- **右图（B）Multi-modal 2nd ToM based spatial reasoning scenario（按感知瓶颈拆分的双模态二阶推理）：**  
  - **中间子图（视线外 / 声学瓶颈通路）：** B 背对 A 行走，A 的说话声或脚步声以蓝色声波（`Audio Cues (Voice/Footsteps)`）向 B 传播。步骤 1：A 明确意识到“B 看不见我，但能通过背后的声音追踪我”；上方嵌套气泡（蓝圈包橙圈）刻画了递归信念——A 在心中模拟出“B 靠声音只大概知道 A 在左后方附近”。步骤 2：A 预测 B 的信念状态为 `[BackLeft] [High Uncertainty]`（注：图中符号印刷为 $B_B(S_{A\to A})$，正文公式记为 $B_B(S_{B\to A})$），据此主动调整自身轨迹，实现**成功导航与协作（Successful Navigation & Collaboration）**。
  - **最右子图（双向可见 / 视觉主导通路）：** A 与 B 面对面/侧前方互见，橙色虚线箭头代表 B 投向 A 的视觉视线（`Visual Cues`）。步骤 1：B 直接在自己前左视野看见 A（*A is at my front-left*）；步骤 2：A 准确完成视角转换，推断出“B 知道我在他的左侧（*B knows I am on his left*）”，达成**双向可见下的顺畅协调（Mutual Visibility & Coordination）**。

## 图 2：Observe-to-Believe 两阶段推理流水线

![Observe-to-Believe两阶段多模态心智理论推理流程](./assets/BeyondCartesianIllusion/fig2_observe_to_believe_pipeline.png)

首先需明确**离线预处理与在线推理的边界**：第一视角视频、问题、候选项、A 的世界坐标/朝向轨迹以及结构化音频特征均来自 SAVVY 数据集的**离线数据准备**；图 2 描绘的是单条测试样本的**在线零样本两阶段推理流**，全程免训练，也不包含在线环境交互反馈或参数更新。

### 顶栏四步逻辑总览

沿着顶栏从左向右的箭头，整个框架把原本耦合在一起的“看图 + 换视角 + 判遮挡”解耦为清晰四步：`1 A observes B`（A 单向观测 B）$\to$ `2 Gemini externalizes observation`（视觉大模型将原始视频外化为结构化观测）$\to$ `3 DeepSeek reasons from B's perspective`（文本推理模型站到 B 的视角进行链式推理）$\to$ `4 Infer B's belief about A`（得出 B 对 A 位置的信念）。

### 下栏五大模块、箭头与数据流详解

1. **模块 1：Input（输入层）**  
   输入包含三项：真实场景的**第一视角视频（Egocentric video）**、**问题（Question）**以及**候选方位选项（Candidate options）**。箭头将原始视频与问题文本送入模块 2。
2. **模块 2：Stage 1: Gemini — Observation Externalization（一阶 ToM 证据构造器）**  
   由 **Gemini-2.5-Pro** 执行“面向心智理论的观测建模（ToM-Oriented Observation Modeling）”，不直接回答二阶问题，而是沿四个子维度抽取 B 随时间呈现在 A 眼中的物理事实：
   - **Relative position of B：** B 相对 A 的估计距离（`distance`）与水平方位角（`direction`）；
   - **B orientation / visibility：** B 头部正对相机的象限（`b_orientation_to_camera`）、置信度（`b_orientation_confidence`）与可见状态（`visibility_to_camera`）；
   - **Key moments & scene cues：** 关键帧时间戳、事件及周围地标物体方位（`description.event_summary`）；
   - **A self-motion + audio cues：** 与片段对齐的 A 自运动和听觉线索。  
   在正文形式化表述中，Stage I 产出结构化视觉证据元组 $E_{\text{vis}} = \langle I_{B,\text{vis}}, \theta_{B \to A}, \Delta\text{pos} \rangle$（其中 $I_{B,\text{vis}}$ 标示 A 看到的是 B 的正面/侧面还是背面，$\theta_{B \to A}$ 表征 B 相对 A 的几何朝向并用于估计相对观察角 $\alpha_{A|B}$，$\Delta\text{pos}$ 记录源自 A 自运动的上下文稳定性标记），并辅以空间音频线索 $A_A$（如脚步声、语音的双耳时间差/声级差 ITD/ILD 线索）。
3. **模块 3：Structured Evidence（外化多模态证据中间层）**  
   从模块 2 指向模块 3 的箭头标志着**最关键的模态解耦边界**：所有高维像素和连续波形在此转化为纯文本 JSON 结构化证据，包含四个组件：
   - **Clip-local visual evidence：** 目标时间窗内的局部关键帧视觉状态；
   - **Video-context visual evidence：** 跨时间上下文的视觉状态与稳定性标记（`is_static`、地标描述）；
   - **A pose / motion state：** A 的世界坐标 `a_world` 与朝向 `a_orientation_deg`（含片段末状态）；
   - **Structured audio evidence：** 结构化音频特征（`audio_features`、`audio_summary`、`spatial_fps`）。  
   图中明确提示：*DeepSeek consumes structured evidence, not raw video.*（DeepSeek 只消费结构化证据，完全不接触原始视频帧）。
4. **模块 4：Stage 2: DeepSeek — CoT + ToM Reasoning（二阶 ToM 推理器）**  
   由 **DeepSeek-V4-Flash** 执行“面向信念的心智理论推理（Belief-Oriented ToM Inference）”。其内部 `Reasoning core` 遵循三步链式思考箭头：`Step 1: Read structured evidence` $\to$ `Step 2: Perspective transformation` $\to$ `Step 3: Belief inference`。  
   核心机制是**显式空间视界转换（Spatial Horizon Conversion）**：方法论以 B 的视觉视锥角 $\Phi$（例如 $120^\circ$）构造二值视觉掩码：
   $$M_v = \mathbb{I}\left(|\alpha_{A|B}| \le \frac{\Phi}{2}\right)$$
   并据此将二阶信念推理写成显式条件门控方程：
   $$B_B = M_v \cdot F_{\text{visual\_dominant}}(E_{\text{vis}}) + (1 - M_v) \cdot F_{\text{audio\_dominant}}(A_A, \Delta\text{pos})$$
   - **通路 1（视锥内 / 视觉主导，$M_v = 1$）：** 当 A 落在 B 的视野内且 B 清晰可见时，触发 Prompt 中的 **Direct Orientation Rule**，依据结构化朝向执行显式二维旋转变换 $\hat{S}_{B \to A} \approx R(-\hat{\theta}_B)\cdot(-p_{B|A})$，直接由 A 所见 B 的头部朝向象限确定 A 相对 B 的高置信度方位。
   - **通路 2（视锥外 / 感知瓶颈，$M_v = 0$）：** 当 B 不可见、背对或被遮挡时，触发 Prompt 中的 **Joint Recovery Rule**、**Self-Motion Compensation** 与 **Audio-Motion Coupling**——强制抛弃 B 的视觉先验，联合邻近关键帧的 `is_static` 状态与历史朝向、A 的自运动位姿补偿（防止把 A 自己转头误判成 B 在移动）以及音频方位/能量随 A 运动的变化一致性，模拟 B 仅靠空间听觉与运动记忆形成的信念估计。
5. **模块 5：Output（输出层）**  
   模块 4 经由最右侧箭头输出最终结果：图中以 N/E/S/W 方向罗盘示意，系统返回严格单键 JSON 字段 `belief_direction`（`front-left`、`front-right`、`back-left` 或 `back-right`），即 B 认为 A 所在的方位。

# 大模型相关

整套 Observe-to-Believe 框架完全**免训练（training-free）**，核心思路是用**异构双大模型分工**替代单模型端到端黑盒推理，并且不引入传统机器人运动规划器或底层控制器。各组件具体职责如下：

| 组件 / 模型 | 类型 | 在系统中的角色与具体职责 | 是否参与训练/微调 |
| :--- | :--- | :--- | :--- |
| **Gemini-2.5-Pro** | 多模态大模型（VLM） | **Stage I 感官皮层（Observation Externalization）：** 读取原始第一视角视频、问题与时间窗，结合 Prompt 注入的人体生理常识先验（如头部自然转动通常在 $\pm 30^\circ$ 内、手臂通常位于躯干前方或两侧），输出关键帧级别的结构化 JSON 几何与可见性证据。 | 否（零样本推理） |
| **DeepSeek-V4-Flash** | 纯文本推理大模型（LLM） | **Stage II 认知推理引擎（CoT + ToM Reasoning）：** 不接触原始图像/视频，仅读取 Stage I 产出的结构化 JSON、A 的位姿轨迹与结构化音频摘要，按 5 条显式规则（二阶逻辑、直接朝向、联合恢复、自运动补偿、音-动耦合）完成空间视界切换与视角变换，输出 `belief_direction`。 | 否（零样本推理） |
| **Gemini（端到端基线）** | 多模态大模型（VLM） | **Baseline 1 (Ego) / Baseline 2 (Exo) 被测对照模型：** 直接接收 `ego_direction` 或 `exo_direction` 原始多模态输入并一步输出最终二阶方向预测，用于衡量缺乏显式解耦与视界门控时的性能下界。 | 否（零样本推理） |
| **SAVVY 数据与传感预处理层** | 数据集/非大模型组件 | 提供真实双人第一视角/外视角视频、Agent A 的世界坐标与朝向轨迹（`a_world`、`a_orientation_deg`）以及预处理好的结构化空间音频特征（`audio_features`、`audio_summary`、`spatial_fps`）。 | 不适用 |
| **传统规划器与底层控制器** | 机器人控制模块 | **本论文未涉及。** 尽管图 1 以走廊避障和人机协作为应用动机，但系统属于离线多模态问答与信念推理框架，没有接入路径规划器、SLAM 建图模块或机器人底层运动控制回路。 | 不涉及 |

## 关于大模型多模态协同的两项关键机制发现

1. **原始视频直接拼接音频会伤害 VLM 感知精度：** 在单独评估 Stage I 抽取 `b_orientation_to_camera` 的准确率时，Gemini-2.5-Pro 仅输入纯视频时达到 **0.5966**，而直接输入视频 + 原始音频后反而降至 **0.5088**（下降 8.78 个百分点）。这说明现成 VLM 在底层端到端处理原始视听混合流时存在明显的模态对齐噪声，从实验上佐证了“先在 Stage I 专注做干净的视觉几何外化，再在 Stage II 结合结构化音频按需路由”的架构合理性。
2. **上下文几何锚点显著放大纯文本 LLM 的空间推理能力：** Stage II 对比了两种结构化上下文粒度——**Partial Context** 仅提供 `is_static`、`visibility_to_camera`、`b_orientation` 和 A 的位姿；**Full Context** 进一步补全了 `distance`、`direction` 及环境地标描述（`description.event_summary`）。结果表明 Full Context 稳定优于 Partial Context，说明纯文本 LLM 虽然看不到像素，但只要获得足够的几何锚点与地标参照，就能以极低耗时（仅 **0.92 秒/样本**）完成高质量的跨视角变换。

# benchmark与baseline

## 评测基准与实验环境

- **数据集划分：** 评测完全基于 **SAVVY**（Chen et al., 2025）数据集，主评测集为第一视角 `ego_direction` 子集，跨视角对比采用第三视角 `exo_direction` 子集；样本同时涵盖 **Simple (3-Way)** 与 **Hard (4-Way)** 两种选项复杂度，以及 **Mutually Visible (BothVisible)**、**AOnlySeeB**、**BOnlySeeA**、**Mutually Invisible** 四种认知可见性条件。
- **运行环境：** 实验在配备 16GB 显存 RTX-4090 的笔记本设备上完成流水线调度与评测。

## 主实验与 Baseline 对比（Table 1 & Figure 3）

| 方法 | Stage II 上下文粒度 | 是否使用音频 | 总体准确率 (Acc.) | 核心定位与表现特征 |
| :--- | :--- | :---: | :---: | :--- |
| **Baseline 2 (SAVVY Allocentric / Exo)** | None（端到端） | ✓ | **0.2442** | 使用 `exo_direction` 全局外视角；暴露严重“视角采择缺陷”，`AOnlySeeB` 仅 **10.2%**，`BOnlySeeA` 仅 **22.4%**。 |
| **Baseline 1 (SAVVY Egocentric / Ego)** | None（端到端） | ✓ | **0.3436** | 使用 `ego_direction` 第一视角；暴露“视线依赖”，`Mutually Visible` 可达 **55.7%**，但 `Mutually Invisible` 崩塌至 **21.2%**。 |
| **Ours (Exp 3)** | Partial | ✗ | **0.4978** | 仅靠核心状态解耦即大幅超越端到端基线（+15.42 个百分点）。 |
| **Ours (Exp 2)** | Partial | ✓ | **0.4846** | Partial Context 下全局融合音频带来轻微干扰。 |
| **Ours (Exp 5)** | Full | ✓ | **0.5000** | Full Context + 音频；在视觉失效子集上表现强劲。 |
| **Ours (Exp 4)** | **Full** | **✗** | **0.5066** | **全局峰值准确率**，较 Baseline 1 绝对提升 **+16.3%**（+16.30 个百分点）。 |

在论文图 3 的六维雷达细分评测中，Observe-to-Believe 全面包络两条端到端基线，尤其在困难与感知受限条件下优势显著：
- **Mutually Invisible（极端遮挡）：** 达到 **47.7%**，较 Baseline 1（21.2%）翻倍以上；
- **BOnlySeeA（非对称可见）：** 达到 **49.1%**，较 Baseline 2（22.4%）翻倍以上；
- **Hard Task (4-Way)：** 峰值达到 **53.2%**。

> **原文细节严谨注记：** 论文摘要中曾提及一句“establishing a rigorous zero-shot baseline of 42% accuracy”，而第 4 节实验表 1 实际报告的两条端到端零样本基线准确率为 `0.3436`（Baseline 1, Ego）和 `0.2442`（Baseline 2, Exo）；此外，第 6 节局限性中称当前实现基于离散化 8 方向空间模型，而附录 Prompt（Figure 4、5）、Table 4 案例与 Figure 3 实际展示的为 4 象限标签（`front-left` / `front-right` / `back-left` / `back-right`）及 3-Way/4-Way 选项配置。另外，原文未给出评测子集的精确样本条数，也未报告人类受试者准确率上限。阅读与引用数据时应以第 4 节正文和表格中的实测数值为准。

## 消融实验与推理时延分析

### 1. 细粒度音频模态消融（Table 2：Exp 5 有音频 vs. Exp 4 无音频）

虽然全局准确率上加入音频使 Full Context 从 `0.5066` 微降至 `0.5000`，但按可见性条件拆解后呈现出鲜明的结构性分化：

| 可见性条件 | 音频净收益（$\Delta$ Audio Impact） | 机制解释 |
| :--- | :---: | :--- |
| **Mutually Visible** | **-0.0073** | 双方互见时视觉已提供高分辨率几何信息，强行引入冗余音频反而制造跨模态对齐噪声。 |
| **AOnlySeeB** | **+0.0138** | 视觉存在单向认知瓶颈，空间音频有效补充方位锚点，带来最明显收益。 |
| **Mutually Invisible** | **+0.0076** | 视觉流完全失效，音频成为恢复相对空间关系的“救生索”。 |

这一消融结果同时揭示了当前 LLM 的一项能力边界：即便给了结构化输入，LLM 仍难以在视觉充足时完全屏蔽冗余音频的微弱干扰，因此显式的空间视界门控路由依然不可或缺。

### 2. 推理时延拆解（Table 3）

| 方法 / 阶段 | 平均单样本耗时（秒） | 开销归因 |
| :--- | :---: | :--- |
| Baseline 1 (Ego) | **38.51 s** | 端到端 VLM 直接处理视频并回答 |
| Baseline 2 (Exo) | **35.97 s** | 端到端 VLM 直接处理外视角视频并回答 |
| **Ours (Stage I)** | **59.49 s** | Gemini-2.5-Pro 精细抽取多帧结构化 JSON 证据（主要耗时来源） |
| **Ours (Stage II)** | **0.92 s** | DeepSeek-V4-Flash 执行显式 CoT + ToM 视角变换（几乎零额外开销） |
| **Ours (Total)** | **60.41 s** | 较 Baseline 1 增加 21.90 s，换取 +16.3% 绝对准确率与遮挡鲁棒性 |

## 误差边界与下游任务的区别

附录 A.1.2–A.1.5 把 Stage I（S1）、Stage II（S2）与 Baseline 1（B1）的表现总结为四类典型案例，清晰划定了两阶段解耦的收益区与失效边界：
- **Case 1（S1 ✓, S2 ✓, B1 ✓，Mutually Visible）：** 双向清晰可见，基线与本文方法均正确输出 `front-left`。
- **Case 2（S1 ✓, S2 ✓, B1 ✗，BOnlySeeA）：** S1 感知正确，但 B1 发生左右翻转映射偏差（错答 `front-right`），S2 成功纠正输出 `front-left`。
- **Case 3（S1 ✗, S2 ✓, B1 ✗，BOnlySeeA）：** 严重遮挡致 S1 与 B1 均错判 `front-right`，S2 借助前序空间上下文与环境逻辑覆盖感知错误，正确输出 `back-right`。
- **Case 4（S1 ✗, S2 ✗, B1 ✗，AOnlySeeB）：** **系统性误差传播边界**——在 `0:39.975–1:14.359` 连续关键帧中，S1 持续把目标朝向从真实 `back-left` 误判为 `back-right`，导致 S2 被持续一致的错误视觉证据锚定，无法打破误差链，最终同样错答 `back-right`。

**与下游具身任务的本质区别：** 本研究证明了在离线多模态问答中“解耦观测外化 + 显式感知瓶颈门控”能够有效打破笛卡尔幻觉并提升二阶空间信念估计精度，但**并不等同于验证了真实机器人在线协作能力**。正如作者在第 6 节所言，高达 60.41 秒的推理延迟、离散化方向标签以及缺乏“Stage II 在高不确定性时反向触发 Stage I 重扫描”的主动感知闭环，使其距离实时导航、辅助机器人交互或搜救部署仍有显著工程与算法鸿沟。

# 开源情况

- **论文预印本：** [arXiv:2605.18194v1](https://arxiv.org/abs/2605.18194v1)
- **代码仓库与数据集发布状态：** 经核查当前预印本全文及 PDF 链接，**作者尚未公布 GitHub 代码仓库、项目主页、评测脚本或开源协议（License）**。
- **当前已公开的可复现要素：**
  - 论文附录 A（第 14–15 页，Figure 4 与 Figure 5）完整给出了 Stage I（Gemini-2.5-Pro）与 Stage II（DeepSeek-V4-Flash）的系统 Prompt 模板、推理规则以及严格 JSON 输入/输出 Schema；
  - 底层音视频数据与标注依托已公开研究 **SAVVY**（Chen et al., 2025，[arXiv:2506.05414](https://arxiv.org/abs/2506.05414)）的 `ego_direction` 与 `exo_direction` 子集。
