# 论文基本信息

- **标题**：MA-EgoQA: Question Answering over Egocentric Videos from Multiple Embodied Agents
- **作者**：Kangsan Kim（KAIST）、Yanlai Yang（New York University）、Suji Kim（KAIST, Samsung Electronics）、Woongyeong Yeo（KAIST）、Youngwan Lee（KAIST, ETRI）、Mengye Ren（New York University，共同指导）、Sung Ju Hwang（KAIST, DeepAuto.ai，共同指导）
- **发表情况**：arXiv:2603.09827v2（2026 年 3 月 11 日预印本，分类 `cs.CV`，当前 PDF 未标注正式录用会议）
- **一句话概括**：首次形式化定义面向多具身智能体超长同步第一视角视频流的系统级问答任务，提出涵盖五大协作与认知维度的 1,741 题基准 MA-EgoQA，并设计免训练的 4W1H 共享记忆与智能体级动态检索基线框架 EgoMAS。

# 任务场景

## 一、从单主体视角到多主体连续运行的范式跃迁

在未来的家庭、工厂、商超或公共安全场景中，人类管理者不再只与单个机器人交互，而是需要同时监管和指挥部署在同一共享物理空间内的多个具身智能体（例如多台家用服务机器人、多组协作巡检机器人，或佩戴随身执法记录仪的多名警员）。这些智能体在数天乃至更长时间内连续运行，各自持续录制第一视角（egocentric）视频流。

现有绝大多数第一视角视频理解与具身问答研究停留在**单智能体**假设下：即便如 EgoLifeQA 将视频长度推进到天级（平均 44 小时），其问题仍默认只需回看某一个人的记忆即可作答。然而，当人类管理者向整个多智能体系统发问——例如“客厅的桌子一共清理过几次”“哪位成员最后用了厨房纸巾”“两次围绕咖啡的讨论分别发生了什么”“在 A 和 B 各自忙于不同事务时，C 正在做什么”——证据天然分散在多个智能体的不同第一视角流与不同时间片段之中。没有任何单个智能体拥有全局上帝视角，系统必须具备**系统级记忆构建（system-level memory）**与**跨主体、跨时间精准检索整合**的能力。

论文将这一新任务正式命名为**多智能体第一视角视频问答（Multi-Agent Egocentric Video Question Answering）**，并给出严格的形式化定义：

- 设环境中有 $N$ 个具身智能体，每个智能体 $A_i$ 持续录制时长为 $T$ 小时的第一视角视频流 $V_i$；
- 整个多智能体视频集合记为 $V = \{V_1, V_2, \dots, V_N\}$，对应总时长 $N \times T$ 小时的并行时间对齐视频流；
- 给定一条用户查询 $q$，系统需要基于整个集合 $V$ 生成准确回答，且每道查询在设计上都要求整合**多于两个（或至少多个）智能体**的观测信息（论文正文表述为 "requires information from more than two agents"，在系统提示词中具体采样 2 至 5 位参与者并通过单主体过滤机制确保单人视角无法求解）。

在 MA-EgoQA 中，底层多主体视频依托公开的 **EgoLife** 数据集构建：6 位真实参与者（**Jake、Alice、Tasha、Lucia、Katrina、Shure**）在同一栋共享住宅内共同生活连续 7 天（DAY1 至 DAY7），全天候佩戴搭载相机的智能眼镜录制日常生活。由此构成每道查询均需面对的完整上下文池——**6 条时间同步的 7 天第一视角长视频流，总时长高达 266 小时**。该设定直接引出两大核心技术难题：

1. **跨主体全局一致性表征**：如何压缩海量的个体视听传感输入，并在时间轴与语义上下文两个维度上将碎片化、局部可观测的个体经历对齐为统一的系统记忆；
2. **多流长程联合检索**：目标证据可能同时跨越多个主体（2–6 人）与多个非连续时间窗（跨越数小时甚至数天），远超传统单视频检索与当前主流长上下文视频大模型的有效推理边界。

## 二、多主体完整案例走查

为直观呈现 MA-EgoQA 相比单视角视频问答的本质差异，下面结合论文正文 Fig. 2、Fig. 9 以及附录 Suppl. D/H 中的真实基准样本，对四类典型跨主体推理路径进行逐帧、逐流拆解。

### 案例 1：跨主体极值与时间收口（Environmental Interaction）

- **问题**：*"Who was the last person to use paper towel on Day 5?"*（第 5 天最后一个使用纸巾的人是谁？）
- **正确答案**：`(A) Katrina`
- **多流证据分布**：证据分散在 Day 5 的多个时间点与多位主体视角下——包括 `Day5 6PM`、`Day5 7PM` 与 `Day5 10PM` 等不同成员各自使用纸巾的片段。
- **推理链与失败剖析**：模型不能在任意一位智能体的视频中找到“使用纸巾”就提前终止，而必须先在全天 6 条视频流中穷举所有与 `paper towel` 发生**直接物理交互**的事件，将它们投射到统一全局时钟上排序，比较不同智能体的最晚触发时刻，最终锁定 `Day5 10PM` 对应的 Katrina。如果采用“各自独立摘要再拼接”的朴素策略，局部摘要极易丢弃精确时间戳或将“拿取纸巾”这类琐碎物体交互压缩省略，从而在“最后一次”这一全局极值条件上彻底失守。

### 案例 2：跨天、跨非连续时间窗与四主体的社交线索缝合（Social Interaction - Multi-Span）

- **问题**：*"What coffee discussions happened in both situations?"*（两次情境下分别发生了怎样的咖啡讨论？）
- **五选一干扰设计（据 Table S2）**：
  - (A) Jake proposed restocking coffee beans and equipment and later Lucia offered packing help after Lucia mentioned coffee.
  - **(B) Shure proposed restocking coffee beans and equipment, and later Alice offered packing help after Katrina mentioned coffee.**（注：论文 Fig. 2 示意图因重新排布选项顺序标为 `(C)`，Table S2 完整选项表中标为 `(B)`，答案内容完全一致）
  - (C) Jake proposed restocking coffee beans and equipment, and later Lucia offered packing help after Lucia mentioned coffee.
  - (D) Jake proposed restocking coffee beans and equipment, and later Alice offered packing help after Katrina mentioned coffee.
  - (E) Shure proposed restocking coffee beans and equipment, and later Lucia offered packing help after Lucia mentioned coffee.
- **多流证据分布**：`Jake (Day1 1PM)`、`Shure (Day1 1PM)`、`Alice (Day7 6PM)`、`Katrina (Day7 6PM)`（注：Fig. 2 配图下方时间戳示意为 Day1 1PM 与 Day2 9PM，Table S2 标注的跨天证据跨度从第 1 天延展至第 7 天）。
- **推理链与失败剖析**：这道题体现了 MA-EgoQA 最具挑战性的 **Multi-Span** 设计。系统不仅要跨过数天间隔把两个围绕“coffee”的主题讨论分别检索出来，还必须精确区分四个角色的贡献：第一次情境是 Shure（而非 Jake）提议补充咖啡豆和器材；第二次情境是 Katrina 提及咖啡后由 Alice（而非 Lucia）主动提供打包协助。观察四个错误选项可见，所有干扰项均在相同句式结构下精准替换人名组合，模型只要漏检任意一段或混淆两位发言者，就会直接落入陷阱。

### 案例 3：视角隔离下的心理状态推断与视觉细节接地（Theory of Mind）

- **问题 A（Fig. 2）**：*"During the backyard dance-video session, why did Lucia think Jake's video didn't have people in it when they were filming?"*（在后院拍摄舞蹈视频期间，为什么 Lucia 在拍摄时认为 Jake 的视频里没有人？）
  - **正确答案**：`(C) She thought it was filmed during a time when nobody was present.`
  - **多流证据**：`Day6 7PM` 同一时间窗内多达 5 条并行视角片段。解答需要对比 Jake 实际拍摄画面、在场人员动线以及 Lucia 自身第一视角的有限可观测范围，才能推断出 Lucia 产生了“该片段是在现场无人时段拍的”这一错误信念（false belief）。
- **问题 B（Table S5 & Table S12，视觉刚需样本）**：*"Why didn't Katrina know where to put the big kitchen tools?"*（为什么 Katrina 不知道把大件厨房工具放到哪里？）
  - **正确答案**：`(C) Shure had placed things randomly, making it hard to locate spaces.`（干扰项包括 Tasha 占用抽屉、Katrina 此前未参与打扫、收纳布局变更、Alice 重整厨房）。
  - **视觉必要性**：证据来源指向 `Katrina (Day4 11AM)` 与此前 Shure 在厨房的操作状态。附录 Suppl. H 指出，诸如“Shure 随意乱放物品”“Tasha 从桌上抓起纸巾”“Alice 换用更细的画笔化眼妆”“Katrina 当时在楼上另一间房因而没注意到眼镜充电故障”等事实，**无法仅从语音转录（transcripts）中获得**，必须依托第一视角视觉帧才能准确接地。

### 案例 4：跨主体事件先后排序与多模型对比解剖（Temporal Reasoning - Comparison，对应 Fig. 9）

