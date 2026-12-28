# 多智能体具身智能研究

我们从问答和规划两个方向研究多智能体如何利用各自的观测、交换信息并协作完成任务。

| 方向 | 核心问题 | 研究记录 |
| --- | --- | --- |
| 多智能体问答 | 各主体看到了什么？如何共享证据并给出正确答案？ | [qa](qa/README.md) |
| 多智能体规划 | 各主体如何分工、协调行动并共同达成目标？ | [planning](planning/README.md) |

## 本周任务

两个方向分别筛选可复现的基准，追踪实际报告成绩的后续论文，整理带出处的三线表和离线 HTML 报告。

- 先检查数据、评测代码和训练集的可用性，再核对录用信息。
- 区分多主体采集、单模型集中推理与多个智能体独立决策。
- 记录原文表号、测试划分、输入条件和指标。协议发生变化时单独列结果。

## 协作方式

各自在对应目录维护材料，可用 `qa/主题` 和 `planning/主题` 命名分支。跨方向的讨论放在 Issues，合并前在 Pull Request 中附上证据链接和待确认的问题。

数据集、模型权重和论文原文保留在各自本地，仓库记录来源与复现步骤。

## 离线 HTML 报告与可视化浏览

### 多智能体具身问答（`qa/`）
- **22 篇 EQA / VQA / ToM-QA 数据集交互可视化**：`qa/数据集可视化/index.html`（含 22 个独立交互页与离线抽样图，零外部 CDN 依赖）
- **基准筛选与 SOTA 追踪报告**：`qa/EQA_VQA_Benchmark_SOTA_Report.html`（配套记录见 [EQA_VQA_基准与刷榜论文记录.md](qa/EQA_VQA_基准与刷榜论文记录.md)）
- **核心 22 篇总览**：[多主体具身问答_核心22篇Overview.md](qa/多主体具身问答_核心22篇Overview.md)

**本地打开方式**：
1. 直接双击 `qa/数据集可视化/index.html` 或 `qa/EQA_VQA_Benchmark_SOTA_Report.html` 即可离线浏览；
2. 或在仓库根目录启动本地静态服务后浏览器访问 `http://127.0.0.1:8000/qa/`：
   ```bash
   python3 -m http.server 8000
   ```

**GitHub Pages 浏览方式**：在仓库 `Settings → Pages` 将 Source 设为 `Deploy from a branch`（`main` / `/(root)`），部署完成后访问 `https://<owner>.github.io/<repo>/qa/数据集可视化/index.html` 即可在线浏览。
