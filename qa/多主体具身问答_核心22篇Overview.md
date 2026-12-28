---
title: 多主体具身问答：核心 22 篇研究全景（EQA / VQA / ToM-QA）
tags:
  - 具身智能
  - 具身问答
  - 多主体协作
  - Overview
core_count: 22
updated: 2026-12-21
---

# 多主体具身问答：核心 22 篇研究全景（Overview）

> [!NOTE] 收录范围与交互图谱
> - 严格对应 NeoRead `具身问答/高相关` 全部 **22 篇核心文献**，统一收口为 **EQA（4 篇）/ VQA（12 篇，分 3 子组）/ ToM-QA（6 篇）** 三大类。
> - 配套离线交互入口：
>   - 一体化 Overview + 数据集交互全景页：[数据集可视化/index.html](./数据集可视化/index.html)
>   - 按 `Code / Data / Visualization` 三段式归档的工程目录：[Datasets/index.html](./Datasets/index.html)

---

## 一、三大类界定与术语速查

### 1.1 三大核心分类定义（共 22 篇）

| 一级分类 | 篇数 | 一句话界定 | 典型输入与运行形态 | 最容易卡死现有 MLLM 的地方 |
| :--- | :-: | :--- | :--- | :--- |
| **一、多智能体 EQA** | **4** | **“先动/先传，再答题”**：多机必须在 3D 环境中主动移动探索，或在无线带宽受限下挑选高价值记忆上传聚合，才能凑齐答题证据。 | 多机在线位姿/轨迹 + 局部连续观测 + 停止/通信/航点控制决策（闭环） | 探索分工重叠、无线带宽瓶颈、何时停止（STOP）与何时发起澄清提问的联合权衡 |
| **二、多视角 / 多智能体 VQA** | **12** | **“看现成的多视角图/视频直接答题，不移动”**：环境与画面已预先采好，重点考跨机位几何对齐、空地视角变换、或视野隔离下的隔空语言协同。 | ① **隔空语言对话（2）**：多独立大脑严禁传图，仅靠自然语言拼图；<br/>② **多机/空地协同（7）**：2–6 架 UAV / 空地异构 / 多机器人同步图或长视频；<br/>③ **单系统多视角标尺（3）**：纯多相机无外参基准，用于给多机 VQA 立标尺。 | 缺乏相机外参时的左右/朝向翻转、空地俯视↔平视几何断层、隔空纯语言通信掉点（−10%~12%）、以及加视角反退化（$\delta_{\text{dis}}$） |
| **三、具身多主体 ToM-QA** | **6** | **“在信息不对称下猜别人知道什么、想干什么”**：不同智能体视野/经历不同，模型必须把「物理世界真值」与「某主体的私有错误信念」严格分离。 | 多主体互动视频 / 第一与第三视角双轨轨迹 / 2D 网格 / 音视频视锥 / 可执行双库状态码 | 自我中心偏见（把上帝视角真值泄漏给盲区队友）、视锥可见性误判、协作与隐蔽阻挠（Hinder）混杂下的二阶信念崩塌 |

### 1.2 具身 QA 全家福边界表（为什么这 4 类不在本 22 篇核心库内）