- **问题**：*"Which of the following happened first?"*（以下哪件事最早发生？）
  - A) Jake and Tasha decide to buy drinks at the store
  - B) Alice chats about Singapore's heat while waiting for the bus
  - **C) Tasha discusses dessert ingredients and schedule with Katrina**（论文 Fig. 9 题干加粗项，对应检索出的 `DAY4 17:10 - 17:20` 甜点准备事件；注：原图右下角 EgoMAS 绿勾旁的字母误印为 `(D)`，结合题干加粗与检索文本其语义对应项应为 `C`）
  - D) Katrina plans an Earth Day gathering and tries pressed flowers
  - E) Lucia discusses choosing and drawing dog designs
- **四类方法对比剖析**：
  1. **全字幕拼接（Gemini-2.5-Flash）**：把 6 人 7 天全部字幕顺次塞入 1M 上下文，被海量跨天噪声淹没，无法准确比对五个选项的时间戳，错选 `(D)`；
  2. **全视频帧拼接（VideoChat-Flash）**：把 266 小时视频均匀下采样为 10k 帧直接输入，既丢失对话内容又极度稀疏，同样错选 `(D)`；
  3. **单主体记忆迭代检索（WorldMM-8B）**：由于未构建跨主体共享记忆，只能在单个智能体的情景记忆中反复迭代检索（如 Step 1 查 Jake Day5-3PM、Step 2 查 Jake Day5-4PM、Step 3 查 Katrina Day7-1PM），始终缺乏全局统筹视角，最终错选 `(B)`；
  4. **EgoMAS**：先从事件级 4W1H 共享记忆中命中 `DAY4 17:10 - 17:20` 的烘焙与甜点计划事件，再由规划器拆解出针对不同智能体的定向子查询——`(Jake, discuss dessert ingredients and schedule)`、`(Alice, wait for the bus)`、`(Tasha, decide to buy drinks at the store)` 等，逐一核实五个事件的发生时间后完成全局比较。

### 案例 5：跨天多场协作分工追踪与并发三视角对齐（TC Multi-Span & TR Concurrency）

为补齐五大类别的完整图景，再看附录 Table S4 与 Table S7 中的两组高区分度样本：

- **TC Multi-Span（多场任务的角色演变，Table S4）**：*"In the flower tasks, what roles did participants take in different events?"*（在花卉相关任务中，参与者在不同场次分别承担了什么角色？）
  - **正确答案**：`(C) Jake observed and asked clarifying questions, later asked about flower types, while Shure handled hands-on trimming and shaping.`
  - **跨天证据来源**：`Jake (Day1 11AM)`、`Jake (Day2 4PM)`、`Shure (Day4 4PM)`，时间跨度覆盖第 1、2、4 天共三段非连续事件。
  - **对抗式干扰设计**：其余四个错误选项仅在“前期观察者（Jake vs. Alice）”“中期提问内容（flower types vs. arranged bouquets）”以及“实操修剪者（Shure vs. Katrina）”三个槽位上做组合排列。模型必须在长达一周的视频流中同时找全三场花卉活动并把每人职责精准归位，只要漏掉 Day 4 Shure 修剪花枝的那一段，就极易误选将实操者替换为 Katrina 的选项 `(E)`。
- **TR Concurrency（同一时刻三视角同步对齐，Table S7）**：*"When Katrina was fertilizing the flowers, and Alice was checking the dilution and water amounts, what was Jake doing?"*（当 Katrina 在给花施肥、Alice 在核对稀释比例与水量时，Jake 正在做什么？）
  - **正确答案**：`(D) Wiping down plates and the table with new wet wipes while tidying.`
  - **同步证据来源**：`Jake (Day1 7PM)`、`Alice (Day1 7PM)`、`Katrina (Day1 7PM)`。这类题目要求系统先从 Katrina 与 Alice 两条流的交集确定精确锚点时间 `Day1 7PM`，再横向切入第三位智能体 Jake 在同一时刻的第一视角画面，确认其并未参与配液（干扰项 A）或上楼充电（干扰项 B），而是在擦拭盘子和餐桌。这正是单主体时间线检索无法自然处理的横向跨流时钟对齐能力。

## 三、五大问题类别精确规模、分布与评测边界

MA-EgoQA 共包含 **1,741 道**高质量五选一多选题，围绕多智能体协作与系统记忆的五大核心维度设计。下表汇总了全部五大类及细分子类的精确样本量、占比、核心评测能力与典型提问范式（数据严格依据论文 Sec. 3.2、Sec. 3.3 与 Fig. 3）：

| 一级类别 | 英文全称 | 细分子类与精确题量 | 类别总题量 | 占总题量比例 | 核心考察能力 | 典型问句示例（来自原文） |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **TC** | Task Coordination（任务协作） | Single-span: `379`<br>Multi-span: `105` | **484** | **27.80%** | 目标驱动下的角色分配、职责划分、步骤衔接与协作决策，及跨多场任务的职责演变 | *In the musical setup, who handled documentation responsibilities in different events?* |
| **SI** | Social Interaction（社会互动） | Single-span: `324`<br>Multi-span: `52` | **376** | **21.60%** | 无明确任务目标的日常闲聊、幽默互动、群体反应与跨多场对话的关键信息整合 | *What coffee discussions happened in both situations?* |
| **EI** | Environmental Interaction（环境交互） | 无子类（覆盖 4 类结构化物体交互模板） | **359** | **20.62%** | 跨多智能体聚合共享物理环境中的直接物体操作：使用频次、首次使用时间、使用最多者与最后使用者 | *Who was the last person to use paper towel on Day 5?* |
| **TR** | Temporal Reasoning（时间推理） | Comparison: `162`<br>Concurrency: `125` | **287** | **16.48%** | 多视角时间线全局对齐：`Concurrency` 考同一时刻不同主体在做什么；`Comparison` 考跨主体事件先后与区间事件 | *Which pair of events happened at around the same time?* / *What happened between X and Y?* |
| **ToM** | Theory of Mind（心智理论） | 无子类 | **235** | **13.50%** | 推断他者不可见的内部心理状态：信念、误解、信息感知盲区、知识差异与行为背后的隐含意图 | *What did Katrina wrongly assume while looking at Nicous and Violet filming?* |
| **总计** | **MA-EgoQA** | 含 `157` 道 SI/TC 跨窗题与 `162` 道 TR 跨时排序题 | **1,741** | **100.00%** | 系统级跨主体、跨长程时间、跨视觉与对话模态的综合记忆与推理 | 全部为 5 选 1 多选题 |

从 Fig. 3 报告的语言与时空分布统计还可以看出基准的均衡性设计：

- **疑问词类型分布**：以 `What`（**35.4%**）与 `Who`（**28.2%**）为主干，同时包含大量高阶因果与机制追问——`Why`（**20.0%**）与 `How`（**10.1%**），辅以 `When`（**4.0%**）与 `Which`（**2.2%**）（合计 99.9%，为原图四舍五入结果），避免退化为单一“指认人名”的浅层匹配。
- **时间与主体覆盖均衡性**：DAY1 至 DAY6 的日级引用频次均维持在约 300–400 次高位（DAY7 因录制收尾略低，约 200 次左右）；6 位主体（Jake、Alice、Tasha、Lucia、Katrina、Shure）的累计引用次数均在约 2,600–3,600 次区间内，没有出现单一天数或单一主角垄断测评的现象。

### 关键边界辨析：MA-EgoQA 测什么 vs. 不测什么

在汇报与横向对比具身智能基准时，必须严格划清 MA-EgoQA 的评测边界，避免概念泛化：

- **它真正测什么**：
  1. **系统级多流记忆构建**：能否把 6 条并行、局部可观测、总长 266 小时的第一视角视听流压缩对齐为全局一致的结构化事件表征；
  2. **跨主体与跨非连续时间窗检索**：能否针对涉及 2–6 名成员、跨数天间隔的复杂查询，精准路由到对应主体与时间片段并抑制海量无关噪声；
  3. **跨视角认知与物理状态聚合**：能否融合不同主体的所见所闻，推断视角盲区导致的错误信念（ToM）、统计全局物体状态变更（EI）以及精确对齐并发/先后事件（TR）。
- **它明确不测什么**：
  1. **不测多机器人在线语言协商与分布式通信协议**：虽然面向多具身智能体系统（MAS），但测试时并不要求智能体在环境中通过实时对话协商行动方案，也不考察通信带宽约束下的协作探索策略（区别于 CoELA、Co-NavGPT、PARTNR 等具身协作执行基准）；
  2. **不测物理环境闭环动作执行与操作控制**：即便 `Task Coordination (TC)` 占全库 27.80%，它考察的是系统能否**事后理解和回答**历史上谁承担了什么角色、分工如何衔接，而不是评估机器人是否真的执行并完成了物理操作任务；
  3. **不测开放式长文本生成的主观质量**：所有题目均标准化为五选一客观选择题，评价指标聚焦答案准确率（而非自由生成的流畅度或推理步骤自动打分）。

## 四、输入、输出与评分协议

