# 多智能体具身问答研究（`main` 分支 · QA 专用）

本仓库 `main` 分支专门维护 **「多智能体协作 × 具身问答（EQA / VQA / ToM-QA）」** 方向的研究资料、基准筛选、SOTA 追踪、数据集交互可视化与深度精读笔记。

> **分支分工说明**：
> - **`main` 分支（当前分支）**：专门负责 **多智能体具身问答（QA）** 全部资料（见 [`qa/`](qa/README.md)）。
> - **[`wzr` 分支](https://github.com/Leo-iaa/embodied-intelligence/tree/wzr)**：由同学独立维护 **多智能体具身规划（Planning）** 方向资料。

---

## 核心研究内容与资料导航（`qa/`）

研究聚焦于多智能体在各自受限视角或通信约束下，如何通过主动探索、语言/记忆通信、跨视角几何对齐与心智推理给出准确答案。

| 模块 | 说明 | 入口 |
| --- | --- | --- |
| **方向摘要与核心基准表** | 7 大重点基准的观测边界、测试划分与原表核心成绩速览 | [qa/README.md](qa/README.md) |
| **SOTA 调研汇总（精简版 HTML）** | 单页离线报告：任务分类、方法路线、18 基准总表、18 张三线表与 26 份外部工作时间线 | `qa/EQA_VQA_Benchmark_SOTA_Report.html` |
| **SOTA 完整底档版（84 表 HTML）** | 保留全量 18 基准 × 84 张原始子表、样例图解与源码核查档案 | `qa/EQA_VQA_Benchmark_SOTA_Report_Full.html` |
| **基准与刷榜原始文字记录** | 18 基准筛选口径、原文表号与 26 份外部后续论文文字档案 | [qa/EQA_VQA_基准与刷榜论文记录.md](qa/EQA_VQA_基准与刷榜论文记录.md) |
| **22 篇数据集交互可视化（HTML）** | 覆盖 EQA（4）/ VQA（12）/ ToM-QA（6）的离线全景页与 22 个单篇样本交互页 | `qa/数据集可视化/index.html` |
| **核心 22 篇研究全景总览** | 三大范式分类定义、思维导图与 22 篇论文总览表 | [qa/多主体具身问答_核心22篇Overview.md](qa/多主体具身问答_核心22篇Overview.md) |
| **三篇代表作组会汇报讲稿** | CommCP（EQA）/ MaRiO（VQA）/ MuMA-ToM（ToM-QA）深度汇报逐字稿 | [qa/三篇代表论文组会深度汇报讲稿_CommCP_MaRiO_MuMA-ToM.md](qa/三篇代表论文组会深度汇报讲稿_CommCP_MaRiO_MuMA-ToM.md) |
| **核心论文深度精读笔记（8 篇）** | AirCopBench、Seeing Together、AirGroundBench、MA-EgoQA 及 4 篇 ToM-QA 精读与配图 | [qa/深度精读笔记/README.md](qa/深度精读笔记/README.md) |

---

## 离线 HTML 报告与在线浏览方式

所有 HTML 页面均**零外部 CDN 依赖**、全部配图本地化，支持直接离线打开或部署至 GitHub Pages：

1. **本地直接双击打开**：打开 `qa/EQA_VQA_Benchmark_SOTA_Report.html` 或 `qa/数据集可视化/index.html` 即可浏览。
2. **本地静态服务打开**（推荐，跨页跳转最顺畅）：
   ```bash
   python3 -m http.server 8000
   ```
   浏览器访问 `http://127.0.0.1:8000/qa/EQA_VQA_Benchmark_SOTA_Report.html` 或 `http://127.0.0.1:8000/qa/数据集可视化/index.html`。
3. **GitHub Pages 在线浏览**（仓库 `Settings → Pages` 设为 `main` / `/(root)`）：
   - SOTA 调研汇总（精简版）：`https://leo-iaa.github.io/embodied-intelligence/qa/EQA_VQA_Benchmark_SOTA_Report.html`
   - SOTA 完整底档版（84 表）：`https://leo-iaa.github.io/embodied-intelligence/qa/EQA_VQA_Benchmark_SOTA_Report_Full.html`
   - 22 篇数据集可视化总览：`https://leo-iaa.github.io/embodied-intelligence/qa/数据集可视化/index.html`

> 原始论文 PDF、大规模数据集与模型权重均保留在本地，不纳入 Git 追踪。