| 邻近方向 | 代表工作（Vault 内低相关/背景） | 与本 22 篇核心库的区别 | 不纳入原因 |
| :--- | :--- | :--- | :--- |
| **IQA（Interactive QA）** | Interactive Question Answering 等单机开关门查物 | 单主体靠物理交互（开柜、推门）找答案 | 属于单智能体物理交互探索，缺乏多主体协同或跨主体视角/信念对齐 |
| **单机 3D-QA / 单机 EQA** | [[OpenEQA：基础模型时代的开放词汇具身问答\|OpenEQA]]、[[ScanQA：面向空间场景理解的三维问答\|ScanQA]]、[[SQA3D：带情境信息的三维场景问答\|SQA3D]]、[[VSI-Bench：多模态大模型的空间观察、记忆与回忆\|VSI-Bench]]、[[Ego3D-Bench：自我视角多视角三维空间推理\|Ego3D-Bench]] | 仅单个机器人或单条轨迹在 3D 场景内回答空间问题 | 不涉及多主体协作，归入 `问答/低相关/` 作为单机空间理解基线 |
| **单机反问澄清 / 纯导航求助** | [[CoIN｜主动提问与不确定性感知的实例导航\|CoIN]]、KnowNo、DialNav | 单机器人遇不确定性时向人类发问以完成导航或抓取 | 核心任务是实例导航/单机消歧而非多主体具身问答（除多机协同闭环 EQA 的 `CommCP` 已纳入外，其余归背景方法） |
| **机械臂 Action QA / 纯多机操作** | [[Ego to World：跨视角协同空间推理与强化学习\|Ego to World]]、[[RoCo：通过对话与反馈实现多机器人协作\|RoCo]] | 输出底层抓取位姿、机械臂轨迹或纯协同搬运规划 | 主任务是底层操作控制而非问答/证据获取/心智推理（已归入对应操作/规划目录） |

---

## 二、22 篇分类思维导图（一级：三类 → 二级：方法与系统 vs 基准）

```mermaid
flowchart LR
    ROOT["多主体具身问答核心 22 篇"]

    C1["一、多智能体 EQA (4)"]
    C2["二、多视角 / 多智能体 VQA (12)"]
    C3["三、具身多主体 ToM-QA (6)"]

    ROOT --> C1
    ROOT --> C2
    ROOT --> C3

    C1M["方法与系统 (3)"]
    C1B["基准含基线 (1)"]
    C1 --> C1M
    C1 --> C1B
    C1M --> P17["CommCP (ICRA 2026)"]
    C1M --> P16["OpenMAMS (IEEE TCOM 2026)"]
    C1M --> P19["Multi-LLM QA / MELE (arXiv:2406)"]
    C1B --> P18["SwarmEQA (arXiv:2612)"]

    C2M["方法与系统 (2)"]
    C2B["基准 (10)"]
    C2 --> C2M
    C2 --> C2B

    C2M --> P7["Seeing Together / EgoTeam (SP-CoR)"]
    C2M --> P8["MA-EgoQA (EgoMAS)"]

    C2B --> P6["CoSMIC (arXiv:2603)"]
    C2B --> P9["Bridging Blind Spots (arXiv:2611)"]
    C2B --> P1["AirCopBench (AAAI 2026)"]
    C2B --> P5["AirGroundBench (arXiv:2606)"]
    C2B --> P2["AeroGround (arXiv:2608)"]
    C2B --> P3["SpatialUAV (arXiv:2606)"]
    C2B --> P4["MaRiO (NeurIPS 2026 E&D)"]
    C2B --> P22["SSMNBench (ECCV 2026)"]
    C2B --> P21["CrossView (ECCV 2026)"]
    C2B --> P20["All-Angles Bench (AAAI 2026)"]

    C3M["方法与系统 (2)"]
    C3B["基准 (4)"]
    C3 --> C3M
    C3 --> C3B
    C3M --> P12["Spatial-Social Code / SSC (arXiv:2611)"]
    C3M --> P15["Beyond Cartesian Illusion (arXiv:2605)"]
    C3B --> P10["MuMA-ToM (AAAI 2025 Oral)"]
    C3B --> P11["SoMi-ToM (NeurIPS 2025)"]
    C3B --> P14["SpatialToM (arXiv:2611)"]
    C3B --> P13["ToM-SSI (EMNLP 2025)"]
```

---

## 三、三大类总览结构表（含真实 Obsidian 双链与交互页直达）

### 3.1 多智能体 EQA（4 篇）