- **标准输入**：每道查询对应的完整搜索空间均为 **6 位智能体连续 7 天的 266 小时第一视角视频流**及其配套的多粒度密集字幕与语音转录文本（dense captions & transcripts），外加一条自然语言问题 $q$ 与 5 个候选选项（A–E）。不同基线方法根据自身模态与上下文窗口约束，可选择读取全量拼接字幕、均匀采样视频帧，或通过检索系统动态召回文本片段与关键帧。
- **标准输出**：从 5 个选项中预测唯一正确选项（随机猜测基线为 **20.00%**）。在数据集底层标注中，每道题还保留了支持答案的**证据时间戳与智能体姓名列表**（`timestamps: [["Name", "Timestamp"], ...]`）及推理依据（`rationale`），用于人工审核、可解释性溯源以及 Oracle 上界评测。
- **评分与诊断协议**：
  - **主指标**：分别报告 SI、TC、ToM、TR、EI 五大类准确率（%），以及覆盖全部 1,741 题的整体平均准确率（Avg. Accuracy，按各类样本数加权计算）；
  - **细粒度诊断指标**：拆分报告 SI/TC 的 Single-span vs. Multi-span 准确率、TR 的 Concurrency vs. Comparison 准确率（Table 3），以及按“所需智能体数（2–6 人）”与“可用智能体数（1–6 人）”拆分的敏感性曲线；
  - **系统效率指标**：统一记录各方法平均每问输入上下文 token 数（Input context）以及在 100 道随机样本上的平均单问推理延迟（Latency，单位秒）；
  - **Oracle 上界协议**：直接将**造题阶段所使用的精准多主体原始上下文**送入模型作答，用于剥离“检索失败”与“推理失败”，量化检索瓶颈与纯推理天花板之间的差距。

# 流程与架构

阅读本论文时必须清晰区分两套独立但紧密衔接的流程架构：
1. **基准构建流水线（MA-EgoQA Construction Pipeline）**：离线执行，用于从 266 小时 EgoLife 多主体视频中自动生成、层层过滤并人工核验出 1,741 道强多主体依赖的高质量问答对；
2. **多智能体问答基线架构（EgoMAS Framework）**：在线/离线混合运行的**免训练（training-free）**推理系统，作为 MA-EgoQA 的首个多智能体专用基线，负责把多流视频压缩为事件级 4W1H 共享记忆，并在查询时执行智能体级动态检索。

## 一、MA-EgoQA 数据构建与三阶段质控全流程

![MA-EgoQA 多智能体第一视角视频问答数据构建与三阶段质控流水线](./assets/MAEgoQA/MAEgoQA_pipeline.png)

如上图（原论文 Fig. 4）所示，MA-EgoQA 的构造采用严谨的**三阶段漏斗式流水线**：左侧 `Stage I. QA Generation` 针对开放语义类（SI、TC、ToM）与结构化推理类（TR、EI）采取双轨并行生成策略；右上 `Stage II. Filtering` 通过三道递进式大模型过滤器洗掉简单题、单人题与偏置题；右下 `Stage III. Manual Verification` 由人类标注员结合原始视频与文本执行最终把关。下面严格按图中模块顺序逐一拆解。

### 1. Stage I（左上部）：SI、TC、ToM 单时间窗问答生成（Single-span QA）

- **时间切片与上下文聚合**：将每位智能体的长视频切分为固定长度的 **5 分钟窗口（5-min window）**。在每一个 5 分钟片段内，汇总该时段所有在线智能体（如 `A1, A2, A3`）的**密集视觉字幕（dense captions）与语音转录（transcripts）**（如图中示例 `"Day 1 18:00, I took out my phone and ..."`）。
- **GPT-4o 结构化生成**：将上述多主体上下文连同统一的系统提示词（Fig. S3）和类别专用提示词（Fig. S4–S6）送入 **GPT-4o**，要求每个 5 分钟窗口一次输出 10 道 JSON 格式五选一选择题，字段涵盖 `question`、`options`（5 项）、`answer`（0–4 索引）、`rationale`（引用具体人物与时间戳的解析）以及 `timestamps`（`[Name, Timestamp]` 证据列表）。
- **防捷径与防跨类混淆约束**：
  - 强制每道题必须依赖 **2 至 5 人**的记忆才能解答，且禁止在题干和选项中直接泄露时间戳；
  - 干扰项人名限定在 6 位固定成员（Jake、Alice、Tasha、Lucia、Katrina、Shure）中，选项必须为多词短语而非单个词/人名，且要求选项长度保持一致以规避长度偏置；
  - 各类别提示词显式列出“禁止项（Avoid）”实现正交解耦：例如 SI 强调闲聊/群体反应且至少涉及 3 人、禁止使用 *social/interaction/causal* 等元词汇并避免任务或时序问法；TC 聚焦目标驱动协作与分工；ToM 专攻不可见的信念、误解、视角盲区与意图。
- **原始生成规模**：单时间窗阶段共生成 **SI 33.4k**、**TC 31.6k**、**ToM 34.1k** 道候选样本，合计 **99.1k** 道。

### 2. Stage I（左下部）：SI、TC 跨时间窗问答合成（Multi-span QA）

单靠 5 分钟窗口无法充分考验“天级长程记忆”，因此论文针对 SI 与 TC 两类进一步设计了基于语义图聚类的跨时间窗合并流水线：

- **嵌入空间构图与连通分量聚类**：将每道单时间窗样本的问题 $q$ 与正确答案 $a$ 拼接，经文本编码器 $E(\cdot)$ 映射为句向量：
  $$e = E([q; a])$$
  进而计算样本对 $(i, j)$ 的余弦相似度：
  $$s_{ij} = \frac{\langle e_i, e_j \rangle}{\|e_i\|\|e_j\|}$$
  构建无向相似度图：每个节点对应一道单时间窗 QA，当且仅当 $s_{ij} \ge \delta$（$\delta$ 为预设相似度阈值）时连边 $(i, j)$。从图中提取所有节点数 $\ge 2$ 的**连通分量（connected components）**作为语义簇（如图中将围绕 `utensils` 的 *"Which utensils or items"* 与 *"How to deal with utensils"* 等散落于不同时段的单窗问答聚为同一组 `Grouped QAs`）。
- **GPT-5 合并题干与独立重造干扰项**：将同一簇内全部单时间窗问题及其正确答案连同 `QA-Merging Prompt` 送入 **GPT-5**，**先只合成跨时间窗的题干与正确答案，不生成错误选项**；随后再单独生成 4 个全新干扰项，绝不直接继承单窗题的旧干扰项，从而防止模型借助局部单窗线索做排除法。
- **原始生成规模**：跨时间窗阶段共合成 **SI Multi-span 15.9k** 与 **TC Multi-span 16.3k** 道样本，合计 **32.2k** 道。

### 3. Stage I（右侧）：TR、EI 模板驱动生成（Template-based QA）

对于目标结构高度明确的时间推理（TR）与环境物体交互（EI），开放式生成容易出现标准模糊或难以自动核验的问题，因此论文改用**预定义模板 + 多尺度上下文实例化**策略，由 **GPT-5** 执行生成：

- **TR（时间推理）双轨采样**：先对每位智能体的全量视频生成三个时间尺度的字幕——**30 秒、10 分钟、1 小时**，确保同时覆盖瞬时动作与宏大事件。在相同时间尺度下：
  - **Comparison（先后比较）**：为不同智能体随机采样**不同时间戳**的字幕；
  - **Concurrency（并发对齐）**：随机采样**同一个时间戳**，收集此时所有智能体的同步字幕；
  将采样字幕与 Table S9 中的 **7 类预定义模板**（3 类并发模板 + 4 类排序/区间模板，例如 *"When [A] was [doing X], and [B] was [doing Y], what was [C] doing?"*、*"Which is the correct sequence of events?"*、*"What happened between X and Y?"*）送入 GPT-5 生成五选一题目。Fig. S7 明确要求：干扰项必须为**全新构造的事实性错误描述**（不得直接挪用给定上下文中的真实片段），且动作描述需聚焦较宽泛的事件而非字幕里过度琐碎的动作词。
- **EI（环境交互）以物体为中心的全局汇总**：先人工列出共享住宅内智能体频繁交互的物体清单（如图中 `computer`、`microwave`、`guitar`，以及 `oven`、`paper towel`、`vacuum cleaner`、`faucet` 等）。对每个目标物体，以 **6 小时或 1 天**为时间窗，跨所有智能体搜集包含该物体的全部密集字幕（如 `Microwave-related captions` of `A1, A2, A3`），搭配 Table S10 的 **4 类预定义模板**（首次使用时间、使用最多者、使用人数、最后使用者）送入 GPT-5（Fig. S8）。提示词严格界定：**仅直接物理交互才计入使用**（例如“用笔写字”算，“走向物体”这类间接接近不算，除非是电视/屏幕等观看类物体），并要求模型额外给出 1–5 分的答案置信度自评。

下表完整汇总附录 Table S9 与 Table S10 中的 **11 类结构化问句模板**，便于直观把握 TR 与 EI 两类题目的精确出题语法与推理结构：

