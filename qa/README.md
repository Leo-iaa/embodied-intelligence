# 多智能体具身问答

本目录的 22 篇全景库覆盖**多智能体 EQA（4）、多视角/多机 VQA（12）与具身多主体 ToM-QA（6）**；本周 SOTA 筛选与复现优先聚焦主动探索/资源受限 EQA、隔离视野对话和多机协同 VQA（单系统多视角基准单列为几何与时序标尺，暂不纳入 ToM-QA 复现追踪）。

每个基准先说明各主体能看到什么、可以交换什么、谁提交最终答案，再记录已核实的原表实验成绩（完整 18 组 84 表与协议边界见 [EQA_VQA_基准与刷榜论文记录.md](EQA_VQA_基准与刷榜论文记录.md)）。

| 基准与版本 | 独立推理主体 | 观测与通信 | 测试划分 | 指标与成绩 | 原文表号与链接 |
| --- | --- | --- | --- | --- | --- |
| **AirCopBench**（AAAI 2026） | 1 大脑集中 | 2–6 架 UAV 同步 RGB（含退化感知），无显式机间通信，无外参/深度 | 公开 JSON 实读 train 12,707 / test 1,025（原文报 14,610 题） | Avg. Acc：Qwen2.5-VL-7B SFT **74.30%**；零样本最优 Ovis2-16B **59.17%**（Human 78.25%） | [Tab. 2](https://arxiv.org/html/2511.11025v2#S2.T2) · [仓库](https://github.com/zhajirong/AirCopBench) |
| **Seeing Together / CoopSR**（NeurIPS 2026 主会） | 主表 1 大脑集中；附录 N 独立去中心化 | 2–4 台移动机器人同步第一视角视频；测试期无位姿；去中心化按投票/结构化报告汇合 | 114,227 仿真（Habitat 119/12/23、iGibson 8/2/4 场景隔离）+ 2,326 真机 | Avg. Acc：SG-CoR **70.55% / 70.82%**（Habitat / iGibson）；去中心化 N=4 结构化报告 **42.67%** | [Tab. 2](https://arxiv.org/html/2605.18431v3#S5.T2) / [Tab. 9](https://arxiv.org/html/2605.18431v3#A1.T9) · [仓库](https://github.com/KPeng9510/seeing-together) |
| **MaRiO**（NeurIPS 2026 E&D） | 1 大脑集中 | 2–3 主体独立视角 RGB（刻意无共享外参/深度），无强制语言通信 | 3,255 题四选一全量零样本（无训练集） | Overall / Avg.：Gemini-2.5-Pro **55.7% / 56.7%**（分层 97 题 Human 73.2%） | [Tab. 2](https://arxiv.org/html/2611.10344v1#S3.T2) · [仓库](https://github.com/devvansh1997/MaRIO-Benchmark) |
| **CommCP / MM-EQA**（ICRA 2026） | N 独立大脑（2 机为主，含 3 机扩展） | 局部 RGB-D + 位姿在线探索 HM3D，保形预测筛选相关物体并共享答案 | 论文报 70 场景 420 题；公开 `questions_50.csv` 实读 50 场景 300 题 | 固定点读数：CommCP **SR 0.68 @ NTC 0.4**（对比 MMFBE SR 0.65 @ NTC 0.8） | [Fig. 3(a)](https://arxiv.org/html/2602.06038v1#S4.F3) · [仓库](https://github.com/tasl-lab/CommCP) |
| **OpenMAMS / LAQA**（IEEE TCOM 2026） | N 无人机端 + 1 地面 RAG 端 | 多机局部图像与轨迹形成候选记忆，地面站按信道与 GAE/MemCen 分配功率回传 | CARLA Town04 / Town05 + 实采 PMAS 三机 20 题回放（PMAS 开源，未含优化源码） | QA Acc：MemCen **92.4% / 84.0% / 88.50%**（Town04 / Town05 / PMAS） | [Tab. III/V/VII](https://arxiv.org/html/2609.35431v2#S5.T3) · [仓库](https://github.com/SIAT-INVS/OpenMAMS) |
| **CoSMIC**（arXiv 2026 · 候补） | 2 独立大脑（视野隔离） | Answerer 与 Helper 各看 1 张私有 RGB，最多 10 轮纯自然语言对话，Answerer 单独作答 | 899 室内场景、5 类任务 × 250 = 1,250 题（无训练集） | Acc：Gemini-3-Pro-Thinking **71.64%**（250 题子集 Human 95.22%） | [论文](https://arxiv.org/abs/2603.27183) · [仓库](https://github.com/ankursikarwar/Cosmic) |
| **All-Angles Bench**（AAAI 2026 · 几何标尺） | 1 大脑集中 | 90 真实场景同步多机位 RGB，刻意不给相机位姿 | 全卷 2,132 题（EgoHumans 170 含图，Ego-Exo4D 1,962 需另配源图） | 全卷官方 Qwen2.5-VL-72B **55.7%**（21 篇后续，详见 SOTA 记录） | [论文](https://arxiv.org/abs/2504.15280) · [仓库](https://github.com/Chenyu-Wang567/All-Angles-Bench) |

## 已整理材料

- **SOTA 调研汇总（精简版离线 HTML）**：`EQA_VQA_Benchmark_SOTA_Report.html`（单页汇总分类、方法路线、18 基准总表、18 张 SOTA 三线表与 26 份外部后续工作）
- **SOTA 完整底档版（84 表离线 HTML）**：`EQA_VQA_Benchmark_SOTA_Report_Full.html`（含 84 张原始子表、样例图解与源码核查档案）
- **基准与刷榜论文记录**：[EQA_VQA_基准与刷榜论文记录.md](EQA_VQA_基准与刷榜论文记录.md)
- **核心 22 篇数据集交互可视化（离线 HTML）**：`数据集可视化/index.html`（覆盖 EQA / VQA / ToM-QA 共 22 篇交互页与本地 `assets/` 配图，本地双击或 `python3 -m http.server` 打开）
- **核心 22 篇总览**：[多主体具身问答_核心22篇Overview.md](多主体具身问答_核心22篇Overview.md)
- **三篇代表作组会深度汇报讲稿**：[三篇代表论文组会深度汇报讲稿_CommCP_MaRiO_MuMA-ToM.md](三篇代表论文组会深度汇报讲稿_CommCP_MaRiO_MuMA-ToM.md)（CommCP / MaRiO / MuMA-ToM）
- **核心论文深度精读笔记（8 篇含配图）**：[深度精读笔记/README.md](深度精读笔记/README.md)

[返回仓库首页](../README.md)