| 子类（方法/基准） | 论文 | 载体 / 年份 | Obsidian 精读笔记 | 数据集可视化交互页 |
| :--- | :--- | :--- | :--- | :--- |
| 基准（兼提 SurveyCorps） | **SwarmEQA** | arXiv:2612 | 待精读 | [SwarmEQA.html](./数据集可视化/SwarmEQA.html) · [三段式](./Datasets/03_Active_MultiAgent/arXiv26-SwarmEQA/Visualization/SwarmEQA.html) |
| 方法与系统 | **CommCP** | **ICRA 2026** | [[38_CommCP_阅读笔记\|38_CommCP_阅读笔记（旧稿）]] | [CommCP.html](./数据集可视化/CommCP.html) · [三段式](./Datasets/03_Active_MultiAgent/ICRA26-CommCP/Visualization/CommCP.html) |
| 方法与系统 | **Memory in the Sky / OpenMAMS** | **IEEE TCOM 2026** | 待精读 | [OpenMAMS.html](./数据集可视化/OpenMAMS.html) · [三段式](./Datasets/03_Active_MultiAgent/TCOM26-OpenMAMS/Visualization/OpenMAMS.html) |
| 方法与系统 | **Multi-LLM QA / MELE** | arXiv:2406 | 待精读 | [MultiLLMQA.html](./数据集可视化/MultiLLMQA.html) · [三段式](./Datasets/03_Active_MultiAgent/arXiv24-MultiLLMQA/Visualization/MultiLLMQA.html) |

### 3.2 多视角 / 多智能体 VQA（12 篇，分 3 个子组）

| VQA 子组 | 方法/基准 | 论文 | 载体 / 年份 | Obsidian 精读笔记 | 数据集可视化交互页 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **隔空语言对话（2）** | 基准 | **CoSMIC** | arXiv:2603 | 待精读 | [CoSMIC.html](./数据集可视化/CoSMIC.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-CoSMIC/Visualization/CoSMIC.html) |
| **隔空语言对话（2）** | 基准 | **Bridging Blind Spots With Words** | arXiv:2611 | 待精读 | [BridgingBlindSpots.html](./数据集可视化/BridgingBlindSpots.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-BridgingBlindSpots/Visualization/BridgingBlindSpots.html) |
| **多机 / 空地协同（7）** | 基准 | **AirCopBench** | **AAAI 2026** | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/AirCopBench：多无人机协作具身感知与推理基准\|AirCopBench 精读]] | [AirCopBench.html](./数据集可视化/AirCopBench.html) · [三段式](./Datasets/01_Offline_MultiAgent/AAAI26-AirCopBench/Visualization/AirCopBench.html) |
| **多机 / 空地协同（7）** | 基准 | **AirGroundBench** | arXiv:2606 | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/AirGroundBench：异构空地多视角具身协作空间智能基准\|AirGroundBench 精读]] | [AirGroundBench.html](./数据集可视化/AirGroundBench.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-AirGroundBench/Visualization/AirGroundBench.html) |
| **多机 / 空地协同（7）** | 基准 | **AeroGround** | arXiv:2608 | 待精读 | [AeroGround.html](./数据集可视化/AeroGround.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-AeroGround/Visualization/AeroGround.html) |
| **多机 / 空地协同（7）** | 基准 | **SpatialUAV** | arXiv:2606 | 待精读 | [SpatialUAV.html](./数据集可视化/SpatialUAV.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-SpatialUAV/Visualization/SpatialUAV.html) |
| **多机 / 空地协同（7）** | 基准 | **MaRiO** | **NeurIPS 2026 E&D** | 待精读 | [MaRiO.html](./数据集可视化/MaRiO.html) · [三段式](./Datasets/01_Offline_MultiAgent/NeurIPS26-MaRiO/Visualization/MaRiO.html) |
| **多机 / 空地协同（7）** | 基准+方法 | **Seeing Together / EgoTeam** | arXiv:2605 | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/Seeing Together：多机器人协作第一视角空间推理\|Seeing Together 精读]] | [SeeingTogether.html](./数据集可视化/SeeingTogether.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-SeeingTogether/Visualization/SeeingTogether.html) |
| **多机 / 空地协同（7）** | 基准+方法 | **MA-EgoQA** | arXiv:2603 | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/MA-EgoQA：多具身智能体第一视角视频问答\|MA-EgoQA 精读]] | [MA-EgoQA.html](./数据集可视化/MA-EgoQA.html) · [三段式](./Datasets/01_Offline_MultiAgent/arXiv26-MA-EgoQA/Visualization/MA-EgoQA.html) |
| **单系统多视角标尺（3）** | 基准 | **SSMNBench** | **ECCV 2026** | 待精读 | [SSMNBench.html](./数据集可视化/SSMNBench.html) · [三段式](./Datasets/04_MultiView/ECCV26-SSMNBench/Visualization/SSMNBench.html) |
| **单系统多视角标尺（3）** | 基准 | **CrossView** | **ECCV 2026** | 待精读 | [CrossView.html](./数据集可视化/CrossView.html) · [三段式](./Datasets/04_MultiView/ECCV26-CrossView/Visualization/CrossView.html) |
| **单系统多视角标尺（3）** | 基准 | **All-Angles Bench** | **AAAI 2026** | 待精读 | [AllAnglesBench.html](./数据集可视化/AllAnglesBench.html) · [三段式](./Datasets/04_MultiView/AAAI26-AllAnglesBench/Visualization/AllAnglesBench.html) |