| 类别与子类 | 原文预定义模板（Table S9 / Table S10） | 对应的跨主体推理机制 |
| :--- | :--- | :--- |
| **TR - Concurrency** | `When [Person A] was [doing X], and [Person B] was [doing Y], what was [Person C] doing?` | 双主体交叉锁定精确时间戳，再横向切入第三主体同步视角 |
| **TR - Concurrency** | `Which of the following happened while [Person A] was doing [Action A]?` | 以单主体事件为时间锚点，扫描其余主体并行流判别同步事件 |
| **TR - Concurrency** | `Which pair of events happened at around the same time?` | 对五个跨主体事件对执行全局两两时间戳比对 |
| **TR - Comparison** | `Which is the correct sequence of events? (A: Person A did X, B: Person B did Y, C: Person C did Z)` | 跨三主体定位三起非同步事件并给出全排列先后顺序 |
| **TR - Comparison** | `Which of the following happened first? (A–E 分属 5 位不同主体事件)` | 跨五主体寻找全局最早发生事件（极小时间戳检索） |
| **TR - Comparison** | `Which of the following happened last? (A–E 分属 5 位不同主体事件)` | 跨五主体寻找全局最晚发生事件（极大时间戳检索） |
| **TR - Comparison** | `What happened between when [Person A] was [doing X] and when [Person B] was [doing Y]?` | 先定位两起锚点事件界定时间闭区间，再在区间内跨流搜索中间事件 |
| **EI（首次使用）** | `When was the first time ([object] was used/[action] done) on DAY[day]?` | 聚合全天 6 流中直接交互该物体的记录并求最早时刻 |
| **EI（最高频次）** | `Who (used [object]/did [action]) the most on DAY[day]?` | 跨流统计每位智能体当天直接交互频次并求最大值主体 |
| **EI（参与人数）** | `How many people (used [object]/did [action]) on DAY[day]?` | 跨 6 流去重统计当天至少直接交互过一次的独立主体总数 |
| **EI（最后使用）** | `Who was the last person to (use [object]/do [action]) on DAY[day]?` | 跨 6 流比对当天所有直接交互时刻并锁定最晚触发者 |

### 4. Stage II（右上部）：三级自动化大模型漏斗过滤（Filtering）

为了将十几万条原始候选题精炼为真正高难度、强多主体依赖且无模型偏置的考题，论文按严格顺序执行三轮自动过滤：

1. **Zero-shot Filtering（零上下文盲测过滤，骨干：GPT-5）**：不向模型提供任何视频或字幕上下文，仅给题目与 5 个选项连续查询 **3 次**。若模型在超过 2 次试验中（原文 *"in more than two trials"*，即 3 次全中）均能答对，则判定该题可凭常识或语言规律猜出，立即剔除。
2. **Single-agent Filtering（单主体可解性过滤，骨干：GPT-5）**：从题干与正确答案中抽取出现的所有成员姓名（若未出现人名，则从 6 位智能体中随机抽取 1 人），依次**仅提供单个人的记忆**让模型作答。只要在**任意一位**单个智能体的记忆下模型答对了题目，即说明该题无需跨主体整合，立即剔除。这一关从机制上保障了 MA-EgoQA 与单视角基准 EgoLifeQA 的根本分野。
3. **Cross-Model Verification（跨模型交叉验证，骨干：Gemini-2.5-Flash & Claude-Sonnet-4）**：由于前两关与大部分生成阶段均依赖 OpenAI GPT 系列，可能隐含特定模型家族的偏置或幻觉。此关引入两个异构外部大模型，在**与造题时完全相同的多主体上下文**下重新审验每一道幸存题目的答案正确性、题干清晰度与干扰项合理性。采取一票否决制——只要 Gemini-2.5-Flash 或 Claude-Sonnet-4 中**任意一方**判定样本无效，即予以删除。

### 5. Stage III（右下部）：人工终审（Manual Verification）

经过上述自动漏斗后，进入最后的人工质检环节：由 **4 位人类审核员**在拥有所有智能体完整字幕、语音转录以及**原始视频画面**的条件下，依据与造题阶段完全一致的标准逐题把关。审核员共人工复核了 **3,436** 道候选样本，最终仅保留 **1,741** 道无歧义、证据确凿的高质量题目（人工通过率 **50.67%**）。从最初超 13 万条原始候选池一路收敛到 1,741 道精品题，近百比一的汰换率确保了基准的高信噪比。

---

## 二、EgoMAS 多智能体问答基线架构全流程

![EgoMAS 事件级 4W1H 共享记忆与智能体级动态检索框架](./assets/MAEgoQA/MAEgoQA_egomas.png)

面对 6 人 7 天共 266 小时的超长多流输入，直接把全量字幕塞给 1M 上下文 LLM 会导致严重的注意力分散与数十秒级推理延迟，而把各智能体记忆割裂开来单独检索又难以建立全局关联。为此，论文提出了一个简洁、可复现、**无需任何额外微调（training-free）**的中心化多智能体系统基线——**EgoMAS（Egocentric Multi-Agent System）**。如上图（原论文 Fig. 5）所示，其核心由左右两大耦合模块构成。

### 1. 左半部：事件级 4W1H 共享记忆（Event-based Shared Memory）

- **10 分钟同步窗口汇总**：系统以每 **10 分钟**为一个时间片（`10min window`）。在每个时间窗结束时，每个具身智能体先基于自身第一视角视频流输出一段涵盖该时段观测的个体字幕（`10min caption`），同时保留在各自的个体细粒度记忆库 $M_{a_i}$ 中。
- **中心化管理器构建 4W1H 事件表**：中心化管理器（`System`）汇集同一 10 分钟窗口内所有智能体的个体字幕，**并不直接做扁平的自由文本压缩**，而是依照 Fig. S10 的结构化提示词，先识别跨智能体的关键事件，再为每起事件抽取并更新结构化的 **4W1H 五元组**写入全局共享记忆表 $M_{\text{shared}}$：
  - **When**：事件发生的时间窗口（如 `Day1 10:00 ~`、`Day1 10:10 ~`、`Day2 13:00 ~`）；
  - **Where**（JSON 字段 `location`）：事件发生的物理空间位置（如 `Kitchen`、`Living Room`、`A2's Room`）；
  - **Who**（JSON 字段 `name: List[str]`）：参与该事件的全部智能体列表（如 `["A1", "A2"]`、`["A3", "A5"]`）；
  - **What**（JSON 字段 `action`）：高层概括事件主题与核心动作（如 `Cooking`、`Cleaning`、`Gaming`）；
  - **How**（JSON 字段 `detail`）：保留关键执行细节与原话引语（如 Fig. S10 示范中详细记录 Jake 用粉和水调面糊并说 *"I need to make batter for the pancakes."*、Lucia 端盘上桌并询问派对计划等）。
- **设计价值**：4W1H 结构天然将“跨主体视角融合”与“事件时空锚定”合二为一——哪怕 A3 和 A5 分别只在自己视野里看到扫地和擦桌，管理器在 10 分钟对齐窗口内即可把二者归并到同一条 `Day1 10:10 ~ | Living Room | A3, A5 | Cleaning` 记录中，使后续任何全局查询都能一步锁定相关事件与涉及主体。

### 2. 右半部：智能体级动态检索与响应生成（Agent-wise Dynamic Retrieval）

收到用户自然语言查询 $q$（如图中示例 `"Who cleaned the living room?"`）后，EgoMAS 不做单步暴力全文检索，而是执行由粗到细的**三步动态检索-推理流程**：

#### Step (1) 从共享记忆初筛全局事件（Retrieve from Shared Memory）

使用轻量级词法相关性打分函数 **BM25** 计算查询 $q$ 与共享记忆表 $M_{\text{shared}}$ 中每条 4W1H 记录 $m$ 的相关性分数 $s(m, q)$，召回得分最高的 Top-$n$ 条系统级事件记忆（默认超参 $n = 20$）：

$$R_{\text{sys}}(q) = \text{Top-}n \left\{ (m, s(m, q)) \mid m \in M_{\text{shared}} \right\}$$

如图中红框高亮所示，这一步迅速从长达 7 天的海量记录中锁定 `Day1 10:10 ~ | Living Room | A3, A5 | Cleaning` 这条高度相关的系统事件，同时获知潜在相关主体为 `A3` 与 `A5`。

#### Step (2) 智能体级子查询生成与细粒度回溯（Agent-wise Query Generation & Retrieval）

仅有 10 分钟级的系统事件摘要往往不足以回答细粒度的多选题（尤其是涉及谁具体做了哪个子动作、说过哪句特定台词、或视角盲区差异的题目）。因此，EgoMAS 调用骨干大模型充当**检索规划器**（提示词见 Fig. S9），输入原始问题 $q$ 与初筛共享记忆 $R_{\text{sys}}(q)$，要求模型先不要直接作答，而是动态规划一组**智能体-子查询对**：

$$Q_{\text{agent}} = \left\{ (a_j, q_j) \right\}_{j=1}^{J}$$

其中 $a_j \in \{\text{Jake, Alice, Katrina, Lucia, Tasha, Shure}\}$ 指定应回溯哪位智能体的私有记忆，$q_j$ 为量身改写的细粒度子查询。如图中所示，规划器针对 `"Who cleaned the living room?"` 拆解出两条定向检索指令：
- `(A3, sweep floor in living room)`
- `(A5, clean table in living room)`

随后，系统对每一条 $(a_j, q_j)$ 在目标智能体的个体记忆库 $M_{a_j}$ 中分别执行 BM25 Top-$k$ 检索（默认 $k = 5$）：

$$R_{a_j}(q_j) = \text{Top-}k \left\{ (m, s(m, q_j)) \mid m \in M_{a_j} \right\}$$

