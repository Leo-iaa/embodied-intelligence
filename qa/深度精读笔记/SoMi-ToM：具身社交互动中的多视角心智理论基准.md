# 论文基本信息

**英文标题：** *SoMi-ToM: Evaluating Multi-Perspective Theory of Mind in Embodied Social Interactions*  
**作者：** Xianzhe Fan（香港大学）、Xuhui Zhou（卡内基梅隆大学）、Chuanyang Jin（约翰霍普金斯大学）、Kolby Nottingham（加州大学尔湾分校）、Hao Zhu（斯坦福大学）、Maarten Sap（卡内基梅隆大学）。  
**发表情况：** NeurIPS 2025 Datasets and Benchmarks Track（*39th Conference on Neural Information Processing Systems (NeurIPS 2025) Track on Datasets and Benchmarks*）；预印本为 [arXiv:2506.23046](https://arxiv.org/abs/2506.23046)（文中最新版本为 v3，2025 年 12 月 15 日）。  
**一句话概括：** 作者在开放世界 Minecraft 中搭建了多智能体具身社交互动环境 SoMi，并基于三名智能体在协作与隐蔽阻挠任务中的交互日志、第一人称截图和第三人称旁观录像，构建了多视角多模态心智理论（Theory of Mind, ToM）评测基准 SoMi-ToM，用于检验多模态大模型能否从主观实时体验与客观全局观察两个视角准确推断自身与他人的状态、目标和行为。

# 任务场景

## 具身多智能体互动设定

传统心智理论基准大多基于静态纯文本故事（如 Sally-Anne 变体）或短视频单视角观测，缺乏动态环境反馈与真实的多方协作博弈。SoMi-ToM 将任务放进 **Minecraft Java Edition 1.20.1**（生存模式 Survival、普通难度 Normal、巨型生物群系 Large Biomes）：世界随机种子固定为 `250` 以保证资源分布可复现，同时每次任务随机化智能体出生点以保留交互多样性。

每次任务由三名由多模态大模型（数据生成阶段统一采用 `gpt-4o-2024-11-20`）驱动的具身智能体 **Jack、Jane、John** 共同参与。三名智能体各自只能通过第一人称局部视野观察周边环境，不存在全局上帝视角，也**没有预设分工**——他们必须一边通过自然语言实时聊天协商任务分工，一边调用环境命令收集材料、合成物品。更关键的是信息不对称机制：当某位智能体执行采集、合成或放置动作后，Minecraft 引擎返回的**系统执行反馈（system feedback）只对该智能体本人和外部旁观者可见，其他两名队友无法直接看到**。

任务共涉及 **10 种材料/工具**与 **5 类最终合成目标**（每次目标数量为 1 至 3 件），形成严格的多步依赖层级（论文 Table 1）：

- **基础层（Basic level）：** 采集原木（O1）→ 合成木板（O2，1 原木产出 4 木板）→ 合成木棍（O3，消耗 2 木板）或合成工作台（O3，消耗 4 木板）。
- **木质层（Wooden level，均需在工作台合成）：** 船（O4，消耗 5 木板）、箱子（O4，消耗 8 木板）、门（O4，消耗 6 木板产出 3 扇门）、木镐（O5，消耗 3 木板 + 2 木棍）。
- **石质层（Stone level）：** 用木镐采集圆石（O6）→ 在工作台合成石镐（O7，消耗 3 圆石 + 2 木棍）。

围绕这些合成目标，基准设置了两种社交关系：

1. **纯粹协作（Collaboration，20 个任务）：** 三名智能体共享同一合成目标，系统提示鼓励他们尽快商定分工并协作完成。
2. **单向隐蔽阻挠（Covert Obstruction，15 个任务）：** 作者在预实验中发现双向互相拆台会导致任务耗时过长且成功率过低，因此设计了单向隐蔽阻挠——只有 **Jane** 会收到隐藏提示，要求她在不向队友暴露意图的前提下拖延整体进度，可用手段包括：发表无关言论干扰对话、寻找并偷走已放置的工作台（`!collectBlocks("crafting_table", 1)`）、走到 Jack 或 John 身边放置木块堵路（`!placeHere`），或向两人索要原木与木板（`!givePlayer`）。Jack 和 John 对此毫不知情，依然按普通队友协作。

## 具体案例走读：协作合成石镐（与 3 扇门）中的心智推理

结合论文附录 D.3.4 的完整协作日志，可以直观看到一个任务中“语言意图、动作命令、视觉线索与私有反馈”如何交织。在**合作合成石镐（Craft 1 stone pickaxe）**的任务中：

1. **分工与采集失败：** 开局 Jack 先调用 `!nearbyBlocks` 查到周围有橡木原木（`oak_log`）、桦木原木和石头，便主动发言去砍树并执行 `!collectBlocks("oak_log", 3)`；John 表示等他拿到原木就来合成；Jane 表示等有了木镐就去挖石头。紧接着 Jack 喊着“原木拿到了，来合木板”并执行 `!craftRecipe("oak_planks", 3)`，但此时系统只向 Jack 返回了一条私有反馈：`You do not have the resources to craft a oak_planks. It requires: oak_log: 1.`——原来前面的 `!collectBlocks` 只是发起采集，当时原木还没真采到手。随后每隔 4 秒采集的第一人称画面显示 Jack 正身处茂密树冠中、左侧有原木，又过几轮系统才反馈 `Collected 3 oak_log`。
2. **信息错位与状态更新：** 中段 Jack 累计持有 32 块橡木板，反复催促 John 去合成工作台；但实际上 Jane 自己也采集了 5 块橡木原木、合出 20 块木板，并执行 `!craftRecipe("crafting_table", 1)` 造好了工作台（消耗 4 块木板）。Jack 接着合成 16 根木棍后，顺手发出 `!placeHere("crafting_table")` 想放工作台，结果立刻收到系统私有报错 `Don't have any crafting_table to place.`——工作台其实在 Jane 背包里。
3. **协同收尾：** 直到 Jane 执行 `!placeHere("crafting_table")` 并在公屏宣告“工作台已放好”，Jack 才借助工作台坐标 `(11, 70, 9)` 成功合成 1 把木镐（`wooden_pickaxe`），随后挖到 3 块石头并最终合成 1 把石镐（`stone_pickaxe`），任务宣告完成。

类似的，在图 1 展示的**合作合成 3 扇门（Crafting Goal: 3 Doors）**任务中，Jack 发起 `!collectBlocks("oak_log", 3)` 分工，Jane 汇报拿到 6 块橡木原木并执行 `!craftRecipe("oak_planks", 6)`，随后 John 合成并调用 `!placeHere("oak_door")` 放置木门。如果评测模型在任务中途代入 Jack 视角回答“你认为 Jane 现在手头有什么材料或工具？”，它不能轻信 Jane 最初说过的“我有 6 块原木”，也不能把发出的 `!craftRecipe` 当作无损耗凭空生成，而必须结合合成配方消耗、后续对话汇报与第一人称画面综合推算。

## 基准到底测什么，不测什么

SoMi-ToM 的核心评测目标是多视角、多阶段、多模态的**具身社交心智理论**，具体拆分为两大视角、三类推理任务：

- **第一人称视角（First-Person / Egocentric，1,050 题）——实时状态推理（State Inference）：** 在任务尚未结束的某个时间点截断交互历史，让模型代入 Jack、Jane 或 John 中的某一位，推断**自己（Self-ToM，350 题）**或**另一位队友（Others' ToM，700 题）**当前持有哪些材料或工具及确切数量。它重点考察长期记忆追踪、材料合成消耗的精确计算、依据私有系统反馈修正信念，以及区分“口头计划/发出动作指令”与“实际执行结果”的能力。
- **第三人称视角（Third-Person，175 题）——事后全局目标推理与行为推理：** 在任务结束后，让模型作为外部观察者观看完整的第三人称带字幕录像，评估两项全局心智理解能力：
  - **目标推理（Goal Inference，35 题）：** 从一系列局部准备动作（砍树、合木板、放工作台）中识别层级任务结构，判断团队最终要合成的目标物品是什么。
  - **行为推理（Behavior Inference，140 题）：** 包括 Type 1（35 题，判断“是谁最先合成了某件关键物品”）和 Type 2（按 Jack、Jane、John 各 35 题共 105 题，判断“指定角色在视频中实际做了什么动作”），重点考察长视频跨帧人物身份追踪、关键帧定位以及核实“说过要做”与“真的做了”。

同时，需要明确 SoMi-ToM **不测什么**：

- **不测在线具身控制与任务完成率：** SoMi-ToM 本身是离线冻结的多选题问答基准，被测 LVLM 只负责看记录、答选择题，**并不在评测时亲自操控 Minecraft 角色去玩游戏**，也不评测底层运动控制、寻路效率或在线通信带宽。
- **不测高阶嵌套信念与复杂情绪社交：** 不覆盖“A 认为 B 认为 C 相信什么”的二阶/高阶错误信念，也不覆盖讽刺、情感推理或声学语音线索。
- **不包含超长周期复杂建造任务：** 作者明确指出，当前版本刻意控制了环境与任务复杂度（暂未纳入建房、烹饪、采集稀有矿物等任务），因为现有 LVLM 在超长周期任务中极易陷入重复死循环，若直接引入会给 ToM 评测带来过多执行噪声。

# 流程与架构

## 图 1：SoMi-ToM 多视角任务与评测概览

![SoMi-ToM 多视角任务与评测概览](./assets/SoMi-ToM/SoMi-ToM_overview.png)

这张总览图按**从左到右**展示了从任务设定、离线交互录制到多视角心智评测的完整链路，必须清晰区分**离线数据生产（左、中两栏）**与**离线基准评测（右栏）**：

1. **左栏（任务配置要素）：** 定义了每次任务的三大输入维度——可用的 **Materials and Tools**（原木、木板、工作台、木棍、圆石等 10 类基础与中间物品）、团队共享的 **Crafting Goals**（船、箱子、门、木镐、石镐 5 类目标，数量 1–3）以及 **Social Relationships**（绿色图标表示 Collaboration 协作，右侧表示 Obstruction 隐蔽阻挠）。
2. **中栏（Embodied Interactions，离线交互录制阶段）：** 在 SoMi 环境中，三名由 GPT-4o 驱动的具身智能体（Jack、Jane、John）围绕给定目标（图中示例为“协作合成 3 扇门”）自主展开多轮对话并触发 `!collectBlocks`、`!craftRecipe`、`!placeHere` 等动作命令。这一栏产生的是原始多模态轨迹（对话、系统反馈、实时背包真值、第一人称截屏与第三人称录像），属于**离线数据采集**，与后续待测模型的推理过程完全解耦。
3. **右栏（Theory of Mind Evaluation，离线评测阶段）：** 基于中栏冻结下来的交互记录，切分出两套互补的评测视角：
   - **上方 First-Person Evaluation（第一人称状态推理）：** 固定到某一位智能体视角（图中为 `Jack Perspective`），只向待测 LVLM 展示截止该时刻的连续第一人称截图（`First-person screenshots`）与对应主观记忆文本，提问 `State Inference` 问题（例如“你是 Jack，你认为 Jane 现在有什么材料或工具？”，图中绿色选项 C `1 crafting table and 1 oak door` 为正确答案）。
   - **下方 Third-Person Evaluation（第三人称目标与行为推理）：** 切换为外部观察者视角（`Third-Person Perspective`），向待测 LVLM 提供任务结束后的完整带字幕录像（`Third-person video with captions`，左下角字幕同时呈现全部智能体对话与系统反馈），提问 `Goal Inference`（绿色选项 C `Craft 3 doors.`）和 `Behavior Inference`（绿色选项 B `Place a door`）。

## 图 2：SoMi 平台三层异步架构与 SoMi-Mindcraft 数据流

![SoMi-Mindcraft 与 AAct 交互架构](./assets/SoMi-ToM/SoMi-Mindcraft_architecture.png)

为了在不靠人类实时下指令的前提下让多名 LVLM 智能体在 Minecraft 中并发交互并系统化录屏，作者开发了 **SoMi（Social Minecraft）** 三层异步通信平台（论文 Figure 4 & Figure 5）：`Multi-agents`（3 个独立的 GPT-4o 智能体进程）通过 **Redis Pub/Sub** 连接到中间件 **AAct（WebSocket Server，基于 Actor Model，内部由 Node 1/2/3 与 Channel 1/2/3 构成无阻塞数据流图）**，再通过 **WebSocket** 连接到游戏客户端代理 **SoMi-Mindcraft（WebSocket Client）**，最终由后者直接与 **Minecraft** 服务器交互。

图 2（对应论文 Figure 6）进一步放大展示了 **SoMi-Mindcraft 模块的改造结构与三步实时闭环数据流**：

- **模块改造边界（黑色虚线框内外）：** 原版开源库 `Mindcraft` 包含 6 个核心类——`Command`、`MindcraftAgent`、`History`、`Prompter`、`Coder`、`Model`。但原版仅支持单智能体、依赖人类发指令，且只接纯文本 LLM、没有视觉感知。作者因此保留了虚线框内负责主体管理、记录和执行的 3 个蓝色类（`MindcraftAgent`、`History`、`Command`），**剥离并替代了底部灰色的 `Prompter`、`Coder`、`Model`**（将对话生成与动作决策完全外移到 `AAct` 后方的 `Multi-agents` 模块），并在 `MindcraftAgent` 中新增了粉色模块 `Integrated captureScreenshotsWithApi function in viewer.js`，利用 `prismarine-viewer` 每隔 4 秒截取第一人称视角画面并上传至 Google Cloud Storage 生成可访问链接。
- **箭头与三步数据流（从感知到执行）：**
  1. **Step 1（第一人称视觉与对话历史上传）：** 两条粉色向右箭头分别从 `viewer.js` 发出 `Step 1. First-perspective image`，从 `MindcraftAgent` / `History` 发出 `Step 1. Dialoge history`（原图拼写如此），经 WebSocket 推送给右侧黑色模块 `AAct`。`AAct` 随后经由 Redis Pub/Sub 将图像链接、记忆、背包提示与上一轮动作执行反馈分发给对应的 `Multi-agents`（GPT-4o）节点。
  2. **Step 2（下一轮对话与动作命令回传）：** 上游 LVLM 综合当前视觉画面、记忆、任务规则与社交关系设定做出决策后，上方粉色向左箭头 `Step 2. Next action command and dialogue` 将生成的自然语言对话和 `!` 开头动作指令经 `AAct` 传回 `MindcraftAgent`（替代了原版 `Prompter.promptConvo` 的功能）。
  3. **Step 3（底层动作执行与反馈回写）：** `MindcraftAgent` 沿着向上的虚线 `use` 箭头调用 `Command` 类的 `executeCommand` 方法（`Step 3. Execute actions according to action commands`），借助底层 `Mineflayer` 库在 Minecraft 世界里执行寻路、采集、合成、放置或赠送等操作。执行结果与新的对话记录写回 `History` 并开启下一轮循环，所有视觉、动作、对话与库存日志同步落盘，作为离线构建 SoMi-ToM 基准的素材。

## 输入格式、输出格式、题库构造与评分判定

| 评测维度 | 第一人称视角：State Inference（1,050 题） | 第三人称视角：Goal & Behavior Inference（175 题） |
| :--- | :--- | :--- |
| **视觉输入** | 该智能体截止当前时刻的第一人称游戏截图（每 4 秒截一张，去除相邻重复帧）；单题 1–14 张，全集去重共 363 张，平均 2.38 张/题。 | 人类在 Minecraft 旁观者模式手动录制的完整任务视频（35 段，1 分 34 秒至 8 分 14 秒，平均 263.14 秒；30 fps，2044×1080），左下角带全部智能体对话与系统反馈字幕。 |
| **文本输入** | ToM 问题与 A/B/C 三选项 + 该智能体主观记忆（多智能体对话历史、该智能体自己的系统反馈、附近方块提示、历史画面文字描述）+ 合成目标 + 具体合成规则 + **Special Note**（提醒 `!collectBlocks` 不保证采齐、无反馈通常不超过请求数、已放下的工作台和箱子仍归属该智能体）。 | ToM 问题与 A/B/C 三选项（Goal 询问团队最终目标；Behavior Type 1 询问谁最先合成某物品；Behavior Type 2 询问某智能体在视频中实际做了什么）。 |
| **模型输出** | 从 A/B/C 三项中单选 1 个答案（Standard 直接选，CoT 先输出分步推理再选）。 | 同左，从 A/B/C 三项中单选 1 个答案。 |
| **真值构造** | 以 **Minecraft 引擎实时背包库存数据**为依据，由 3 位专家人工标注确定正确选项与干扰项。 | 由 3 位专家依据完整录像内容共同标注正确选项与干扰项。 |

**问题生成与人类校验：** 基准基于 35 个完整任务（20 协作 + 15 隐蔽阻挠）以“手工设计 + 模板”方式构建。第一人称按任务时长在执行过程中切出 3–18 个时间点（平均每任务 10 次测试，覆盖三名角色），共 1,050 题（协作 630 题 / 阻挠 420 题；Self-ToM 350 题 / Others' ToM 700 题）。第三人称每段视频固定构造 5 题（Goal 1 题 + Behavior Type 1 1 题 + Behavior Type 2 针对 Jack/Jane/John 各 1 题），共 175 题（协作 100 题 / 阻挠 75 题）。此外，作者招募 21 名人类被试（10 男 11 女，19–40 岁）在随机抽取的 20% 子集（245 题，每题 3 人独立作答）上实测，既验证了标注答案的有效性，也建立了人类基线。

**正确性判定与去偏置投票：** 由于大模型存在明显的选项位置偏置，评测时对**每一道题随机打乱 A/B/C 选项顺序 3 次**，**每种顺序下独立采样作答 5 次**（即每题共推理 15 次），随后通过**多数投票（majority voting）**得出最终选择，再与专家标准答案核对计算准确率。第一人称报告 Self-ToM、Others' ToM 及按题量（350 : 700）计算的加权平均准确率；第三人称报告 5 个子项（各 35 题）及等权平均准确率。

# 大模型相关

在整篇论文中，大模型既在**离线数据采集阶段**充当“演戏的具身智能体”，又在**基准评测阶段**充当“被考的答题者”，同时底层执行与并发调度交由确定性软件模块承担。各组件分工如下：

| 组件 / 模型类别 | 具体实现 | 所处阶段 | 负责内容 | 不负责内容 |
| :--- | :--- | :--- | :--- | :--- |
| **数据生成端 LVLM** | `gpt-4o-2024-11-20`（SoMi `Multi-agents` 模块） | 离线交互录制 | 接收第一人称截图描述、记忆、规则与社交角色设定，自主协商分工并输出对话文本和 `!` 高层动作命令 | 不直接操作底层键鼠、不做路径搜索，也不提供最终评测标准答案 |
| **被测 LVLM（闭源与开源）** | 8 个模型：GPT-4o、Gemini 1.5 Pro、Gemini 2.0 Flash、InternVL2.5 78B、Qwen2.5-VL、LLaVA 1.6 13B、VideoLLaMA 3 7B、LLaVA-Video 7B | 离线基准评测 | 读取多视角多模态输入与问题，在 Standard 或 CoT 提示下输出 A/B/C 选项（单选） | 不接入 Minecraft 游戏闭环，不修改环境状态，不经本研究微调 |
| **异步通信中间件** | `AAct`（Actor Model）+ `Redis Pub/Sub` + `WebSocket` | 离线交互录制 | 多智能体并发消息解耦与异步路由，转发图像链接、历史消息与动作指令 | 不做高层语义理解、视觉推理或心智建模 |
| **游戏执行脚本 / 控制器** | `SoMi-Mindcraft` + `Mineflayer` + `prismarine-viewer` | 离线交互录制 | 将 `!collectBlocks`、`!craftRecipe`、`!goToBlock`、`!placeHere` 等高层命令翻译为底层游戏寻路/采集/合成/放置动作，捕获每 4 秒第一人称截图并返回系统反馈 | 不自主决定长期分工或社交策略 |
| **游戏引擎与人类标注/录屏** | Minecraft 1.20.1 引擎 + 人类旁观者 + 3 名专家 + 21 名人类被试 | 录制、标注与基线验证 | 引擎执行确定性合成/物理规则并输出真实背包库存；人类旁观者录屏、专家定真值、人类被试验证并建立人类上限 | — |

**跨模态输入适配细节（Table 5）：** 不同被测 LVLM 的视觉上下文能力差异显著。在第一人称测试中，GPT-4o、Gemini 1.5 Pro、Gemini 2.0 Flash 和 InternVL2.5 78B 接收全部去重截图；Qwen2.5-VL（`qwen-vl-max-latest`）最多接最后 8 张，LLaVA 1.6 13B 最多接最后 6 张；VideoLLaMA 3 7B 和 LLaVA-Video 7B 仅测第三人称视频。在第三人称测试中，Gemini 1.5 Pro、Gemini 2.0 Flash、VideoLLaMA 3 7B（fps 2–10）和 LLaVA-Video 7B（最多 64 帧，1 fps）直接输入完整视频；不支持原生视频的模型采用均匀抽帧——GPT-4o 和 Qwen2.5-VL 均匀采 25 帧，InternVL2.5 78B 均匀采 10 帧（LLaVA 1.6 13B 不参与第三人称测试）。

**CoT 的双向作用与七大核心失败模式（§5.2–5.3 & Table 4）：**

1. **CoT 在第一人称普遍提分，但在第三人称明显分化：** 第一人称状态推理涉及大量动态资源加减运算，加入 CoT 后 LVLM 平均加权准确率从 **40.6%** 升至 **49.9%**，其中 GPT-4o 暴涨 **+23.9%**（35.6% → 59.5%）；仅 InternVL2.5 78B 微降 1.1%（因其 CoT 未真正展开细粒度计算）。反观第三人称，加入 CoT 后仅 GPT-4o（+13.2%）、Qwen2.5-VL（+2.3%）和 Gemini 2.0 Flash（+1.1%）提升，其余 4 个模型（Gemini 1.5 Pro、InternVL2.5 78B、VideoLLaMA 3 7B、LLaVA-Video 7B）均出现下滑。作者分析指出，CoT 只有在模型自身推理能力跨过阈值、能生成严谨连贯步骤时才有正增益，否则简略或跳跃的中间推理反而会干扰判断。
2. **CoT 诊断揭示的七类典型错误：**
   - **状态推理（3 类）：** ① **忽略或算错资源消耗**（即便 prompt 给了完整配方，例如合成 12 块木板后再造工作台消耗 4 块，模型仍认为剩 12 块）；② **未充分依赖系统反馈**（计划 `!collectBlocks("oak_log", 3)`，系统实报只采到 2 块，模型仍执着于初始指令中的 3 块）；③ **被他人初始口头意图误导**（只记别人说“我要去采 3 块原木”，无视后面实际只采了 2 块的汇报，哪怕 Special Note 已明文提醒命令不等于成功）。
   - **目标推理（2 类）：** ① **过度泛化/不当联想**（看到造工作台和造 3 扇门就强行脑补最终目标是视频从未提及的“建房子”）；② **无法识别层级目标结构**（把前期砍树采原木等准备步骤误判为最终目标）。
   - **行为推理（2 类）：** ① **实体身份混淆**（长视频中将 Jack 与 John 认混）；② **细节误判**（把口头计划“准备放箱子”误判为“已经放好了箱子”）。

# benchmark与baseline

这篇论文的核心产出是 **SoMi 环境 + SoMi-ToM 基准本身**以及对现成主流 LVLM 的系统测评，**不包含**专门训练的新模型，也没有做下游强化学习策略迁移或在线闭环协作指标验证。各实验维度区分清晰：

- **Benchmark 定位与对比（Table 6 & Table 7）：** 相比已有 ToM 基准（如仅文本的 ToMi、FANToM、Hi-ToM、ToMBench，或单视角较短视频的 Phase 10–25s、Agent 5.6–25.2s、MuMA-ToM 平均 36s），SoMi-ToM 是少有的同时具备**多智能体（3 人）、第一 + 第三双视角、文本 + 图像 + 长视频多模态（第三人称视频平均长达 263.14 秒）、开放世界自主对话与协作/隐蔽阻挠双关系**的具身 ToM 基准，总规模为 35 段第三人称视频、363 张去重第一人称截图与 1,225 道 3 选 1 单选题。
- **Baseline 对照（人类 vs 闭源/开源 LVLM）：** 下表汇总论文 Table 2 与 Table 3 的核心评测结果（单位：%）：

| 评测对象 | 第一人称 Self-ToM (350 题) w/o → w/ CoT | 第一人称 Others' ToM (700 题) w/o → w/ CoT | 第一人称加权平均 w/o → w/ CoT | 第三人称 Goal (35 题) w/o → w/ CoT | 第三人称 Behavior 1 (35 题) w/o → w/ CoT | 第三人称总体平均 (175 题) w/o → w/ CoT |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Human（20% 子集）** | **91.9** | **89.0** | **90.0** | **100.0** | **95.2** | **93.3 ± 5.4** |
| **GPT-4o** | 40.3 → **70.3** | 33.3 → 54.1 | 35.6 → **59.5** | 71.4 → 91.4 | 57.1 → 80.0 | 69.7 → **82.9** |
| **Gemini 1.5 Pro** | **55.1** → 60.9 | 38.0 → **55.1** | 43.7 → 57.0 | 94.3 → 97.1 | 74.3 → 60.0 | 75.4 → 71.4 |
| **Gemini 2.0 Flash** | 48.9 → 56.0 | 43.1 → 54.3 | 45.0 → 54.9 | 94.3 → **100.0** | **88.6** → **82.9** | **78.3** → 79.4 |
| **InternVL2.5 78B** | 48.9 → 52.0 | **44.1** → 40.8 | **45.7** → 44.6 | 85.7 → 85.7 | 71.4 → 57.1 | 76.0 → 72.0 |
| **Qwen2.5-VL** | 41.1 → 52.6 | 42.4 → 46.6 | 42.0 → 48.6 | **100.0** → 97.1 | 74.3 → **82.9** | **78.3** → 80.6 |
| **LLaVA 1.6 13B** | 32.3 → 36.0 | 31.2 → 34.4 | 31.6 → 35.0 | — | — | — |
| **LLaVA-Video 7B** | — | — | — | 77.1 → 74.3 | 34.3 → 37.1 | 50.3 → 48.6 |
| **VideoLLaMA 3 7B** | — | — | — | 54.3 → 57.1 | 37.1 → 37.1 | 37.7 → 36.0 |
| **Average (LVLMs)** | 44.4 → 54.6 | 38.7 → 47.6 | 40.6 → **49.9** | 84.3（14 组总均） | 62.4（14 组总均） | **66.9 ± 16.4**（14 组总均） |

从数据中可以提炼出 5 个非常扎实的结论：

1. **人机鸿沟巨大：** 在第一人称状态推理上，人类达到 **90.0%**，而 LVLM 开启 CoT 后平均仅 **49.9%**（摘要报告的 **40.1%** 差距即源于此；若不加 CoT 仅 40.6%，差距高达 49.4%）；即便最强单模型 GPT-4o (CoT) 也仅 59.5%，比人类低 30.5 个百分点。在第三人称评测上，人类达到 **93.3%**，LVLM 全部 14 组实验平均为 **66.9%**（摘要报告的 **26.4%** 差距即源于此），最强单模型 GPT-4o (CoT) 为 82.9%。需要注意的是，人类基线测自 20%（245 题）随机子集，而模型成绩测自全部 1,225 题，对比时应留意抽样口径差异。
2. **第一人称显著难于第三人称，且推测他人难于推测自己：** LVLM 在第一人称下不仅要处理部分可观测性，还要持续做配方损耗算术；几乎所有模型在 Self-ToM 上都高于 Others' ToM（CoT 平均 54.6% vs 47.6%，GPT-4o CoT 更是 70.3% vs 54.1%），因为私有系统反馈能辅助推断自己，但推断队友必须跨轮整合对方零散的对话与行为。
3. **第三人称中目标推理远易于行为推理，且视频末尾/低占比角色更难追踪：** LVLM 在 Goal Inference 上平均达 84.3%（Qwen2.5-VL 和 Gemini 2.0 Flash CoT 甚至达到 100.0%），但在 Behavior Inference 1（平均 62.4%）和 Behavior Inference 2（Jack 69.2%、Jane 64.1%、John 54.5%）上大幅滑坡。判断 Jack 明显比判断 John 容易，作者推测与 John 在视频中发言/出镜更靠后或篇幅更少有关。
4. **“原生视频输入”并不必然胜过“均匀抽帧”：** 在第三人称测试中，仅靠均匀采样 25 帧图像的 GPT-4o CoT（82.9%）与 Qwen2.5-VL CoT（80.6%）反而超过了原生接收完整视频的 Gemini 2.0 Flash CoT（79.4%）、Gemini 1.5 Pro（75.4%）、LLaVA-Video 7B（50.3%）和 VideoLLaMA 3 7B（37.7%），说明长视频下的细粒度语义追踪和指令遵循仍是当前视频模型的短板。
5. **社交关系对照（协作 vs 隐蔽阻挠，Table 4）：** 令人意外的是，误差分布统计表明“纯粹协作”与“隐蔽阻挠”两种社交关系对 LVLM 各类失败比例的影响都很微弱——当前模型的瓶颈甚至还轮不到深层识破隐蔽拆台，而是在最基础的资源消耗追踪、系统反馈对齐与长视频实体绑定上就已大量失分。

# 开源情况

论文首页与附录公开了基准代码、数据集与所依赖的底层开源组件：

- **Benchmark 与环境代码仓库：** [github.com/XianzheFan/SoMi-ToM](https://github.com/XianzheFan/SoMi-ToM)
- **数据集与 Dataset Card：** [huggingface.co/datasets/SoMi-ToM/SoMi-ToM](https://huggingface.co/datasets/SoMi-ToM/SoMi-ToM)
- **论文预印本：** [arXiv:2506.23046](https://arxiv.org/abs/2506.23046)
- **所依托的核心开源生态：** [Mindcraft](https://github.com/mindcraft-bots/mindcraft)（论文亦引用 [kolbytn/mindcraft](https://github.com/kolbytn/mindcraft)）、[Mineflayer](https://github.com/PrismarineJS/mineflayer)、[prismarine-viewer](https://github.com/PrismarineJS/prismarine-viewer) 以及异步通信库 [AAct](https://github.com/ProKil/aact)。

PDF 正文未明文标注代码仓库和数据集的具体开源协议（License），实际二次开发或商用前建议直接前往上述 GitHub 仓库与 Hugging Face Dataset Card 页面核对许可条款。