### 3.3 具身多主体 ToM-QA（6 篇）

| 子类（方法/基准） | 论文 | 载体 / 年份 | Obsidian 精读笔记 | 数据集可视化交互页 |
| :--- | :--- | :--- | :--- | :--- |
| 基准（兼提 LIMP） | **MuMA-ToM** | **AAAI 2025 Oral** | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/MuMA-ToM：多模态多智能体心智理论基准\|MuMA-ToM 精读]] | [MuMA-ToM.html](./数据集可视化/MuMA-ToM.html) · [三段式](./Datasets/02_Embodied_ToM/AAAI25-MuMA-ToM/Visualization/MuMA-ToM.html) |
| 基准 | **SoMi-ToM** | **NeurIPS 2025** | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/SoMi-ToM：具身社交互动中的多视角心智理论基准\|SoMi-ToM 精读]] | [SoMi-ToM.html](./数据集可视化/SoMi-ToM.html) · [三段式](./Datasets/02_Embodied_ToM/NeurIPS25-SoMi-ToM/Visualization/SoMi-ToM.html) |
| 基准 | **SpatialToM** | arXiv:2611 | 待精读 | [SpatialToM.html](./数据集可视化/SpatialToM.html) · [三段式](./Datasets/02_Embodied_ToM/arXiv26-SpatialToM/Visualization/SpatialToM.html) |
| 基准 | **ToM-SSI** | **EMNLP 2025** | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/ToM-SSI：情境化社交互动中的心智理论评测基准\|ToM-SSI 精读]] | [ToM-SSI.html](./数据集可视化/ToM-SSI.html) · [三段式](./Datasets/02_Embodied_ToM/EMNLP25-ToM-SSI/Visualization/ToM-SSI.html) |
| 方法与诊断基准 | **Beyond the Cartesian Illusion** | arXiv:2605 | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/Beyond the Cartesian Illusion：感知瓶颈下的两阶段多模态心智理论基准\|Beyond Cartesian 精读]] | [BeyondCartesianIllusion.html](./数据集可视化/BeyondCartesianIllusion.html) · [三段式](./Datasets/02_Embodied_ToM/arXiv26-BeyondCartesianIllusion/Visualization/BeyondCartesianIllusion.html) |
| 方法与系统 | **Thinking with Spatial-Social Code / SSC** | arXiv:2611 | 待精读 | [SpatialSocialCode.html](./数据集可视化/SpatialSocialCode.html) · [三段式](./Datasets/02_Embodied_ToM/arXiv26-SpatialSocialCode/Visualization/SpatialSocialCode.html) |