为避免规划器生成的某些子查询在目标个体库中强行拉回无关噪声，系统引入相关性得分阈值 $\tau$（默认 $\tau = 10$）进行硬截断过滤：

$$\tilde{R}_{a_j}(q_j) = \left\{ (m, s(m, q_j)) \in R_{a_j}(q_j) \mid s(m, q_j) \ge \tau \right\}$$

#### Step (3) 跨层级记忆融合与最终作答（Response Generation）

将全部通过阈值筛选的个体细粒度记忆取并集 $\tilde{R} = \bigcup_{j=1}^{J} \tilde{R}_{a_j}(q_j)$，连同第一步召回的全局共享记忆 $R_{\text{sys}}(q)$ 与原始问题 $q$ 一并送入响应生成模型 $F$，输出最终答案 $\hat{y}$：

$$\hat{y} = F\big(q, R_{\text{sys}}(q), \tilde{R}\big)$$

### 3. 架构定位、提示词工程细节与工程亮点

- **两阶段解耦的提示词机制（据 Suppl. G）**：
  - 在 **4W1H 共享记忆构造阶段（Fig. S10）**，提示词强制模型输出包含多个事件对象的 JSON 数组，并明确要求“尽量囊括所有关键事件、不要遗漏任何重要活动、在 `detail` 字段中保留动作细节与关键对话原话”。这种“高召回结构化抽取 + 原话保真”的约束，使后续 BM25 词法匹配既能命中高层事件语义（`action` / `location`），又能直接匹配人名列表（`name`）与对话关键词（`detail`）；
  - 在 **动态检索规划阶段（Fig. S9）**，提示词显式下达指令 **`Do not answer the question now`**，将“选择视角与改写子查询”同“生成最终答案”彻底拆分为两个独立前向步，防止骨干模型在仅见 10 分钟粗粒度共享记忆时就草率猜题产生幻觉，同时显式限定人名集合为 `{Jake, Alice, Katrina, Lucia, Tasha, Shure}` 并鼓励按需输出多条 `(name, query)` 组合，一次性触发多位相关智能体的并行回溯。
- **明确区别于“多模型自由辩论”**：EgoMAS 并不是让 6 个大模型彼此多轮聊天协商，而是采用**“离线 4W1H 全局索引 + 在线规划器定向路由 + 词法轻量双级检索”**的极简中心化架构，完全免训练、零额外参数微调。
- **极致上下文压缩与低延迟**：通过将 266 小时多流数据压缩为共享事件表加定向细粒度片段，EgoMAS 在四种骨干模型上的平均输入上下文仅 **4.6k 至 7.4k tokens**（比 1M 全字幕拼接减少 **99% 以上**的上下文长度），在 Qwen2.5VL-7B-Instruct 上的平均推理延迟低至 **1.3 秒/问**，却在准确率上全面反超 1M 上下文的 Gemini-2.5-Flash 与 GPT-5。

# 大模型相关

## 一、全流程大模型与检索组件分工总览

本论文在基准构造、质量过滤、EgoMAS 基线推理以及 16 个外部基线对比中深度调用了多种闭源旗舰模型、开源长上下文 LLM/VLM 与多模态/稠密检索器。下表严格依据原文 Sec. 4–7 及 Suppl. B/E/G/H 梳理各环节模型的精确分工：

| 所属阶段 | 核心模块 | 具体模型 / 组件 | 输入 | 输出 | 核心作用与关键约束 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **基准构建 (Stage I)** | 单时间窗 QA 生成（SI/TC/ToM） | **GPT-4o** | 5 分钟窗口内所有可用智能体的密集字幕与语音转录 + 系统/类别提示词 | JSON 格式五选一 QA（含 rationale 与 `[Name, Timestamp]` 列表） | 批量生成开放式跨主体候选题（SI 33.4k / TC 31.6k / ToM 34.1k），要求引用 2–5 人、选项等长 |
| **基准构建 (Stage I)** | 跨时间窗聚类编码 | 文本编码器 $E(\cdot)$ | 单时间窗题干与答案拼接串 $[q; a]$ | 句向量 $e$ | 计算两两余弦相似度 $s_{ij}$，以阈值 $\delta$ 提取语义连通分量 |
| **基准构建 (Stage I)** | 跨时间窗 QA 合并（SI/TC） | **GPT-5** | 语义簇内全部单窗问题与正确答案 + QA-Merging Prompt | 跨时间窗题干与正确答案（随后单独生成 4 个新干扰项） | 构造跨非连续时间窗的长程题（SI 15.9k / TC 16.3k），杜绝沿用单窗干扰项 |
| **基准构建 (Stage I)** | 模板化 QA 生成（TR/EI） | **GPT-5** | TR：30s/10m/1h 多尺度跨主体字幕 + 7 模板；EI：6h/1d 物体相关字幕 + 4 模板 | 结构化五选一 QA（EI 附带 1–5 置信度） | TR 要求干扰项全新捏造；EI 限定直接物理交互 |
| **基准构建 (Stage II)** | 零上下文 & 单主体过滤 | **GPT-5** | 零上下文仅题干选项（测 3 次）；或仅单个智能体记忆 + 题目 | 预测选项（用于判定保留或剔除） | 剔除零上下文答对 $>2$ 次的常识题，及任一单主体记忆即可答对的单视角题 |
| **基准构建 (Stage II)** | 跨模型交叉验证 | **Gemini-2.5-Flash**、**Claude-Sonnet-4** | 造题阶段完整多主体上下文 + 候选题/选项/答案 | 有效性判定（valid / invalid） | 消除单一 GPT 家族模型偏置；任一外部模型判无效即淘汰 |
| **EgoMAS 基线** | 事件级 4W1H 共享记忆构建 | 骨干 LLM/VLM（配合 Fig. S10 提示词） | 每 10 分钟窗口全部智能体的个体 10 分钟字幕 | 结构化 JSON 事件列表（`When / Where / Who / What / How`） | 将多视角碎片对齐为系统级全局事件表 $M_{\text{shared}}$ |
| **EgoMAS 基线** | 两级记忆检索器 | **BM25**（主选）；消融对比 DPR、Qwen3-Embed-0.6B、NV-Embed-v2 (7B) | 第一级：$q$ 与 $M_{\text{shared}}$；第二级：$q_j$ 与个体记忆 $M_{a_j}$ | Top-$n$（$n=20$）系统记忆与过阈值 $\tau=10$ 的 Top-$k$（$k=5$）个体记忆 | 以极低算力开销实现精准词法召回，兼顾速度（1.3s/问）与高精度 |
| **EgoMAS 基线** | 智能体级动态规划 & 响应生成 | 4 种主测骨干：**Gemini-2.5-Flash**、**Qwen3VL-8B-Thinking**、**Qwen3VL-8B-Instruct**、**Qwen2.5VL-7B-Instruct**；附录扩展：**Gemini-3-preview** | 规划步：$q + R_{\text{sys}}(q)$；作答步：$q + R_{\text{sys}}(q) + \tilde{R}$（附录消融可选叠加视觉帧） | 规划步：`[(name, query), ...]`；作答步：最终选项 $\hat{y}$ | 动态路由目标智能体并改写子查询，整合双层记忆输出答案 |
| **外部对比基线** | 全字幕拼接（7 个模型） | Gemini-2.5-Flash (1M)、Llama-3.1-Nemotron-8B (1M)、Qwen2.5-7B-Instruct-1M (500k)、GPT-5 (272k)、Qwen3-30b-a3b-instruct (240k)、gpt-oss-120b/20b (128k) | 按时间顺次拼接的全部智能体 10 分钟或 1 小时字幕（超限截断） | 预测选项 | 验证长上下文暴力拼接在 266 小时多流场景下的注意力退化 |
| **外部对比基线** | 全视频帧拼接（3 个 VLM） | VideoChat-Flash (32k, 10k 帧)、VideoXL-2 (32k, 4k 帧)、Qwen2.5-VL-7B (128k, 1.9k 帧) | 6 人 7 天全视频按时间拼接后均匀采样的视频帧 | 预测选项 | 验证纯视觉长视频大模型在缺乏转录与检索时的极限 |
| **外部对比基线** | RAG 与单主体 EgoLife 基线（6 个模型） | VideoRAG（InternVideo2 编码）、BM25、DPR、EgoRAG、Ego-R1-Agent-3B、WorldMM-8B（除 Ego-R1 外统一用 Qwen3-VL-8B-Inst 作答） | 检索出的 30 秒片段（各采 4 帧）+ 字幕；单主体模型辅以 LLM Router 选人 | 预测选项 | 对比通用视频/文本 RAG 及单主体长视频 Agent 在多主体场景下的适配短板 |

## 二、大模型能力瓶颈与多模态融合深层洞察

综合论文第 6、7 章及附录 H 的实验现象，面向多具身智能体超长第一视角问答，当前大模型暴露出四点非常值得关注的系统规律：

