# 多智能体具身问答研究（`main` 分支 · QA 专用）

本仓库 `main` 分支专门维护 **「多智能体协作 × 具身问答（EQA / VQA / ToM-QA）」** 方向的研究资料、基准汇总交互可视化、精简 SOTA 报告与核心论文原文 PDF。

> **分支分工说明**：
> - **`main` 分支（当前分支）**：专门负责 **多智能体具身问答（QA）** 全部资料（见 [`qa/`](qa/README.md)）。
> - **[`wzr` 分支](https://github.com/Leo-iaa/embodied-intelligence/tree/wzr)**：由同学独立维护 **多智能体具身规划（Planning）** 方向资料。

---

## 核心资料导航（`qa/`）

| 模块 | 说明 | 入口 |
| --- | --- | --- |
| **方向摘要与核心基准表** | 重点基准的观测边界、测试划分与原表核心成绩速览 | [qa/README.md](qa/README.md) |
| **22 篇基准汇总交互页（HTML）** | 三大类 Overview、22 篇分类思维导图及 22 个独立样本交互页（离线含配图） | `qa/数据集可视化/index.html` |
| **SOTA 调研汇总报告（精简版 HTML）** | 单页离线报告：任务分类、方法路线、18 基准总表、18 张 SOTA 三线表与 26 份外部工作时间线 | `qa/EQA_VQA_Benchmark_SOTA_Report.html` |
| **核心论文原文（PDF）** | 覆盖核心 22 篇与 SOTA 18 基准的论文原文 PDF（按四大类分目录存放） | [qa/论文原文/](qa/论文原文/README.md) |
| **基准与刷榜原始文字记录** | 18 基准筛选口径、原文表号与 26 份外部后续论文文字档案 | [qa/EQA_VQA_基准与刷榜论文记录.md](qa/EQA_VQA_基准与刷榜论文记录.md) |
| **核心 22 篇研究全景总览** | 三大范式分类定义、思维导图与 22 篇论文总览表 | [qa/多主体具身问答_核心22篇Overview.md](qa/多主体具身问答_核心22篇Overview.md) |

---

## 离线 HTML 报告与在线浏览方式

所有 HTML 页面均**零外部 CDN 依赖**、配图本地化，支持离线直接打开或部署至 GitHub Pages：

1. **本地直接双击打开**：打开 `qa/数据集可视化/index.html` 或 `qa/EQA_VQA_Benchmark_SOTA_Report.html` 即可浏览。
2. **本地静态服务打开**（推荐，跨页跳转最顺畅）：
   ```bash
   python3 -m http.server 8000
   ```
   浏览器访问 `http://127.0.0.1:8000/qa/数据集可视化/index.html` 或 `http://127.0.0.1:8000/qa/EQA_VQA_Benchmark_SOTA_Report.html`。
3. **GitHub Pages 在线浏览**（仓库 `Settings → Pages` 设为 `main` / `/(root)`）：
   - 22 篇基准汇总交互页：`https://leo-iaa.github.io/embodied-intelligence/qa/数据集可视化/index.html`
   - SOTA 调研汇总报告（精简版）：`https://leo-iaa.github.io/embodied-intelligence/qa/EQA_VQA_Benchmark_SOTA_Report.html`

> 大规模原始数据集与模型权重保留在本地，不纳入 Git 追踪。