---

## 四、22 篇精读与开源总控表（已读 9 篇 / 待读 13 篇 · 已开源 14 篇 / 暂未开源 8 篇）

| 编号 | 论文 | 载体 / 年份 | 分类 | 方法 / 基准 | 开源状态 | 笔记状态 | 一句话核心内容 |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **SwarmEQA** | arXiv:2612 | EQA | 基准（含基线） | 暂未开源（仓库占位） | 待读 | 1–6 架无人机户外 AirSim 主动协同探索 EQA 基准与 SurveyCorps Flow-DiT 联合动作规划框架 |
| 2 | **CommCP** | **ICRA 2026** | EQA | 方法与系统 | 代码+题库开源 | [[38_CommCP_阅读笔记\|已读(旧稿)]] | 多机器人 Habitat/HM3D 在线探索，用保形预测校准候选集仅在不确定时发起最小化澄清通信 |
| 3 | **OpenMAMS (Memory in the Sky)** | **IEEE TCOM 2026** | EQA | 方法与系统 | 完全开源 (86.8 MB) | 待读 | 带宽/功率受限无线链路下的 GAE 记忆价值评估 + MemCen 功率分配 + 地面 LAQA RAG 问答 |
| 4 | **Multi-LLM QA (MELE)** | arXiv:2406 | EQA | 方法与系统 | 匿名链 401 失效 | 待读 | 多 LLM 具身零通信独立探索后，用监督学习中央聚合器 CAM 替代多数投票与自由辩论 |
| 5 | **CoSMIC** | arXiv:2603 | VQA · 隔空对话 | 基准 | 完全开源 (2.47 GB) | 待读 | 两独立大脑视野严密隔离，仅凭最多 10 轮纯自然语言对话完成从锚点到全局地图的 5 层空间推理 |
| 6 | **Bridging Blind Spots With Words** | arXiv:2611 | VQA · 隔空对话 | 基准 | 暂未开源（录用公开） | 待读 | N 个私有视角 Speaker（每条 ≤60 词）向零视觉 Listener 传话的双认证基准，揭示去中心化通信 RL 上界 |
| 7 | **AirCopBench** | **AAAI 2026** | VQA · 多机空地 | 基准 | 完全开源 (891 MB) | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/AirCopBench：多无人机协作具身感知与推理基准\|已读]] | 2–6 架无人机在退化感知与遮挡条件下的 4W（What/Where/When/Who）协作感知与决策基准（14,610 题） |
| 8 | **AirGroundBench** | arXiv:2606 | VQA · 多机空地 | 基准 | 暂未开源（原文样例） | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/AirGroundBench：异构空地多视角具身协作空间智能基准\|已读]] | 11 场景 62k 空地异构 UAV-UGV 离线 VQA 叠加 115 回合在线双视角闭环 VLN 的跨形态评测基准 |
| 9 | **AeroGround** | arXiv:2608 | VQA · 多机空地 | 基准 | 数据集开源 (1.20 GB) | 待读 | 面向无人机高空俯视与地面第一视角巨大视差鸿沟的 3 层级 11 类空地协同推理基准（2,250 QA） |
| 10 | **SpatialUAV** | arXiv:2606 | VQA · 多机空地 | 基准 | 完全开源 (24.6 GB) | 待读 | 真实低空航拍+空空/空地协作与运动基准（4,331 题），要求输出 2D 框/角度距离/时钟方位等 9 种结构化格式 |
| 11 | **MaRiO** | **NeurIPS 2026 E&D** | VQA · 多机空地 | 基准 | 完全开源 (9.82 GB) | 待读 | 刻意不提供共享相机外参的 2–3 智能体共享观测协作空间推理基准（3,255 精编 MCQ，覆盖 23 模型） |
| 12 | **Seeing Together (EgoTeam)** | arXiv:2605 | VQA · 多机空地 | 基准+方法 | 完全开源 (142.8 GB) | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/Seeing Together：多机器人协作第一视角空间推理\|已读]] | 2–4 台移动机器人同步第一视角视频推理基准（114k 仿真 + 2,326 真机四足 Go2）与 SP-CoR 物理蒸馏方法 |
| 13 | **MA-EgoQA** | arXiv:2603 | VQA · 多机空地 | 基准+方法 | 标注开源 (38.8 MB) | [[高相关/二、基准/1. 多主体、多视角与协作空间理解/MA-EgoQA：多具身智能体第一视角视频问答\|已读]] | 6 人 × 7 天 266 小时超长第一视角视频问答基准（1,741 题 5 选 1）与 EgoMAS 跨代理共享记忆检索框架 |
| 14 | **SSMNBench** | **ECCV 2026** | VQA · 单系统标尺 | 基准 | 仓库 404 未公开 | 待读 | 区分单视角充分（SVS）与多视角必需（MVN）的 5 档视角增删扰动基准，揭示加视角反退化指标 $\delta_{\text{dis}}$ |
| 15 | **CrossView** | **ECCV 2026** | VQA · 单系统标尺 | 基准 | 标注开源 (42 MB) | 待读 | 跨自动驾驶/广域安防/第一视角/机器人 4 大领域的 1–16 路同步多相机长视频问答基准（~6,000 题） |
| 16 | **All-Angles Bench** | **AAAI 2026** | VQA · 单系统标尺 | 基准 | 已开源 (15.4 MB+) | 待读 | 90 真实场景 2,132 题无外参真实多机位空间理解与相机位姿排序基准，确立纯多视角几何标尺 |
| 17 | **MuMA-ToM** | **AAAI 2025 Oral** | ToM-QA | 基准（含基线） | 完全开源 (952 MB) | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/MuMA-ToM：多模态多智能体心智理论基准\|已读]] | 视频+互补文本的多智能体信念/社交目标/二阶目标信念基准（900 测试题）及 LIMP 逆向规划框架 |
| 18 | **SoMi-ToM** | **NeurIPS 2025** | ToM-QA | 基准 | 完全开源 (812 MB) | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/SoMi-ToM：具身社交互动中的多视角心智理论基准\|已读]] | Minecraft 3 智能体协作/隐蔽阻挠（Hinder）双轨评测：第一人称实时状态推断 vs 第三人称全局视频 ToM |
| 19 | **SpatialToM** | arXiv:2611 | ToM-QA | 基准 | 暂未开源（Coming soon） | 待读 | VirtualHome 3D 1,172 题 L0 感知 / L1 认知 / L2 行动三层级空间 ToM 基准，量化纯视觉与 Oracle 物理真值 26% 鸿沟 |
| 20 | **ToM-SSI** | **EMNLP 2025** | ToM-QA | 基准 | 高校 GitLab 暂超时 | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/ToM-SSI：情境化社交互动中的心智理论评测基准\|已读]] | 最多 4 智能体 2D 网格图 vs 纯文本 ASCII 对照社交互动基准，提出 P∩B∩I 三联因果一致性指标 |
| 21 | **Beyond the Cartesian Illusion** | arXiv:2605 | ToM-QA | 方法与诊断基准 | 暂未开源（含完整 Prompt） | [[高相关/二、基准/2. 他者视角、信息状态与意图推理/Beyond the Cartesian Illusion：感知瓶颈下的两阶段多模态心智理论基准\|已读]] | 依托 SAVVY 音视频构建二阶空间 ToM，提出视锥门控两阶段 Observe-to-Believe 解耦感知与推理 |
| 22 | **Thinking with Spatial-Social Code (SSC)** | arXiv:2611 | ToM-QA | 方法与系统 | 完全开源 (251 MB) | 待读 | 将物理世界（Spatial Code）与个体私有信念（Social Code）拆为双库可执行代码并用 `evidence_id` 强绑定，横跨 5 基准评测 |