1. **超长上下文窗口 $\neq$ 有效多流检索能力**：即便给到 500k–1M token 上下文窗口，开源长文本模型（Llama-3.1-Nemotron-8B 仅 `21.65%`、Qwen2.5-7B-Instruct-1M 仅 `26.08%`）在全字幕拼接模式下几乎退化到接近随机猜测（`20.00%`）；即便是闭源旗舰 Gemini-2.5-Flash（1M 上下文）也只有 `36.93%`，GPT-5（272k 上下文）只有 `34.81%`。这证明在多主体多天数据中，“把所有历史一次性喂进上下文”不仅算力与延迟代价高昂（30–70 秒/问），更会导致严重的跨主体上下文干扰（context distraction）。
2. **骨干推理能力直接放大 EgoMAS 的检索收益**：固定相同的 EgoMAS 架构与超参（$n=20, k=5, \tau=10$），随着骨干模型从 Qwen2.5VL-7B-Instruct（`35.55%`）升级到 Qwen3VL-8B-Instruct（`37.68%`）、Qwen3VL-8B-Thinking（`40.26%`）与 Gemini-2.5-Flash（`41.41%`），性能呈单调跃升；在附录 H 中采用更强的 **Gemini-3-preview** 骨干时，五大类准确率进一步突破至 `40.85%–54.70%`（文本+视频加权平均约 `48.25%`）。尤其值得注意，**仅 8B 参数的 EgoMAS (Qwen3VL-8B-Thinking)** 以 `5.4k` 上下文拿到 `40.26%`，不仅超越 1M 上下文的 Gemini-2.5-Flash（`36.93%`）和 GPT-5（`34.81%`），在 TR 类别更拿到全场最高的 `47.39%`，证明**显式思考链（Thinking）在规划多主体子查询与比对时间顺序时具有显著优势**。
3. **视觉模态是必要的，但无差别叠加会带来反效果**：附录 H（Table S11 & S12）揭示了一个极具启发性的现象——对 WorldMM-8B 而言，在文本字幕之外加入视频帧后，五大类全部上涨（`+1.05%` 至 `+4.13%`），说明 MA-EgoQA 确实包含大量仅凭字幕无法覆盖的细粒度视觉状态（如手部操作、物品凌乱摆放、画笔粗细、所处楼层房间）；但对 EgoMAS（无论是 Qwen2.5-VL-7B-Inst 还是 Gemini-3-preview）而言，叠加视频帧虽然提升了依赖物理动作和环境细节的 **SI、TR、EI** 三类（如 Gemini-3-preview 在 TR 上 `+2.78%`、EI 上 `+2.79%`），却在高度依赖对话语义与隐含意图推理的 **TC 和 ToM** 上出现小幅倒退（`-0.62%` 至 `-1.28%`）。这意味着未来的多智能体问答系统不能“有帧全塞”，而必须引入**查询感知的自适应模态路由与关键帧精选机制**。
4. **检索器精度与算力开销的现实权衡**：Table 5b 表明，用 7B 参数的稠密向量检索器 **NV-Embed-v2** 替换轻量词法检索 **BM25**，可将 EgoMAS (Qwen2.5VL-7B-Instruct) 从 `35.55%` 进一步推高至 `37.91%`（`+2.36%`），但 7B 嵌入模型的编码与索引开销显著增加；而传统的 DPR（`28.67%`）与小体量 Qwen3-Embed-0.6B（`33.03%`）反而不如零参数开销的 BM25（`35.55%`），原因在于 MA-EgoQA 大量涉及精确人名、日期、特定物体名（如 `paper towel`、`microwave`、`egg tart`），词法精确匹配在实体级定位上具备天然优势。这也指向了作者在 Suppl. C 中提出的改进方向：**混合检索（稠密语义向量 + 词法匹配）**。
5. **跨类别分化的深层机理：为什么朴素 BM25 能在 SI 领跑却在 EI/TR 惨败？** 细读 Table 2 会发现一个极具启发性的反差——单纯在 30 秒细粒度片段上做词法检索的 `BM25` 基线（平均 `36.01%`）竟然在 **SI（社会互动）** 拿到全场最高的 **`44.68%`**，略高于 `EgoMAS (Gemini-2.5-Flash)` 的 `41.49%` 与 `EgoMAS (Qwen3VL-8B-Instruct)` 的 `43.09%`；但在 **EI（环境交互）** 与 **TR（时间推理）** 上，BM25 分别只有 `30.64%` 和 `33.45%`，被 `EgoMAS (Gemini-2.5-Flash)` 的 EI（**`48.19%`**，领先 `+17.55%`）和 `EgoMAS (Qwen3VL-8B-Thinking)` 的 TR（**`47.39%`**，领先 `+13.94%`）大幅拉开。背后的结构性原因非常清晰：
   - **SI 偏局部对话词法匹配**：324 道 SI 单时间窗题高度依赖某段 5 分钟内的具体对话台词和话题词，直接用 BM25 检索 5 段 30 秒原始带字幕片段就能精准命中有辨识度的罕见词，且避免了 10 分钟事件摘要可能带来的口语细节损失；
   - **EI 与 TR 强依赖全局聚合与多点比对**：无论是判断“第 5 天谁最后用了纸巾”还是“五件跨主体事件哪个最早发生”，仅靠单次查询召回 5 段 30 秒孤立片段（总计仅 2.5 分钟视野）根本无法覆盖全天或全周的多次触发记录；而 EgoMAS 先在 10 分钟粒度的 4W1H 全局事件表中一次扫入 Top-20 系统级事件（跨度可覆盖整天甚至多天的关键事件），再针对不同智能体发出多路子查询核实细节，从而在需要全局统计与跨时排序的 EI、TR 与 TC 上建立决定性优势。
   - **长上下文开源模型的“负向干扰效应”**：在全字幕拼接基线中，`Qwen3-30b-a3b-instruct`（240k 上下文）在 ToM 上仅得 **`16.60%`**，甚至显著低于五选一随机猜测（`20.00%`）；`gpt-oss-20b`（128k）在 SI 上同样跌至 `19.15%`。这说明当超长上下文塞满来自不同智能体、不同天数的相似生活片段（如每天都在厨房做饭、讨论派对与拍摄）时，缺乏检索聚焦的开源大模型不仅无法提炼正确证据，反而会被高度相似的跨天干扰片段误导，产生比盲猜更差的系统性错觉。

# benchmark与baseline

## 一、MA-EgoQA 与既有视频问答基准的横向对比

下表完整转录论文 Table 1，从问答规模、平均视频时长、第一视角属性（Ego）、天级长程（Days-Long）、跨视频协同（Cross-Video）与心智理论（ToM）六个维度展示 MA-EgoQA 的独特定位：

| 基准名称 | 问答规模 (#QA) | 平均视频时长 (Avg Len) | 第一视角 (Ego) | 天级长程 (Days-Long) | 跨视频整合 (Cross-Video) | 心智理论 (ToM) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| EgoMemoria [40] | 7k | ~60m | ✓ | ✗ | ✗ | ✗ |
| MuMA-ToM [31] | 0.9k | 36s | ✗ | ✗ | ✗ | ✓ |
| EgoSchema [27] | 5.1k | 180s | ✓ | ✗ | ✗ | ✗ |
| EgoThink [8] | 0.7k | - | ✓ | ✗ | ✗ | ✓ |
| EgoToM [26] | 1k | 300s | ✓ | ✗ | ✗ | ✓ |
| EgoLifeQA [39] | 6k | 44h | ✓ | ✓ | ✗ | ✗ |
| CVBench [49] | 1k | 106s | ✗ | ✗ | ✓ | ✗ |
| EgoExoLearn [18] | 2.2k | 13m | ✓ | ✗ | ✓ | ✗ |
| **MA-EgoQA (本文)** | **1.7k** (`1,741`) | **266h** | **✓** | **✓** | **✓** | **✓** |

可以看出，MA-EgoQA 是目前**唯一同时满足**第一视角、天级超长视频（266 小时，为单主体 EgoLifeQA 的 6 倍）、多视频流跨主体融合以及心智理论推理四重维度的基准。

## 二、基线实现细节与评测总表（Table 2）

论文在 Sec. 6.1 与 Suppl. B 中严格统一了四类共 16 个外部基线、4 个 EgoMAS 变体及 2 个 Oracle 上界的实验配置：

- **All Caption Concat Baselines（7 个）**：按时间顺序拼接所有智能体的字幕。上下文极长的 Gemini-2.5-Flash、Llama-3.1-Nemotron-8B 与 Qwen2.5-7B-Instruct-1M 拼接 **10 分钟级**字幕；其余模型按最大上下文窗口拼接 **1 小时级**字幕，超长部分逐条截断至窗口上限。
- **All Frame Concat Baselines（3 个）**：将 6 人 7 天全部视频帧按时间顺序拼接后均匀采样至各模型不报错的最大帧数——VideoChat-Flash 采样 **10k 帧**、VideoXL-2 采样 **4k 帧**、Qwen2.5-VL-7B 采样 **1.9k 帧**。
- **RAG Baselines（6 个）**：同时利用帧与字幕作为记忆。VideoRAG 用 InternVideo2 编码每段 30 秒视频及其字幕，按余弦相似度检索 Top-5 片段，每段均匀采 4 帧并连同字幕送入生成器；BM25 与 DPR 同样检索 5 个 30 秒片段 × 4 帧 + 字幕。对于原本面向单主体 EgoLife 的三套方法：EgoRAG 仅使用单人视频；Ego-R1-Agent-3B 与 WorldMM-8B 借助一个 LLM Router 决定查询哪位个体的记忆。除 Ego-R1-Agent-3B 外，所有 RAG 基线均统一采用 **Qwen3-VL-8B-Inst** 作为最终响应生成器。
- **EgoMAS（4 个骨干）**：统一设置 $n=20, k=5, \tau=10$，评测 Gemini-2.5-Flash、Qwen3VL-8B-Thinking、Qwen3VL-8B-Instruct 与 Qwen2.5VL-7B-Instruct。
- **Oracle（2 个骨干）**：直接输入造题阶段对应的精准原始上下文，衡量去除检索误差后的性能上界。

下表精确转录论文 **Table 2** 的全部实验结果（准确率单位 %，**粗体**为所有非 Oracle 模型中单列第一，<u>下划线</u>为第二）：

| 模型分类 | 模型名称 | 输入上下文 (Input context) | SI | TC | ToM | TR | EI | Avg. |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **随机基线** | Random | - | 20.00 | 20.00 | 20.00 | 20.00 | 20.00 | 20.00 |
| **All Caption Concat** | Gemini-2.5-Flash | 1M | 41.22 | 36.36 | 24.26 | <u>46.59</u> | 33.98 | 36.93 |
| **All Caption Concat** | Llama-3.1-Nemotron-8B | 1M | 20.48 | 22.93 | 20.43 | 22.65 | 21.17 | 21.65 |
| **All Caption Concat** | Qwen2.5-7B-Instruct-1M | 500k | 27.13 | 28.93 | 20.85 | 24.04 | 26.18 | 26.08 |
| **All Caption Concat** | GPT-5 | 272k | 36.17 | 33.88 | 22.55 | 39.71 | 38.72 | 34.81 |
| **All Caption Concat** | Qwen3-30b-a3b-instruct | 240k | 29.52 | 27.69 | 16.60 | 23.00 | 26.46 | 25.56 |
| **All Caption Concat** | gpt-oss-120b | 128k | 28.72 | 27.48 | 22.55 | 28.22 | 25.63 | 26.82 |
| **All Caption Concat** | gpt-oss-20b | 128k | 19.15 | 28.10 | 23.83 | 26.83 | 25.35 | 24.81 |
| **All Frame Concat** | VideoChat-Flash | 32k | 23.67 | 25.00 | 20.00 | 24.39 | 20.73 | 23.06 |
| **All Frame Concat** | VideoXL-2 | 32k | 20.21 | 19.83 | 19.15 | 20.91 | 21.73 | 20.39 |
| **All Frame Concat** | Qwen2.5-VL-7B | 128k | 26.33 | 26.45 | 21.28 | 22.22 | 25.07 | 25.22 |
| **RAG Baselines** | VideoRAG | 8.0k | 27.13 | 26.03 | 20.85 | 25.09 | 25.63 | 25.33 |
| **RAG Baselines** | EgoRAG | - | 22.34 | 21.07 | 18.30 | 15.33 | 18.87 | 19.57 |
| **RAG Baselines** | Ego-R1-Agent-3B | - | 22.34 | 25.62 | 18.30 | 26.83 | 28.41 | 24.70 |
| **RAG Baselines** | WorldMM-8B | 4.1k | 29.26 | 34.50 | 21.70 | 25.09 | 22.56 | 27.63 |
| **RAG Baselines** | BM25 | 8.1k | **44.68** | 37.60 | <u>30.21</u> | 33.45 | 30.64 | 36.01 |
| **RAG Baselines** | DPR | 7.8k | 31.12 | 28.31 | 18.72 | 26.48 | 22.84 | 26.19 |
| **Ours (EgoMAS)** | **EgoMAS (Gemini-2.5-Flash)** | **4.6k** | 41.49 | **41.32** | **33.62** | 39.37 | **48.19** | **41.41** |
| **Ours (EgoMAS)** | **EgoMAS (Qwen3VL-8B-Thinking)** | **5.4k** | 38.03 | <u>39.88</u> | 28.94 | **47.39** | <u>44.85</u> | <u>40.26</u> |
| **Ours (EgoMAS)** | **EgoMAS (Qwen3VL-8B-Instruct)** | **7.4k** | <u>43.09</u> | 39.05 | 24.26 | 35.54 | 40.67 | 37.68 |
| **Ours (EgoMAS)** | **EgoMAS (Qwen2.5VL-7B-Instruct)** | **5.4k** | 37.77 | 38.64 | 25.96 | 34.15 | 36.49 | 35.55 |
| **Oracle 上界** | Oracle (Gemini-2.5-Flash) | - | 86.44 | 97.60* | 70.21 | 88.15 | 81.34 | 83.80 |
| **Oracle 上界** | Oracle (Qwen3VL-8B-Instruct) | - | 76.86 | 80.99 | 57.02 | 77.35 | 69.92 | 73.98 |

> *注：Table 2 原文在 `Oracle (Gemini-2.5-Flash)` 的 TC 列印为 `97.60`，整体 Avg. 为 `83.80`（与 Suppl. C 所述“EgoMAS 距 Oracle 仍有约 42.4% 差距”即 `83.80 - 41.41 = 42.39%` 完全吻合；按五类题量反算，原表该处可能是 `87.60` 的印刷笔误，此处忠实保留原 PDF 数值）。

### 主表核心结论解读

1. **全行业模型普遍承压**：16 个既有基线中，最强的 1M 上下文 Gemini-2.5-Flash 也仅得 `36.93%`；开源全字幕模型无一突破 `27%`；全帧拼接模型整体垫底（VideoXL-2 仅 `20.39%`，几乎与随机无异）；单主体 EgoRAG 甚至跌至 `19.57%`（低于随机），充分印证单主体方案在多主体跨流场景下完全失效。
2. **EgoMAS 兼具显著精度优势与百倍上下文压缩**：
   - 同骨干对比下，`EgoMAS (Gemini-2.5-Flash)` 达到 **`41.41%`**，比全量 1M 拼接的 Gemini-2.5-Flash（`36.93%`）高出 **`+4.48%`**，而上下文从 `1M` 锐减至 **`4.6k`**（压缩超 200 倍），在最需要全局跨主体统计的 EI 类别上更从 `33.98%` 暴涨至 **`48.19%`**（`+14.21%`），ToM 从 `24.26%` 提升至 **`33.62%`**（`+9.36%`）；
   - 开源 8B 模型逆袭闭源旗舰：`EgoMAS (Qwen3VL-8B-Thinking)`（`40.26%`）与 `EgoMAS (Qwen3VL-8B-Instruct)`（`37.68%`）双双超越 1M 上下文的 Gemini-2.5-Flash 与 GPT-5。
3. **与 Oracle 存在巨大鸿沟**：即便当前最强的 EgoMAS (`41.41%`) 距离 `Oracle (Gemini-2.5-Flash)`（`83.80%`）仍有 **42.39 个百分点**的落差，开源 `EgoMAS (Qwen3VL-8B-Instruct)`（`37.68%`）距离同骨干 Oracle（`73.98%`）亦有 **36.30 个百分点**差距，清晰表明**核心瓶颈不在单点阅读理解，而在超长多流中的精准跨主体检索与全局记忆融合**。

## 三、细分子类与多维度挑战诊断（Table 3 及 Fig. 6–8 / S2）

### 1. 跨非连续时间窗与时间排序难度剧增（Table 3）

下表精确转录论文 **Table 3**，对比 7 个代表性模型在 SI（Single vs. Multi）、TC（Single vs. Multi）与 TR（Concurrency vs. Comparison）六个细分子类上的表现：

| 模型名称 | SI Single | SI Multi | TC Single | TC Multi | TR Concur. | TR Compare |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Qwen2.5-7B-Instruct-1M | 27.78 | 23.08 | 28.23 | 31.43 | 28.00 | 20.99 |
| GPT-5 | 37.65 | 26.92 | 35.62 | 27.62 | 42.40 | 37.65 |
| gpt-oss-120b | 30.86 | 15.38 | 29.55 | 20.00 | 25.60 | 30.25 |
| VideoChat-Flash | 24.07 | 21.15 | 26.65 | 19.05 | 27.20 | 22.22 |
| VideoRAG | 29.94 | 9.62 | 27.97 | 19.05 | 28.00 | 22.84 |
| BM25 | 41.05 | 23.08 | 39.84 | 18.10 | 38.40 | 22.84 |
| **EgoMAS (Qwen3-VL-8B-Inst)** | **46.30** | 23.08 | **43.27** | 23.81 | 36.00 | 35.19 |

数据揭示了鲜明的“断崖式退化”现象：
- **Multi-span 断崖**：几乎所有模型在跨越多个非连续时间窗的题目上准确率腰斩——例如 BM25 在 SI 上从 `41.05%` 暴跌至 `23.08%`，在 TC 上从 `39.84%` 暴跌至 `18.10%`；VideoRAG 在 SI Multi-span 甚至跌到 `9.62%`；EgoMAS 虽将 SI Single / TC Single 推高至 `46.30% / 43.27%`，在 Multi-span 上仍跌落至 `23.08% / 23.81%`。
- **Comparison 对比优势**：在需要跨不同时间点对比先后次序的 `TR Compare` 上，朴素 BM25 仅 `22.84%`（因为单次关键词检索难以同时召回分属不同天数的多个事件），而 EgoMAS 凭借共享记忆初筛加多主体定向子查询将 `TR Compare` 拔高至 **`35.19%`**（较 BM25 提升 `+12.35%`），几乎追平 `TR Concur.`（`36.00%`）。

### 2. 多主体刚需验证、随主体数衰减与效率对比

- **单主体记忆 vs. 全主体记忆（Fig. 7 & Fig. S2）**：在 Fig. 7 中，把 Qwen2.5VL 与 Qwen3VL 版 EgoMAS 限制为仅访问单一智能体记忆后，五大类与平均准确率全面大幅下滑；在附录 Fig. S2 的可用智能体数量敏感性实验中，随着系统可访问视角从 1 位成员逐步放宽至全部 6 位成员，EgoMAS (Qwen2.5VL-7B-Instruct) 的平均准确率由 **`31.99%`** 稳步攀升至 **`35.55%`**，直接证实 MA-EgoQA 的高分必须依赖多智能体信息整合。
- **所需智能体数量越多，性能越低（Fig. 8）**：按每道题实际依赖的智能体个数（2 到 6 人）分组统计，EgoMAS、BM25 与 VideoRAG 的类别平均准确率均呈现清晰下降趋势（例如 EgoMAS 从 2–3 人时的近 39% 降至 6 人时的约 30%，VideoRAG 则从约 31% 一路跌至约 19%），说明跨主体知识融合随主体数增长存在明显的复杂度瓶颈。
- **ToM 为全场最难维度**：无论哪类模型，ToM 始终稳居五大类最低分——即便 Oracle (Gemini-2.5-Flash) 在 TC/TR/SI 均超过 86%，在 ToM 上也只有 `70.21%`，而 `Oracle (Qwen3VL-8B-Instruct)` 更仅 `57.02%`。论文指出，这是因为 ToM 需要对目标、信念、感知盲区进行递归式的隐含心理状态推断，而非直接抽取表面事实。
- **推理延迟对比（Fig. 6）**：在 100 道随机采样题上的实测显示，非检索全上下文模型耗时极高（Qwen2.5-VL-7B 近 70s、Gemini-2.5-Flash 约 50s、GPT-5 约 33s、VideoChat-Flash 约 20s）；而 `EgoMAS (Qwen2.5VL-7B-Instruct)` 仅需 **`1.3 秒/问`** 即可在所有检索基线中拿到最高精度，展现出极佳的真实部署实用性。

## 四、EgoMAS 消融实验与超参/模态分析（Table 4、Table 5、Fig. S1、Table S11）

论文以 `EgoMAS (Qwen2.5VL-7B-Instruct)` 为基准（全配准确率 `35.55%`）开展了全面的结构消融、子模块消融与超参分析，并在附录 H 补充了跨模态输入消融。

### 1. 两大核心机制消融（Table 4）

未启用 Shared Memory 时，以全部智能体的 10 分钟字幕直接作为检索源；未启用 Agent-wise Dynamic Retrieval 时，仅靠共享记忆直接生成答案：

| Event-based Shared Memory | Agent-wise Dynamic Retrieval | Avg. Accuracy (%) | 相对无组件基线增益 |
| :---: | :---: | :---: | :---: |
| ✗ | ✗ | 27.80 | — |
| ✗ | ✓ | 28.20 | +0.40 |
| ✓ | ✗ | 30.04 | +2.24 |
| **✓** | **✓** | **35.55** | **+7.75** |

这一结果呈现强烈的**协同增效（synergy）**：单独加动态检索只涨 `+0.40%`（因为缺乏全局 4W1H 索引，规划器难以看清该去问哪位智能体）；单独加共享记忆涨 `+2.24%`（有了全局视角但丢了个体细节）；二者合用则跃升 **`+7.75%`**，证明“全局 4W1H 导航 + 定向个体细查”缺一不可。

### 2. 共享记忆结构与检索器消融（Table 5a & 5b）

| (a) 共享记忆结构 (Shared Memory Structure) | Avg. Acc. (%) | (b) 记忆检索器 (Memory Retriever) | Avg. Acc. (%) |
| :--- | :---: | :--- | :---: |
| Chunk | 25.96 | DPR | 28.67 |
| Triplet | 30.44 | Qwen3-Embed-0.6B | 33.03 |
| Summary | 30.67 | **Ours (BM25)** | <u>35.55</u> |
| Graph | <u>31.99</u> | **NV-Embed-v2 (7B)** | **37.91** |
| **Ours (4W1H)** | **35.55** | — | — |

- 在记忆组织形式上，原始切块 `Chunk`（`25.96%`）表现最差，三元组 `Triplet`（`30.44%`）、纯文本摘要 `Summary`（`30.67%`）与知识图谱 `Graph`（`31.99%`）均显著落后于本文的 **`4W1H` 事件结构**（`35.55%`，领先第二名 Graph 达 `+3.56%`），说明显式锚定 `When/Where/Who/What/How` 最契合多主体时空对齐与细节留存。
- 在检索器选择上，`NV-Embed-v2 7B` 虽凭庞大参数量取得 `37.91%`，但计算开销沉重；零参数的 `BM25` 以 `35.55%` 稳居第二且显著优于 `DPR` 与 `Qwen3-Embed-0.6B`，是兼顾精度与延迟的最实用默认方案。

### 3. 超参数敏感性（Suppl. A.1，Fig. S1）

针对共享记忆召回数 $n$、个体记忆召回数 $k$ 与相关性阈值 $\tau$ 三个超参的扫描实验表明：
- **$n$（固定 $k=5, \tau=10$）**：在 `20` 至 `60` 区间达到最优平台（$n=10$ 召回不足跌至 ~33.7%，$n=100$ 引入过多无关事件跌至 ~33.1%）；
- **$k$（固定 $n=20, \tau=10$）**：在 `1` 至 `20` 范围内整体非常鲁棒（在 $k=5$ 至 $k=9$ 附近维持 35.5%–36.0% 高位）；
- **$\tau$（固定 $n=20, k=5$）**：在 `2` 至 `10` 之间稳定于 ~35.0%–35.6%，一旦过高（如 $\tau=18$ 或 `24`）会过滤掉绝大多数有效个体记忆，准确率骤降至 ~31.8%–32.7%。

### 4. 输入上下文模态消融（Suppl. H，Table S11）

下表完整转录附录 Table S11，展示在响应生成阶段仅使用文本字幕（Text）与同时提供文本字幕和视频帧（Text + Video）的性能差异：

| 模型 | Text | Video | SI | TC | ToM | TR | EI |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **WorldMM-8B** | ✓ | ✗ | 27.13 | 30.37 | 17.87 | 24.04 | 19.78 |
| **WorldMM-8B** | ✓ | ✓ | 29.26 | 34.50 | 21.70 | 25.09 | 22.56 |
| *WorldMM-8B 变化 ($\Delta$)* | — | — | *+2.13* | *+4.13* | *+3.83* | *+1.05* | *+2.78* |
| **EgoMAS (Qwen2.5-VL-7B-Inst)** | ✓ | ✗ | 37.77 | 38.64 | 25.96 | 34.15 | 36.49 |
| **EgoMAS (Qwen2.5-VL-7B-Inst)** | ✓ | ✓ | 39.10 | 38.02 | 24.68 | 35.19 | 37.88 |
| *Qwen2.5-VL 变化 ($\Delta$)* | — | — | *+1.33* | *-0.62* | *-1.28* | *+1.04* | *+1.39* |
| **EgoMAS (Gemini-3-preview)** | ✓ | ✗ | 50.53 | 47.52 | 41.70 | 51.92 | 44.29 |
| **EgoMAS (Gemini-3-preview)** | ✓ | ✓ | 50.80 | 46.90 | 40.85 | 54.70 | 47.08 |
| *Gemini-3-preview 变化 ($\Delta$)* | — | — | *+0.27* | *-0.62* | *-0.85* | *+2.78* | *+2.79* |

## 五、局限性与未来方向（据 Suppl. C）

1. **单一底层场景来源**：MA-EgoQA 目前全部构建于 EgoLife 的 6 人共享住宅环境之上，尚未涵盖工业产线、户外搜救、医院或办公楼等异构场景——核心受限于 EgoLife 是当前唯一公开发布的多主体同步超长第一视角视频数据集；
2. **检索与记忆融合仍有巨大提升空间**：EgoMAS 距 Oracle 仍有约 42.4% 落差，且在 Multi-span 跨天问题与 5–6 人协同问题上衰减明显；结合混合检索（lexical + dense）、层次化多尺度共享记忆以及查询自适应的关键帧选择，是后续最直接的突破口。

# 开源情况

- **官方项目主页**：[https://ma-egoqa.github.io](https://ma-egoqa.github.io)
- **论文预印本**：[arXiv:2603.09827v2](https://arxiv.org/abs/2603.09827)（2026 年 3 月 11 日发布于 `cs.CV`）
- **代码与基准开放状态**：论文摘要明确声明 **MA-EgoQA 基准数据与 EgoMAS 相关代码均已在官方项目页公开发布**；完整复现视频帧相关实验需配套获取公开的底层多主体第一视角视频数据集 **EgoLife**（CVPR 2025）。
