# 多智能体 EQA 与多视角 VQA 基准及后续论文记录

**核查日 2026-12-25（北京时间）**　·　[离线 HTML 三线表](<EQA_VQA_Benchmark_SOTA_Report.html>)　·　[筛选表](#screen) / [待开放](#hold) / [拟补库](#queue) / [反查范围](#find) / [时间线](#chron) / [原表读数](#detail) / [实验建议](#exp)

> 先用 Seeing Together 的去中心化对照检验通信，再用 AirCopBench 做可训练的多机融合实验。主动探索选 CommCP，但须锁定公开题库。MaRiO 用于检验无外参条件下的空间推理。
>
> 书库清点来自 NeoRead 的只读 CLI。状态页显示 348 份文档，papers 全量列表 346 项。对照核心 22 篇、标题及 arXiv 编号，复核范围内 16 篇均已入库。全程未导入、重分类或下载库外论文 PDF。

## 阅读结论

- **10 个主读基准**分为五个正式发表的多主体任务与五个正式发表的集中式标尺。另记五个预印本候补与三个扩展标尺，其中 EgoExoBench 受授权限制。共 18 组、84 张表、686 行文献数据。
- **26 份后续工作，27 条基准关联**。按主要用途分为方法 14 篇、技术报告 7 篇、诊断实验 3 篇、模型卡 1 份、迁移评测 1 篇。AirGroundBench v2 对两个外部基准报分，两次关联只计一篇。
- **严格同协议的外部刷新未核实**。有分数不代表沿用同一测试集。以原论文和官方榜的分协议最优为参考，无法横排时保留读数、分项或同文配对。
- **状态变化**。Seeing Together 已进入 NeurIPS 2026 主会。AirGroundBench v2 已公开题库与评测。OpenMAMS 仅开放部分链路。SSMNBench 仍未核到公开包。

<a id="screen"></a>

## 1　推荐 Benchmark 筛选表

A 优先复现，B 有条件复现，C 仅作预印本候补。Ⅱ 是独立的单系统标尺。★ 为主读，＋ 为库外新基准。训练列只认有明确监督划分的数据。

### 第一梯队 · 多主体、多机与空地协同

| 基准 | 载体 | 范式与运行时 | 开源实测与入口 | 训练集 | 等级与理由 |
| --- | --- | --- | --- | --- | --- |
| ★ [1 AirCopBench](#b1) | AAAI 2026 | VQA · 1 大脑集中 | 🔓 完全开源<br>四组 train / test JSON 实读 12,707 / 1,025 条，共 13,732 条。论文称 14,610 题。仓库 2026-06-03 说明修订过数据，缺口成因待核。<br>[论文](<https://arxiv.org/abs/2511.11025>) · [项目](<https://embodiedcity.github.io/AirCopBench/>) · [仓库](<https://github.com/zhajirong/AirCopBench>) · [数据](<https://huggingface.co/datasets/EasonFan/AirCopBench>) · [出版记录](<https://api.openalex.org/works/W7138360249>) | ✅ 训练集开源 | A · 多机<br>训练、评测和真机对照均有入口，适合先建立可训练基线。 |
| ★ [2 Seeing Together / CoopSR](#b2) | NeurIPS 2026 主会 | VQA · 集中 / N 独立 | 🔓 完全开源 · 仿真<br>核到 qa_json.zip 内 6 份仿真 QA 与 realset.json，sim_videos.zip 有 MP4，finetune_coopsr.py 有场景划分。实机视频另走网盘，未核全包。<br>[论文](<https://arxiv.org/abs/2605.18431>) · [仓库](<https://github.com/KPeng9510/seeing-together>) · [数据](<https://huggingface.co/datasets/KPeng9510/EgoTeam>) · [OpenReview](<https://api2.openreview.net/notes/search?term=%22Seeing%20Together%3A%20Multi-Robot%20Cooperative%20Egocentric%20Spatial%20Reasoning%20with%20Multimodal%20Large%20Language%20Models%22&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/154994>) · [实机图 3](<https://arxiv.org/html/2605.18431v3/Qualitative.png>) | ✅ 训练集开源 | A · 多机<br>既有可训练数据，也有去中心化对照，最方便检验多脑通信的收益。 |
| ★ [3 MaRiO](#b3) | NeurIPS 2026 E&D | VQA · 1 大脑集中 | 🔓 完全开源<br>HF 有 22 个 test Parquet 分片，抽读首片 PAR1 文件头。仓库有转换、标注器及推理脚本。共 3,255 题。<br>[论文](<https://arxiv.org/abs/2611.10344>) · [项目](<https://omarftt.github.io/MaRiO-page/>) · [仓库](<https://github.com/devvansh1997/MaRIO-Benchmark>) · [数据](<https://huggingface.co/datasets/mariobench2026/MaRiO>) · [OpenReview](<https://api2.openreview.net/notes/search?term=%22MaRiO%3A%20Multi-agent%20Collaborative%20Reasoning%20via%20Shared%20Observations%20in%20MLLMs%22&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/139083>) | ❌ 无训练集 | A · 多机<br>适合低成本检验无外参跨主体对齐和遮挡推理。 |
| ★ [4 CommCP / MM-EQA](#b4) | ICRA 2026 | EQA · N 独立大脑 | ⚠️ 标注开源 · 需仿真<br>需另配 Habitat 与 HM3D。questions_50.csv 实读 300 行、50 个 scene × floor 组合，论文写 70 场景 420 题，另有 20 个校准场景。 初始位姿表文件名与默认配置不同，50 组键可匹配。<br>[论文](<https://arxiv.org/abs/2602.06038>) · [项目](<https://comm-cp.github.io>) · [仓库](<https://github.com/tasl-lab/CommCP>) · [题库 CSV](<https://raw.githubusercontent.com/tasl-lab/CommCP/main/data_explore/questions_50.csv>) · [出版记录](<https://api.openalex.org/works/W7128041204>) · [曲线图 3](<https://arxiv.org/html/2602.06038v1/Fig3.png>) · [问答源码](<https://raw.githubusercontent.com/tasl-lab/CommCP/HEAD/explore_gym/lm_agent.py>) | ❌ 无训练集 | B · 闭环<br>最贴近主动多脑 EQA，正式复现前要补齐题库与校准清单。 |
| ★ [5 OpenMAMS / LAQA](#b5) | IEEE TCOM 2026 已接收 | EQA · N 端 + 1 地面端 | ⚠️ 部分开源 · PMAS<br>仓库有 PMAS 三机记忆库、20 题、地图、检索与 QA。README 明示未含记忆估值、GAE 和 MemCen 优化实现。CARLA 另配。<br>[论文](<https://arxiv.org/abs/2609.35431>) · [项目](<https://siat-invs.github.io/OpenMAMS-project/>) · [仓库](<https://github.com/SIAT-INVS/OpenMAMS>) · [PMAS](<https://raw.githubusercontent.com/SIAT-INVS/OpenMAMS/main/dataset/PMAS/README.md>) · [出版记录](<https://api.openalex.org/works/W7214702416>) | ❌ 无公开训练划分 | B · 系统<br>适合带宽受限的资源分配研究。现成软件无法一键重现核心方法。 |
| [6 CoSMIC](#b6) | arXiv 2026 · TMLR 在审 | VQA · 2 独立大脑 | 🔓 完全开源<br>五个任务目录均有 JSON 与 test Parquet。899 个房间场景、1,250 题。仓库含双主体及单模型脚本，下载脚本要求 HF token。<br>[论文](<https://arxiv.org/abs/2603.27183>) · [仓库](<https://github.com/ankursikarwar/Cosmic>) · [数据](<https://huggingface.co/datasets/mair-lab/Cosmic>) · [审稿状态](<https://api2.openreview.net/notes/search?term=%22Communicating%20about%20Space%3A%20Language-Mediated%20Spatial%20Integration%20Across%20Partial%20Views%22&limit=10>) · [原图 5a](<https://arxiv.org/html/2603.27183v2/img/bootstrap_confidence_intervals_barplot_finall.png>) · [原图 5b](<https://arxiv.org/html/2603.27183v2/img/bootstrap_ci_human_subset_barplot_with_avg_finall.png>) | ❌ 无训练集 | C · 对话<br>纯语言通信的首选候补。OpenReview 标记在审，不作已录用处理。 |
| [7 AirGroundBench](#b7) | arXiv 2026 · v2 | VQA · 1 大脑集中 | 🔓 完全开源 · VQA 题库与评测<br>12 月 23 日 v2 改题名。仓库 manual / llm / rule_based 分别实读 1,723 / 126 / 44,251 题，共 46,100。图像另在 HF。未见论文场景划分清单。<br>[论文](<https://arxiv.org/abs/2606.28049>) · [仓库](<https://github.com/Eighteen-S/AirGroundBench>) · [数据](<https://huggingface.co/datasets/AirGroundBench/AirGroundBench>) · [评测说明](<https://raw.githubusercontent.com/Eighteen-S/AirGroundBench/main/docs/evaluation.md>) | ⚠️ 训练划分未核 | C · 空地<br>已从未开放升级为可评测候补。旧版约 62k 的数字停用。 |
| [8 SpatialUAV](#b8) | arXiv 2026 · v2 | VQA · 1 大脑集中 | 🔓 完全开源<br>HF 已重定向到 iLearn-Lab。分卷首段可读，有推理与评分脚本。4,331 题，13 项用规则，运动项另评。<br>[论文](<https://arxiv.org/abs/2606.27876>) · [仓库](<https://github.com/Hyu-Zhang/SpatialUAV>) · [数据](<https://huggingface.co/datasets/iLearn-Lab/SpatialUAV>) | ❌ 无训练集 | C · 空地<br>可分析模型能否从识别协作机会进步到相机变换和跨视图匹配。 |
| [9 AeroGround](#b9) | arXiv 2026 | VQA · 1 大脑集中 | ⚠️ 图像与标注开源<br>HF 有图片、题目、SCHEMA 和 REFERENCE_PROTOCOL。数据卡明确排除 9,475 条训练样本。预测与 API 评测脚本未随包。<br>[论文](<https://arxiv.org/abs/2608.14721>) · [数据](<https://huggingface.co/datasets/ysh12321/AeroGround_v1>) | ⚠️ 训练集未发布 | C · 空地<br>用作异构视角泛化验证，暂不承诺复现 LoRA。 |
| [10 MA-EgoQA](#b10) | arXiv 2026 · ARR 投稿 | VQA · 多源记忆 + 集中回答 | ⚠️ 标注开源<br>实读 1,741 题与记忆文件，另需 EgoLife 视频复跑原始视觉链。仅保留 SI 376、TC 484、TR 287、EI 359 题，合计 1,506。<br>[论文](<https://arxiv.org/abs/2603.09827>) · [项目](<https://ma-egoqa.github.io>) · [仓库](<https://github.com/KangsanKim07/MA-EgoQA>) · [数据](<https://huggingface.co/datasets/KangsanKim71/MA-EgoQA>) · [ARR 投稿](<https://api2.openreview.net/notes/search?term=%22MA-EgoQA%3A%20Question%20Answering%20over%20Egocentric%20Videos%20from%20Multiple%20Embodied%20Agents%22&limit=10>) | ❌ 无训练集 | C · 多流<br>只作长程检索候补。原论文总分包含被排除的 235 道心智题。 |

### 第二梯队 · 单系统多视角标尺

| 基准 | 载体 | 范式与运行时 | 开源实测与入口 | 训练集 | 等级与理由 |
| --- | --- | --- | --- | --- | --- |
| ★ [11 All-Angles Bench](#b11) | AAAI 2026 | VQA · 1 大脑集中 | ⚠️ 标注开源<br>实读 data.json 2,132 题。EgoHumans 170 题有配图，Ego-Exo4D 1,962 题需自行获取底层素材并处理。仓库有 VLMEvalKit。<br>[论文](<https://arxiv.org/abs/2504.15280>) · [项目](<https://danielchyeh.github.io/All-Angles-Bench/>) · [仓库](<https://github.com/Chenyu-Wang567/All-Angles-Bench>) · [数据](<https://huggingface.co/datasets/ch-chenyu/All-Angles-Bench>) · [出版记录](<https://api.openalex.org/works/W7138285799>) | ❌ 无训练集 | Ⅱ · 几何标尺<br>后续方法多，可检验多机方案是否真的改善相机位姿和相对方向。 |
| ★ [12 CrossView](#b12) | ECCV 2026 | VQA · 1 大脑集中 | ⚠️ 标注开源<br>HF 有四域 QA JSON，仓库提供构建与评测。须另配四域视频、访问许可与相应推理服务。<br>[论文](<https://arxiv.org/abs/2608.15539>) · [项目](<https://utaustin-swarmlab.github.io/CrossView>) · [仓库](<https://github.com/UTAustin-SwarmLab/CrossView>) · [数据](<https://huggingface.co/datasets/SWARM-Lab/CrossView>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/5961>) · [出版记录](<https://api.openalex.org/works/W7203668984>) | ❌ 无训练集 | Ⅱ · 视频标尺<br>跨相机同步与事件排序的次级对照。只引用联合 VQA，排除单车检测和操作控制。 |
| ★ ＋ [13 MVVBench](#b13) | NeurIPS 2026 E&D | VQA · 1 大脑集中 | ⚠️ 标注开源<br>HF 实读 608 个 sample、1,323 题，其中双视角 1,254 题。仅有题库、prepare_videos.py 与 video_mapping.csv 等，另配 Ego-Exo4D、MMPTRACK、Panoptic。<br>[论文](<https://arxiv.org/abs/2609.30952>) · [标注及脚本](<https://huggingface.co/datasets/everex/MVVBench>) · [OpenReview](<https://api2.openreview.net/notes/search?term=MVVBench&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/139519>) · [题库 JSON](<https://huggingface.co/datasets/everex/MVVBench/resolve/main/all_questions.json>) · [原表文本](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | ⚠️ 双视角 954 题训练子集未单列 | Ⅱ · 视频标尺<br>比普通多机位题更适合检验单视角捷径。尚未核实独立完整评分器。 |
| ★ ＋ [14 X-Stream](#b14) | ECCV 2026 | VQA · 1 大脑集中 | 🔓 完全开源<br>HF 的 eval_relative.json 按行实读 628 组、4,222 个 verified_responses，论文报 451 takes、4,220 题。训练 JSON 及视频压缩分卷抽读 HTTP 206，仓库有在线推理与评分。<br>[论文](<https://arxiv.org/abs/2606.02482>) · [项目](<https://peiwensun2000.github.io/xstream/>) · [仓库](<https://github.com/PeiwenSun2000/X-Stream>) · [数据](<https://huggingface.co/datasets/spw2000/X-stream>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/3686>) | ✅ 训练集开源 | Ⅱ · 在线多流<br>可训练的在线多视频对照。题目含多屏与音频，只有部分检验跨相机几何。 |
| ★ ＋ [15 CVBench · 跨视角人物](#b15) | CVPR 2026 | VQA · 1 大脑集中 | ⚠️ 标注开源<br>GitHub 公开两份 JSON，空间 1,508 题，时序 1,492 题。HF 媒体需同意条款，匿名图片请求 401。1,686 题用到 Ego-Exo4D，另需授权下载与抽帧。<br>[项目](<https://gtc-gh.github.io/CVBench/>) · [仓库](<https://github.com/gtc-gh/CVBench>) · [数据](<https://huggingface.co/datasets/gtc-hf/CVBench>) · [会场 / 论文集](<https://cvpr.thecvf.com/virtual/2026/poster/40155>) · [空间标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_spatial.json>) · [时序标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_temporal.json>) | ❌ 无训练集 | Ⅱ · 同步多机位<br>四路同步几何与人物遮挡对照。所有题都以跨视角证据为设计目标。 |
| [16 EgoExoBench](#b16) | NeurIPS 2025 D&B | VQA · 1 大脑集中 | ⚠️ 数据需授权<br>GitHub 有 VLMEvalKit 适配，HF 列出 TSV、3 个抽帧与 12 个视频分卷。匿名实测标注、视频与帧均为 401，须登录并接受数据条件。正文报 7,330 题。<br>[论文](<https://arxiv.org/abs/2507.18342>) · [仓库](<https://github.com/ayiyayi/EgoExoBench>) · [数据](<https://huggingface.co/datasets/Heleun/EgoExoBench_MCQ>) · [会场 / 论文集](<https://proceedings.neurips.cc/paper_files/paper/2025/hash/a974bceb4d1af7d46673d1876482bd4f-Abstract-Datasets_and_Benchmarks_Track.html>) | ❌ 无公开训练划分 | Ⅱ · 须授权<br>有条件保留为时序标尺。原始视频源来自六个数据集，下载前先核准使用条件。 |
| [17 CVSBench · 视点定位](#b17) | ECCV 2026 | VQA · 1 大脑集中 | 🔓 完全开源 · 定位题<br>官方仓库含评分脚本，HF 图像可抽读。arrow_select 和 arrow_street 的 train / test 文件分别实读 1,441 / 1,102 与 963 / 673 行，行数不等于展开后的题量。<br>[论文](<https://arxiv.org/abs/2606.22476>) · [项目](<https://earth-insights.github.io/CVSBench/>) · [仓库](<https://github.com/earth-insights/CVSBench>) · [数据](<https://huggingface.co/datasets/zlyzlyzly/CVSBench>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/3401>) | ✅ 训练集开源 | Ⅱ · 极端视角<br>用于空地系统相机朝向诊断。只认可多视图选择题，排除生成、单视图想象与框定位。 |
| [18 CityCube](#b18) | ACL 2026 主会 | VQA · 1 大脑集中 | ⚠️ 图像与标注开源<br>官方 HF 的 SFT JSONL 实读 train 4,494、val 528，共 5,022。数据卡正文为空。项目匿名代码入口返回 401、目录返回 410，完整评分器未核到。<br>[论文](<https://arxiv.org/abs/2601.14339>) · [项目](<https://xhtshr.github.io/CityCube-project/>) · [数据](<https://huggingface.co/datasets/BigBro23/CityCube-Bench>) · [论文集](<https://aclanthology.org/2026.acl-long.416/>) | ✅ 训练集开源 | Ⅱ · 城市场景<br>适合空地方法的跨域视角旋转测试。仅把涉及多视角的能力作几何佐证。 |

### 各协议最高已核读数与后续数量

| 基准 | 可引用的原表读数或分项 | 后续文献 | 协议判断 |
| --- | --- | --- | --- |
| [AirCopBench](#b1) | Qwen2.5-VL-7B SFT 74.30% · 零样本 Ovis2-16B 59.17% | 1 | ACE-Brain-0 使用官方代码与 1,031 题。公开 JSON 少 6 题，题号对应未核。 |
| [CoopSR](#b2) | SG-CoR 70.55% / 70.82% · Habitat / iGibson | 0 | 去中心化 N=4 时，结构化报告 42.67%，置信投票 25.78%。v3 的 SG-CoR 和 README 中的 SP-CoR 按一篇计。 |
| [MaRiO](#b3) | Gemini-2.5-Pro 55.7% Overall · 56.7% Avg. | 0 | 同名游戏或同名模型的 MaRiO 结果均排除。 |
| [CommCP](#b4) | CommCP SR 0.68 @ NTC 0.4 · 固定点 | 0 | 公开题库 300 题中有 2 条真值含额外字符。分数按论文 420 题的明确读数保留，同预算全榜未核实。 |
| [OpenMAMS](#b5) | MemCen 92.4% / 84.0% / 88.50% · Town04 / Town05 / PMAS | 0 | PMAS 存在题的真值全为 YES，需单看定位表现。仿真、实机回放与模型消融分开记录。 |
| [CoSMIC](#b6) | Gemini-3-Pro-Thinking 71.64% | 1 | VDrop 让一个模型同时看两图且只评四项，不能替换对话榜。 |
| [AirGroundBench](#b7) | Qwen3.5-Plus 58.38% · 适配组 4B 61.52% | 0 | HF 默认 train 是媒体索引。三份题库按生成方式区分，不能当作 train / val / test。 |
| [SpatialUAV](#b8) | GPT-5.4 56.7% · 全量 14 项 | 1 | CrossViewReasoner 去掉 GM，重算 13 项等权均值。 |
| [AeroGround](#b9) | Doubao-seed-2.0-pro 54.4% | 0 | 名称相近的航拍定位同名数据集不纳入。 |
| [MA-EgoQA](#b10) | 保留四项分列 · 无可用非心智总分 | 0 | DeLoVi 用作开发与验证来源，未核到独立全测分数。 |
| [All-Angles](#b11) | 官方全卷 Qwen2.5-VL-72B 55.7% · 另测 GT-VLM 57.41% | 21 | 只将可核实的完整题库与同口径答案列为主表候选。 |
| [CrossView](#b12) | 无统一总分 · MEVA 排序 Qwen2.5-7B 83.2% | 0 | CrossViewReasoner 与 CrossView Suite 名称相近，不自动算作该基准评测。 |
| [MVVBench](#b13) | GPT-5-mini 54.20% · 原表基线 | 0 | 论文另用双视角 1,254 题做 954 / 300 留出实验，未核到题号。CrossSwitch 为视频生成，不计入 QA 追榜。 |
| [X-Stream](#b14) | Gemini 3 Pro 49.60 分 · 含时机的 Overall | 0 | 按文件计 3,678 条标 False、536 条 True、8 条空值。原论文全卷得分不能视作纯跨镜头子集分。 |
| [CVBench](#b15) | 原表 Gemini-2.5-Pro 38.6% / 34.9% · 空间 / 时序 | 0 | 12 月 18 日官网新增独立复测。因公开版调整了题目，不能用更新后的 38.5 与原卷 34.9 直接计算提升。 |
| [EgoExoBench](#b16) | Gemini 2.5 Pro 51.7% · 附录 Tab. 4 | 1 | 正文段落写 Qwen2.5-VL-72B 47.0%，表 1 与附录表 4 均为 44.7%，据两表记录。 |
| [CVSBench](#b17) | Qwen3-VL-8B 42.30% 选箭头 · GPT-5-chat 31.70% 选图 | 1 | AirGroundBench 另报 CVS-Bench 单分，未说明是否仅测视向多选题。保留检索记录，不能视作这两个分项的提升。 |
| [CityCube](#b18) | 原卷 Doubao-seed1.6 54.1% · 测试子集 CityBot-8B 61.4% | 1 | 论文把全卷通用模型与测试子集微调行放在同一张表中，本报告拆分。 |

<a id="hold"></a>

## 2　暂不推荐及边界复核

**暂未开源：基于原文样例整理**。下列四项均未核到可公开复现的训练集。故障地址只写仓库名或匿名标识，不生成直达死链。

| 候选 | 载体与形态 | 任务 | 本次实测 | 证据 |
| --- | --- | --- | --- | --- |
| SSMNBench | 作者标注 ECCV 2026，会议同名条目待核 · VQA · 1 大脑集中 | 用视角增减区分单视角充分与多视角必需，11 项共 3,300 题。 | 原文指向 gtc-gh/SSMNBench，仓库和文件树均为 404。作者另一套 CVBench 题数、任务和论文均不同。 | [论文](<https://arxiv.org/abs/2606.25634>) · [作者仓库清单](<https://api.github.com/users/gtc-gh/repos?per_page=100>) |
| SwarmEQA | arXiv 2026 · EQA · 1–6 UAV · 集中策略 | AirSim 户外探索。SurveyCorps 同时生成多机动作和团队停止决策，2,192 题、13,152 回合。 | 公开页面及仓库可读，文件树只有说明和介绍图。题库、仿真配置与评分器暂未核到。 | [论文](<https://arxiv.org/abs/2612.08833>) · [项目](<https://omigeft.github.io/SwarmEQA-Project/>) · [仓库](<https://github.com/ASGO-MM-Lab/SwarmEQA>) |
| Bridging Blind Spots With Words | arXiv 2026 · VQA · N 独立大脑 | 发言者局部观测，在语言预算内向监听者传递证据，监听者单独作答。 | 正文首条脚注声明接收后公开代码和数据划分。未核到可用发布。 | [论文](<https://arxiv.org/abs/2611.29112>) · [原文](<https://arxiv.org/html/2611.29112v1>) |
| Multi-LLM QA / MELE | arXiv 2024 v5 · EQA · N 探索者 + 聚合器 | 分散探索家庭环境，辩论、投票或由中央回答模块 CAM 融合。 | 匿名入口 CAM-embodied-llm-54CE 返回 401，文件树与 README 均为 410。未核到独立公开镜像。 | [论文](<https://arxiv.org/abs/2406.10918>) · [原文 v5](<https://arxiv.org/html/2406.10918v5>) |

### 补搜后没有进入主表的相邻工作

| 名称 | 载体 / 状态 | 取舍 | 来源 |
| --- | --- | --- | --- |
| SEERBench | ECCV 2026 | 代码可读，数据只核到提取页，未取得可检验标注。多视角问答值得复查。 | [会议](<https://eccv.ecva.net/virtual/2026/poster/5109>) · [仓库](<https://github.com/straybird2333/SEERBench>) |
| Send Probabilities, Not Answers | arXiv 2026 | 多相机局部代理共享概率。未核到可独立复现的公开题库与评测器，可作通信思路。 | [论文](<https://arxiv.org/abs/2611.38272>) |
| MMSI-Bench | ICLR 2026 | 库内已有。广义多图理解，保留为几何预检工具，优先选择有同步机位或明确视野隔离的基准。 | [论文](<https://arxiv.org/abs/2505.23764>) · [会议](<https://iclr.cc/virtual/2026/poster/10008161>) · [仓库](<https://github.com/InternRobotics/MMSI-Bench>) |
| EgoExoMem | arXiv 2026 | 同步主客视角记忆问答，尚未核到满足本次主推条件的录用与可复现组合。 | [论文](<https://arxiv.org/abs/2605.18734>) |
| CrossView Suite | arXiv 2026 | 同名独立任务。不能把它的 CrossViewer 结果计入 ECCV CrossView。 | [论文](<https://arxiv.org/abs/2605.18621>) · [仓库](<https://github.com/Thinkirin/Crossview-Suite>) |
| ConEQsA / Embodied4C | 相邻任务 | 前者的并发单位是问题，后者比较平台与传感器。未证实为多独立智能体共同答一道题。 | [ConEQsA](<https://arxiv.org/abs/2509.11663>) · [Embodied4C](<https://arxiv.org/abs/2512.18028>) |
| MECoBench / CRAFT | 相邻任务 | 以协作完成任务、构建等为核心，未将其任务成功率当作问答准确率。 | [MECoBench](<https://arxiv.org/abs/2606.31966>) · [CRAFT](<https://arxiv.org/abs/2603.25268>) |
| CoVLM-Bench | 相邻任务 | 协作驾驶问答与规划，遵循工作区排除驾驶 V2X 的范围。 | [论文](<https://arxiv.org/abs/2609.35823>) |

<a id="queue"></a>

## 3　NeoRead 拟补库清单 · 待确认

以下按论文名、别名及 arXiv 号与 papers 列表交叉核对。前 3 项是新基准，后续为建议优先精读的方法。目录按 CCF 2022 年版会议或期刊列示，E&D / D&B 只说明母会议等级。尚未取得正式录用证据的投稿不计等级。

| 简称与题名 | 载体 | CCF | 可用性与匹配 | 入口 |
| --- | --- | --- | --- | --- |
| MVVBench<br>MVVBench: Benchmarking 4D Reasoning in Vision-Language Models | NeurIPS 2026 E&D | A（按会议） | ⚠️ 标注开源。视频标尺，用于排除单帧捷径 | [论文](<https://arxiv.org/abs/2609.30952>) · [标注及脚本](<https://huggingface.co/datasets/everex/MVVBench>) · [OpenReview](<https://api2.openreview.net/notes/search?term=MVVBench&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/139519>) · [题库 JSON](<https://huggingface.co/datasets/everex/MVVBench/resolve/main/all_questions.json>) · [原表文本](<https://www.alphaxiv.org/abs/2609.30952v1.md>) |
| X-Stream<br>X-Stream: Exploring MLLMs as Multiplexers for Multi-Stream Understanding | ECCV 2026 | B | 🔓 完全开源。多流时序和响应时机，可训练 | [论文](<https://arxiv.org/abs/2606.02482>) · [项目](<https://peiwensun2000.github.io/xstream/>) · [仓库](<https://github.com/PeiwenSun2000/X-Stream>) · [数据](<https://huggingface.co/datasets/spw2000/X-stream>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/3686>) |
| CVBench · 跨视角人物<br>Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding | CVPR 2026 | A | ⚠️ 标注开源。同步四路机位，公开标注与最新版榜单 | [项目](<https://gtc-gh.github.io/CVBench/>) · [仓库](<https://github.com/gtc-gh/CVBench>) · [数据](<https://huggingface.co/datasets/gtc-hf/CVBench>) · [会场 / 论文集](<https://cvpr.thecvf.com/virtual/2026/poster/40155>) · [空间标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_spatial.json>) · [时序标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_temporal.json>) |
| VDrop<br>How and What to Imagine? Visual Thinking in Unified Multimodal Models for Cross-View Spatial Reasoning | EMNLP 2026 主会 | B | 仓库可读。单系统与隔离视野协议差异 | [论文](<https://arxiv.org/abs/2605.27310>) · [仓库](<https://github.com/MyLittleChange/VDrop>) · [项目 / 会议](<https://aclanthology.org/2026.emnlp-main.1404/>) |
| GASP<br>Beyond 3D VQAs: Injecting 3D Spatial Priors into Vision-Language Models for Enhanced Geometric Reasoning | CVPR 2026 | A | 仓库可读。跨视角对应和深度监督 | [论文](<https://arxiv.org/abs/2605.30231>) · [仓库](<https://github.com/danielchyeh/GASP>) · [项目 / 会议](<https://cvpr.thecvf.com/virtual/2026/poster/38927>) |
| FactoSR<br>Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning | ECCV 2026 | B | 仓库可读。分解几何奖励 | [论文](<https://arxiv.org/abs/2609.03729>) · [仓库](<https://github.com/ZimaBlue-WAM/FactoSR>) · [项目 / 会议](<https://eccv.ecva.net/virtual/2026/poster/3149>) |
| OpenSpatial<br>OpenSpatial: A Principled Data Engine for Empowering Spatial Intelligence | ECCV 2026 | B | 仓库可读。多源空间训练数据 | [论文](<https://arxiv.org/abs/2604.07296>) · [仓库](<https://github.com/VINHYU/OpenSpatial>) · [项目 / 会议](<https://eccv.ecva.net/virtual/2026/poster/4681>) |
| ACE-Brain-0<br>ACE-Brain-0: Spatial Intelligence as a Shared Scaffold for Universal Embodiments | arXiv 2026 | 预印本，无会议评级 | 仓库可读。多无人机迁移及版本差异 | [论文](<https://arxiv.org/abs/2603.03198>) · [仓库](<https://github.com/DAXIAORobotics/ACE-Brain-0>) |
| SpatialSkill<br>SpatialSkill: Self-Evolving Skills for Cross-View Spatial Reasoning | arXiv 2026 · ICLR 2027 投稿 | 预印本，无会议评级 | 仓库可读。类别路由与 528 题留出协议 | [论文](<https://arxiv.org/abs/2609.34124>) · [仓库](<https://github.com/vindahi/SpatialSkill>) |
| MEANDER / MapMaker<br>MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models | arXiv 2026 | 预印本，无会议评级 | 项目可读，完整代码待核。多视频视角转换子集 | [论文](<https://arxiv.org/abs/2612.02737>) · [项目 / 会议](<https://raphoo.github.io/MEANDER/>) |

EgoExoBench、CVSBench、CityCube、CrossViewReasoner、Ego3D-VLM、OSI-Bench 及 AirGroundBench 均已在库。CVBench 指 Guo 等人的 CVPR 2026 论文，未核到对应 arXiv 编号。

<a id="find"></a>

## 4　反查口径与证据范围

1. 先核可用性，再核载体，最后检查实际答题链。Ⅰ 涵盖真实多主体、物理多机与模拟多机。Ⅱ 限定为一个系统处理多机位的正式发表标尺。两组分别使用，不能把联合输入写成多代理通信。

2. 🔓 表示所列范围的题目、必要媒体与主要评测实现有公开入口。⚠️ 表示需底层视频、仿真器、授权或自行补实现。训练状态针对作者发布的监督划分，评测文件可下载不等于训练集开放。实测覆盖网页、仓库文件树、脚本、结构化标注或媒体小段，不等于跑通全部模型或完成许可证审计。

3. 使用论文全名、简称和模型名检索 arXiv、会议目录、OpenReview、GitHub、Hugging Face、项目页和引文索引。Google Scholar 返回 429，Semantic Scholar 部分请求为 429 或 404，另用 OpenAlex、出版 DOI 及公开全文表格回查。引用数和有分数的论文数分开记录，0 表示本次未核到。

4. 对 18 个基准的 OpenAlex 引用页按作品 ID 去重得 250 条检索线索。并行核对公开全文中的基准别名、表号、测试划分、输入与指标。论文首发时间早于正式录用也可收录。索引有延迟，本次记录不承诺穷尽。

5. 原表最优的范围限定在同协议、已核到的机器行。训练和零样本分组，保留发表时小数位，不重算缺失总分。人工、随机与引用参照不参加排名。分项表若无统一主指标则无全表冠军。只有读数、协议不明或输入不同的实验不做跨表排序。

6. 范围排除独立心智问答、纯单机 3D 问答、操作控制、车联网检测与软件多代理造题。对混合题库只引用与本题相关的协议。MA-EgoQA 去掉 235 道心智题及含该项的平均数。

原始论文、官网更新与后续重测三者区分计数。检索发现相关方法但只有跨库总分、引用、定性图示或数据来源说明时，不计作有分数的后续论文。

| 基准 | 检索别名与限定词 | OpenAlex 返回条目 | 核到后续 | 未入榜或需谨慎的命中 | 核查入口 |
| --- | --- | --- | --- | --- | --- |
| [AirCopBench](#b1) | AirCopBench / AirCop / multi-drone | 45 | 1 | 航拍元分析列出评测属性。未将 AVU-Card 的描述行当作新模型得分。 [原文](<https://arxiv.org/html/2610.19102>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2511.11025>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7138360249&per_page=150&select=id,title,doi,publication_date>) |
| [CoopSR](#b2) | Seeing Together / SP-CoR / SG-CoR / EgoTeam / CoopSR | 8 | 0 | EgoExoMem 与后续多视频论文涉及相邻任务。未核到在 EgoTeam 的两个原始场景划分上重测的独立论文。 [原文](<https://arxiv.org/abs/2605.18734>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2605.18431>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7161732000&per_page=150&select=id,title,doi,publication_date>) |
| [MaRiO](#b3) | MaRiO / Shared Observations / MLLMs | 0 | 0 | 同名关键词命中较多。以 Shared Observations 和作者仓库交叉过滤后，未核到外部数字。 | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2611.10344>) |
| [CommCP](#b4) | CommCP / MM-EQA / conformal prediction / HM3D / NTC | 15 | 0 | ConEQsA 讨论并发问题调度。不同队伍、题库或导航成功率不能代替 MM-EQA 的 SR–NTC 曲线。 [原文](<https://arxiv.org/abs/2509.11663>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2602.06038>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7128041204&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/icra57385.2026.11696967?fields=title,citationCount,citations.title>) |
| [OpenMAMS](#b5) | Memory in the Sky / OpenMAMS / PMAS / MemCen / LAQA | 0 | 0 | 未核到外部论文同时指明 Town04、Town05 或 PMAS 与可析出的 QA 正确率。 | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2609.35431>) |
| [CoSMIC](#b6) | Communicating about Space / COSMIC / Partial Views | 5 | 1 | Bridging Blind Spots 研究相似通信任务。未核实其按 CoSMIC 五项完整重测。 [原文](<https://arxiv.org/abs/2611.29112>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2603.27183>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7147130834&per_page=150&select=id,title,doi,publication_date>) |
| [AirGroundBench](#b7) | AirGroundBench / Air-Ground / Perceive, Align, Reason, and Act | 4 | 0 | 空地目标搜索、VLN 的成功率不是该基准 VQA 准确率。原作者外测两套标尺，按目标基准收录。 [原文](<https://arxiv.org/html/2609.08402>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.28049>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166534173&per_page=150&select=id,title,doi,publication_date>) |
| [SpatialUAV](#b8) | SpatialUAV / Spatial UAV / Mean-13 | 7 | 1 | 论文中 GPT-Astra 为参考行。作者并未把它计入自测模型前两名。 [原文](<https://arxiv.org/abs/2612.28172>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.27876>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166578259&per_page=150&select=id,title,doi,publication_date>) |
| [AeroGround](#b9) | AeroGround / Aerial-Ground Collaborative Reasoning | 2 | 0 | CrossViewReasoner 引述低空基准，未核到其在 AeroGround 2,250 道模拟题上的同卷得分。 [原文](<https://arxiv.org/abs/2612.28172>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2608.14721>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7203681087&per_page=150&select=id,title,doi,publication_date>) |
| [MA-EgoQA](#b10) | MA-EgoQA / EgoMAS / EgoLife | 15 | 0 | DeLoVi 表 8 列开发 120、验证 80 的样本来源。没有单列 MA-EgoQA 测试分数。 [原文](<https://arxiv.org/abs/2611.33368>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2603.09827>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7134962445&per_page=150&select=id,title,doi,publication_date>) |
| [All-Angles](#b11) | All-Angles / AllAngles / AAB / Seeing from Another Perspective | 117 | 21 | 项目组复评和后续论文分开计。列出源表多个模型的报告按论文去重。只比较任务、划分、输入、评分同时一致的结果。 | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2504.15280>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7138285799&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1609/aaai.v40i14.38188?fields=title,citationCount,citations.title>) |
| [CrossView](#b12) | CrossView / Reason Across Cameras / MEVA | 3 | 0 | CrossView Suite、CrossViewReasoner 名称相近。未见其复报四域分项。 [原文](<https://arxiv.org/abs/2605.18621>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2608.15539>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7203668984&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1007/978-3-032-37464-6_15?fields=title,citationCount,citations.title>) |
| [MVVBench](#b13) | MVVBench / Benchmarking 4D Reasoning | 2 | 0 | CrossSwitch 做跨视角生成，未核到 MVVBench 问答准确率。 | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2609.30952>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7214594574&select=id,title,doi>) |
| [X-Stream](#b14) | X-Stream / Multiplexers / multi-stream | 3 | 0 | 后续的自动驾驶流式基准使用独立任务与评分。未核到 X-Stream 的完整复测。 [原文](<https://arxiv.org/html/2612.03793>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.02482>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7163210006&per_page=150&select=id,title,doi,publication_date>) |
| [CVBench](#b15) | CVBench / Beyond Single-View Sufficiency / Guo | 3 | 0 | 名称近似的 CV-Bench 是另一套常见单图评测。此处只采 Guo 等人的四路同步数据。官网更新计为一份榜单，不计论文。 | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.1109/CVPR54509.2026.00672>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7241733042&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/cvpr54509.2026.00672?fields=title,citationCount,citations.title>) |
| [EgoExoBench](#b16) | EgoExoBench / Ego-Exo / MapMaker | 34 | 1 | VGenST-Bench 附录表 14–15 是素材质量排序与真伪判断。未作为原问答得分。 [原文](<https://arxiv.org/abs/2605.22570>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2507.18342>) · [引用清单](<https://api.openalex.org/works?filter=cites:W4415234026&per_page=150&select=id,title,doi,publication_date>) |
| [CVSBench](#b17) | CVS-Bench / View-Arrow / View-Image | 4 | 1 | AirGroundBench 亦在 All-Angles 报分，跨基准汇总时仅计一次。 [原文](<https://arxiv.org/abs/2606.28049>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.22476>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7165644076&per_page=150&select=id,title,doi,publication_date>) |
| [CityCube](#b18) | CityCube / CityBot / CvSI | 24 | 1 | 带标签路由属于额外输入。不能以 SpatialSkill 单列同 CityBot 的单独测试组直接竞争。 [原文](<https://arxiv.org/abs/2609.34124>) | [OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2601.14339>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166854388&per_page=150&select=id,title,doi,publication_date>) |

**证据边界**　MVVBench 表 1–3、Seed1.5-VL 表 6、Seed2.0 表 8 按 arXiv v1 的逐页文字核对。行内链接指向 alphaXiv 提取的对应全文，可按表号检索，独立论文链接指向 arXiv。MVVBench 有 10 行分项无法根据附录表 5 的题数核实，仅录其表 1 的 Overall。

<a id="chron"></a>

## 5　刷榜时间线

按 arXiv 初次提交日期排序。AirGroundBench 按含对应实验的 v2 更新日，Seed2.0 按 arXiv 首发日。各表只取目标基准的相关列。

| 日期 | 目标基准 | 后续工作 | 载体 | 关键数字与表号 |
| --- | --- | --- | --- | --- |
| 2025-05-11 | All-Angles | [Seed1.5-VL](<https://arxiv.org/abs/2505.07062>) | arXiv 2025 | [Table 11h](#t11h) · Thinking 58.6，Non-thinking 59.0。 |
| 2025-07-01 | All-Angles | [GLM-V](<https://arxiv.org/abs/2507.01006>) | arXiv 2025 / 2026 v6 | [Table 11i](#t11i) · 4.1V 52.7，4.5V 56.9，4.6V 56.2。 |
| 2025-07-02 | All-Angles | [Kwai Keye-VL](<https://arxiv.org/abs/2507.01949>) | arXiv 2025 | [Table 11j](#t11j) · Thinking 47.3，Auto-Think 50.3。 |
| 2025-09-08 | All-Angles | [Ego3D-VLM](<https://arxiv.org/abs/2509.06266>) | ICLR 2026 | [Table 11k](#t11k) · 8B 47.9 → 49.5，14B 50.3 → 52.1。 |
| 2025-09-29 | All-Angles | [VideoAnchor](<https://arxiv.org/abs/2509.25151>) | ICLR 2026 | [Table 11d](#t11d) · InternVL2.5-38B 53.1 → 55.0，LLaVA-Video-72B 49.9 → 53.0。 |
| 2025-09-29 | All-Angles | [Visual Jigsaw](<https://arxiv.org/abs/2509.25190>) | ICLR 2026 | [Table 11l](#t11l) · 47.56 → 深度排序 49.06，另两种配对任务均为 48.22。 |
| 2025-12-22 | All-Angles | [OSI-Bench](<https://arxiv.org/abs/2512.19683>) | CVPR 2026 | [Table 11m](#t11m) · QwenVL3 的 32B 档 55.7。 |
| 2026-01-14 | All-Angles | [STEP3-VL-10B](<https://arxiv.org/abs/2601.09668>) | arXiv 2026 | [Table 11n](#t11n) · SeRe 57.21 → PaCoRe 64.71。 |
| 2026-03-03 | AirCopBench | [ACE-Brain-0](<https://arxiv.org/abs/2603.03198>) | arXiv 2026 | [Table 1c](#t1c) · ACE-Brain-0-8B 70.3%，同文 Qwen3-VL-8B 48.7%。 |
| 2026-03-05 | All-Angles | [3D-RFT](<https://arxiv.org/abs/2603.04976>) | ICML 2026 | [Table 11o](#t11o) · 4B 41.6，8B 43.1。 |
| 2026-04-08 | All-Angles | [OpenSpatial](<https://arxiv.org/abs/2604.07296>) | ECCV 2026 | [Table 11p](#t11p) · 依次为 58.3、58.3、58.4、59.8。 |
| 2026-04-08 | All-Angles | [HY-Embodied-0.5](<https://arxiv.org/abs/2604.07430>) | arXiv 2026 | [Table 11q](#t11q) · MoT-2B 55.1，MoE A32B 71.8。表 2 的 Gemini-3.0-Pro 为 73.4。 |
| 2026-05-05 | All-Angles | [JoyAI-Image](<https://arxiv.org/abs/2605.04128>) | arXiv 2026 | [Table 11r](#t11r) · JoyAI-Image-Und 61.0。 |
| 2026-05-26 | CoSMIC | [VDrop](<https://arxiv.org/abs/2605.27310>) | EMNLP 2026 主会 | [Table 6c](#t6c) · 点匹配 85.4 → 85.3，全景 85.2 → 84.0，俯视 84.3 → 83.1，均为四项 ID 均值。 |
| 2026-05-28 | All-Angles | [GASP](<https://arxiv.org/abs/2605.30231>) | CVPR 2026 | [Table 11f](#t11f) · Qwen2.5-VL-7B 全模型三项 52.8 / 40.1 / 37.2。 |
| 2026-06-30 | All-Angles | [Seed2.0](<https://arxiv.org/abs/2607.00248>) | arXiv 2026 | [Table 11s](#t11s) · Mini 61.3、Lite 65.2、Pro 72.1。Gemini 3 Pro High 73.5。 |
| 2026-07-14 | All-Angles | [Hy-Embodied-VLM-1.0](<https://arxiv.org/abs/2607.12894>) | arXiv 2026 | [Table 11t](#t11t) · A3B 63.4。 |
| 2026-08-07 | All-Angles | [Capek 0.5](<https://arxiv.org/abs/2608.06756>) | arXiv 2026 | [Table 11u](#t11u) · 35B-A3B 65.43 → 64.12，2B 49.11 → 53.38。 |
| 2026-09-01 | All-Angles | [Understanding–Generation Synergy](<https://arxiv.org/abs/2609.01607>) | arXiv 2026 | [Table 11v](#t11v) · 仅理解 42.50，理解与生成联合 46.11。 |
| 2026-09-03 | All-Angles | [FactoSR](<https://arxiv.org/abs/2609.03729>) | ECCV 2026 | [Table 11e](#t11e) · SFT 51.6 → RL 55.4。 |
| 2026-09-28 | CityCube | [SpatialSkill](<https://arxiv.org/abs/2609.34124>) | arXiv 2026 · ICLR 2027 投稿 | [Table 18c](#t18c) · Qwen3.5-9B 54.55 → 57.58，+3.03 个百分点。同文 Qwen3.5-27B 参照为 58.14。 |
| 2026-11-30 | All-Angles | [GT-VLM](<https://arxiv.org/abs/2611.41145>) | arXiv 2026 | [Table 11c](#t11c) · 基座 51.27 → c2 57.41，c4 54.13，c8 52.49。 |
| 2026-12-01 | EgoExoBench | [MEANDER / MapMaker](<https://arxiv.org/abs/2612.02737>) | arXiv 2026 | [Table 16c](#t16c) · Qwen3-8B 两组 36.5 / 33.0，加入地图分别变化 −2.0 / +0.3 个百分点。 |
| 2026-12-17 | SpatialUAV | [CrossViewReasoner](<https://arxiv.org/abs/2612.28172>) | arXiv 2026 | [Table 8c](#t8c) · Base Qwen 46.62 → CrossViewReasoner 58.05。 |
| 2026-12-17 | All-Angles | [Turn or Move?](<https://arxiv.org/abs/2612.29751>) | arXiv 2026 | [Table 11w](#t11w) · 基座 64.1，SFT 回放 68.2，GRPO 回放起点 16 次更新 70.6。 |
| 2026-12-23 | All-Angles | [AirGroundBench v2](<https://arxiv.org/abs/2606.28049>) | arXiv 2026 | [Table 11g](#t11g) · 4B 44.33 → 46.39，2B 47.42 → 54.64，LLaVA 46.39 → 44.33。 |
| 2026-12-23 | CVSBench | [AirGroundBench v2](<https://arxiv.org/abs/2606.28049>) | arXiv 2026 | [Table 17b](#t17b) · Qwen3.5-4B 50.52 → 56.70，2B 47.42 → 53.61，LLaVA 54.64 → 58.76。 |

<a id="detail"></a>

## 6　逐基准证据、协议与原表数值

除另外标明外，数值为百分数。pp 表示百分点，± 沿用原表，破折号表示原文未报、未评或未核实。**最优**和<u>次优</u>仅在相同表格、相同列的可比机器行标出。下划线或粗体不表示差异显著。

<a id="b1"></a>

### 1　AirCopBench

**AirCopBench: A Benchmark for Multi-drone Collaborative Embodied Perception and Reasoning**  
AAAI 2026 · CCF A · DOI `10.1609/aaai.v40i2.37126`  
[论文](<https://arxiv.org/abs/2511.11025>) · [项目](<https://embodiedcity.github.io/AirCopBench/>) · [仓库](<https://github.com/zhajirong/AirCopBench>) · [数据](<https://huggingface.co/datasets/EasonFan/AirCopBench>) · [出版记录](<https://api.openalex.org/works/W7138360249>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。2 / 3 / 5 / 6 架 UAV 同步观测，模型判断何时、为何、与谁协作。 |
| 输入、输出与几何 | 多张 RGB + question + options → 选项。位姿与框用于生成题目，标准问答不额外给标定矩阵或深度。 |
| 实测 | 🔓 完全开源 · ✅ 训练集开源。四组 train / test JSON 实读 12,707 / 1,025 条，共 13,732 条。论文称 14,610 题。仓库 2026-06-03 说明修订过数据，缺口成因待核。 |
| 发布快照 | GitHub `5d8c4adff18b` · HF `c82dc24d185f` |
| 原表最优或参照 | Qwen2.5-VL-7B SFT 74.30% · 零样本 Ovis2-16B 59.17% |
| 复现局限 | ACE-Brain-0 使用官方代码与 1,031 题。公开 JSON 少 6 题，题号对应未核。 |
| 建议切入 | 先复跑 Ovis2 与 Qwen，再用同一底座做选视角和全量融合的配对比较。报告原划分与按场景隔离的结果，各自单列。 |

**代码核查**　evaluation.py 先把问题和选项组合成只要字母的提示。extract_answer 先匹配答案格式，再扫描 A–D。仍失败、图像读取失败或 API 异常时有随机选择分支。复测要保存原回复、异常、随机种子，另报无回退的严格准确率。  
[评测与回退](<https://raw.githubusercontent.com/zhajirong/AirCopBench/main/AirCopBench_evaluation/evaluation.py>)

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2511.11025>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7138360249&per_page=150&select=id,title,doi,publication_date>)

#### 2026-03-03　ACE-Brain-0　·　[Table 1c](#t1c)

**ACE-Brain-0: Spatial Intelligence as a Shared Scaffold for Universal Embodiments**  
arXiv 2026 · 方法 · [arXiv 2603.03198](<https://arxiv.org/abs/2603.03198>) · [Tab. 4 · §7.2](<https://arxiv.org/html/2603.03198v1#S4.T4>) · [GitHub](<https://github.com/DAXIAORobotics/ACE-Brain-0>)

- **方法与底座**　以 Qwen3-VL-8B 为基础，先训练跨载体专家，再整合空间知识。
- **协议**　使用官方评分代码。作者写 1,031 题，当前仓库共 1,025 题。未核对题号，单列。
- **读数**　ACE-Brain-0-8B 70.3%，同文 Qwen3-VL-8B 48.7%。

**表格索引**　[1 多无人机协作感知与决策 · 14 项准确率](#t1)（同表） · [1b 仅仿真训练，真机测试](#t1b)（单列） · [1c 低空迁移评测 · ACE-Brain-0](#t1c)（不合排）

<a id="t1"></a>

#### Table 1　多无人机协作感知与决策 · 14 项准确率

原始出处　AirCopBench v2 · Tab. 2

| 组别 | 模型或配置 | 原文定位 | Avg. | 描述 | 比较 | 姿态 | 识别 | 计数 | 定位 | 匹配 | 质量 | 可用性 | 成因 | When | What | Who | Why |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-4o-2024-11-20 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 51.79 | 64.91 | 55.81 | <u>44.44</u> | 65.48 | 44.44 | 50.89 | <u>67.62</u> | 29.76 | 48.78 | 70.24 | 34.48 | 58.02 | 14.81 | 60.49 |
| 闭源零样本 | Gemini-2.5-Pro | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 49.08 | 70.18 | 62.79 | 37.04 | <u>67.86</u> | 27.16 | 47.32 | 47.62 | 15.48 | 36.59 | 72.62 | 41.38 | 61.73 | 34.57 | 65.43 |
| 闭源零样本 | Claude-Sonnet-4-20250514 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 50.73 | 59.65 | 55.81 | 33.33 | 61.90 | 33.33 | 52.68 | 56.19 | 35.71 | 57.32 | 71.43 | 20.69 | 60.49 | 30.86 | 51.85 |
| 闭源零样本 | Qwen-Max-VL-latest | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 50.53 | 52.63 | 65.12 | 29.63 | 61.90 | 41.98 | 54.46 | 61.90 | 44.05 | 46.34 | 66.67 | 17.24 | 53.09 | 39.51 | 39.51 |
| 闭源零样本 | Step-1o-turbo | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 52.87 | **75.00** | **70.83** | 21.05 | 66.10 | 33.33 | 61.54 | 59.26 | 27.42 | 55.93 | 71.67 | 41.38 | <u>67.27</u> | 18.52 | 56.60 |
| 闭源零样本 | Doubao-seed-1-6-flash-250615 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 51.79 | 59.65 | 48.84 | 37.04 | 54.76 | 44.44 | 53.57 | 63.81 | 41.67 | 52.44 | 67.86 | 48.28 | 54.32 | 34.57 | 48.10 |
| 开放零样本 | Phi-4-multimodal-instruct | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 52.76 | 63.16 | 60.47 | 33.33 | 51.19 | 25.93 | 52.68 | 65.71 | 26.19 | 40.24 | 70.24 | 24.14 | 66.67 | 70.37 | 60.40 |
| 开放零样本 | Qwen2.5-VL-7B-Instruct | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 47.33 | 66.67 | 60.47 | 25.93 | 63.10 | 25.93 | 50.89 | 51.43 | 47.56 | 47.56 | 66.67 | 13.79 | 34.57 | 25.93 | 43.21 |
| 开放零样本 | Qwen2.5-VL-72B-Instruct | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 54.90 | 59.65 | 65.12 | 33.33 | 58.33 | 41.98 | 63.39 | <u>67.62</u> | 48.78 | 48.78 | 73.81 | 17.24 | 59.26 | 37.04 | 48.15 |
| 开放零样本 | InternVL3-8B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 52.18 | 56.14 | 60.47 | 25.93 | 59.52 | 30.86 | 58.04 | 56.19 | 56.10 | 51.22 | 71.43 | 20.69 | 54.32 | 53.09 | 50.62 |
| 开放零样本 | InternVL3-78B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 55.38 | 66.67 | <u>67.44</u> | <u>44.44</u> | 64.29 | 24.69 | **67.86** | 62.86 | 58.54 | 58.37 | 76.19 | 13.79 | 55.56 | 50.62 | 41.98 |
| 开放零样本 | Janus-Pro-7B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 44.91 | 52.63 | 48.84 | 22.22 | 51.19 | 18.52 | 58.04 | 51.43 | 28.57 | 46.34 | 61.90 | 31.03 | 60.49 | 33.33 | 37.00 |
| 开放零样本 | Chameleon-7B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 38.22 | 36.84 | 37.21 | <u>44.44</u> | 25.00 | 24.69 | 29.46 | 46.67 | 16.67 | 20.73 | 53.57 | 27.59 | 45.68 | 75.31 | 49.30 |
| 开放零样本 | PaliGemma-3B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 24.25 | 19.30 | 37.21 | 22.22 | 30.95 | 35.80 | 18.75 | 13.33 | 11.90 | 21.95 | 47.62 | **65.52** | 17.28 | 16.05 | 16.05 |
| 开放零样本 | MiniCPM-V2.6 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 51.99 | 63.16 | 62.79 | 33.33 | 65.48 | 40.74 | 49.11 | 49.52 | 46.43 | 48.78 | 66.67 | 41.38 | 58.02 | 46.91 | 45.68 |
| 开放零样本 | Ovis2-16B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 59.17 | 68.42 | <u>67.44</u> | 29.63 | 64.29 | 28.40 | 56.25 | <u>67.62</u> | 58.33 | 57.32 | 66.67 | 51.72 | 60.49 | 60.49 | 71.60 |
| 开放零样本 | Ovis-U1-3B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 37.34 | 57.89 | 46.51 | 22.22 | 41.67 | 29.63 | 36.61 | 39.05 | 27.38 | 45.12 | 63.10 | 24.14 | 24.69 | 29.63 | 25.93 |
| 开放零样本 | Kimi-VL-A3B-Thinking | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 56.84 | 59.65 | 60.47 | 25.93 | 61.90 | 38.27 | 58.04 | 63.81 | 45.24 | 50.00 | 76.19 | 48.28 | 66.67 | 51.85 | 62.96 |
| 开放零样本 | Mimo-VL-7B-RL | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 48.59 | 61.40 | 58.14 | 29.63 | 64.29 | 34.57 | 53.57 | 57.14 | 46.43 | 53.66 | 75.00 | 10.34 | 50.62 | 17.28 | 33.33 |
| 开放零样本 | LLaVA-NeXT-7B-hf | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 38.31 | 28.07 | 46.51 | 18.52 | 35.71 | 25.93 | 39.29 | 52.38 | 29.76 | 37.80 | 59.52 | 27.59 | 55.56 | 25.93 | 29.63 |
| 开放零样本 | LLaVA-NeXT-13B-hf | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 39.28 | 31.58 | 44.19 | 33.33 | 42.86 | 30.86 | 40.18 | 46.67 | 40.48 | 41.46 | 50.00 | 34.48 | 44.44 | 34.57 | 24.69 |
| 开放零样本 | Skywork-R1V3 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 48.94 | 46.15 | 43.33 | **46.67** | 41.51 | 40.00 | 50.00 | 46.99 | 40.74 | 56.60 | 67.27 | 33.33 | 52.94 | 48.08 | 51.92 |
| 开放零样本 | mPLUG-OWL3 | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 47.14 | 57.89 | 60.47 | 22.22 | 50.00 | 25.93 | 56.25 | 41.90 | 27.38 | 47.56 | 55.95 | 44.83 | 54.32 | 50.62 | 54.32 |
| 开放零样本 | XComposer-VL-7B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 23.26 | 14.81 | 20.00 | 18.75 | 25.45 | 26.42 | 18.82 | 22.62 | 27.78 | 13.79 | 13.79 | 12.50 | 24.07 | 39.62 | 33.96 |
| 专用 / 适配 | LLaVA-NeXT-13B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 57.61 | 40.35 | 60.47 | 25.93 | 52.38 | <u>45.68</u> | 59.82 | 60.95 | 57.14 | 62.20 | 69.05 | 37.93 | 58.02 | 70.37 | 66.67 |
| 专用 / 适配 | **Qwen-2.5-VL-7B** | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | **74.30** | 63.16 | 65.12 | 33.33 | **69.05** | **75.31** | <u>66.07</u> | **72.38** | **76.19** | **82.93** | **83.33** | <u>55.17</u> | **77.78** | **91.36** | **85.10** |
| 专用 / 适配 | Qwen-2.5-VL-3B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | <u>66.44</u> | <u>73.68</u> | 55.81 | 33.33 | 59.52 | 34.57 | 57.14 | 62.86 | <u>66.67</u> | <u>73.17</u> | <u>82.14</u> | <u>55.17</u> | **77.78** | <u>90.12</u> | <u>80.20</u> |
| 人类 | Human | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 78.25 | 71.43 | 75.86 | 42.86 | 85.71 | 88.89 | 83.04 | 87.62 | 90.48 | 91.46 | 85.71 | 51.72 | 82.72 | 82.72 | 75.31 |
| 参照 | Random | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | 23.47 | 19.30 | 44.19 | 18.52 | 16.67 | 23.46 | 27.68 | 17.14 | 19.51 | 19.51 | 28.57 | 41.38 | 18.52 | 24.69 | 24.69 |

表注　采用原表 Avg.，不重算 14 列均值。SFT 为 LLaMA-Factory 三轮。按数据源分别去重，测试集 608 个 sequence_frame 键中 580 个也在训练集出现，键相同不能证明问答或像素完全重复。 公开脚本在解析失败等情况下会随机回退，建议单列失败率。

<a id="t1b"></a>

#### Table 1b　仅仿真训练，真机测试

原始出处　AirCopBench v2 · Tab. 2 末组

> ⚠️ **非原基准原协议说明**　测试域缩为真实 UAV，训练数据也发生变化。不得并入完整测试集。

| 组别 | 模型或配置 | 原文定位 | Avg. | 描述 | 比较 | 姿态 | 识别 | 计数 | 定位 | 匹配 | 质量 | 可用性 | 成因 | When | What | Who | Why |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 开放零样本 | Qwen2.5-VL-7B | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | <u>47.77</u> | 50.00 | <u>55.56</u> | 11.11 | 83.33 | <u>50.00</u> | <u>27.78</u> | <u>55.56</u> | <u>61.11</u> | <u>44.44</u> | 82.35 | <u>10.53</u> | <u>38.89</u> | <u>64.71</u> | <u>27.70</u> |
| 专用 / 适配 | **AirCop-7B** | [AirCopBench Tab. 2](<https://arxiv.org/html/2511.11025v2#S2.T2>) | **67.41** | 50.00 | **77.78** | 11.11 | 83.33 | **88.89** | **77.78** | **77.78** | **77.78** | **94.44** | 82.35 | **31.58** | **50.00** | **76.47** | **50.00** |

表注　AirCop-7B 只用模拟数据训练。真机准确率从 47.77% 提升至 67.41%，对应 19.64 个百分点。

<a id="t1c"></a>

#### Table 1c　低空迁移评测 · ACE-Brain-0

原始出处　ACE-Brain-0 · Tab. 4

> ⚠️ **非原基准原协议说明**　§7.2 声明用官方评测代码及四组 1,031 道题，当前公开 JSON 仅有 1,025 道。未证实题号和原文表 2 一致。

| 组别 | 模型或配置 | 原文定位 | AirCopBench |
| --- | --- | --- | ---: |
| 协议待核 | Qwen3-VL-8B-Inst. | [ACE-Brain-0 Tab. 4](<https://arxiv.org/html/2603.03198v1#S4.T4>) | 48.7 |
| 协议待核 | RoboBrain2.5-8B | [ACE-Brain-0 Tab. 4](<https://arxiv.org/html/2603.03198v1#S4.T4>) | 49.9 |
| 协议待核 | VeBrain-7B | [ACE-Brain-0 Tab. 4](<https://arxiv.org/html/2603.03198v1#S4.T4>) | 51.9 |
| 协议待核 | ACE-Brain-0-8B | [ACE-Brain-0 Tab. 4](<https://arxiv.org/html/2603.03198v1#S4.T4>) | 70.3 |

表注　报告的是低空任务列，未给 14 项分数。原表前三条基线带星号。不能以 70.3 与 Ovis2 或域内 SFT 作胜负判断。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b2"></a>

### 2　Seeing Together / CoopSR

**Seeing Together: Multi-Robot Cooperative Egocentric Spatial Reasoning with Multimodal Large Language Models**  
NeurIPS 2026 主会 · CCF A  
[论文](<https://arxiv.org/abs/2605.18431>) · [仓库](<https://github.com/KPeng9510/seeing-together>) · [数据](<https://huggingface.co/datasets/KPeng9510/EgoTeam>) · [OpenReview](<https://api2.openreview.net/notes/search?term=%22Seeing%20Together%3A%20Multi-Robot%20Cooperative%20Egocentric%20Spatial%20Reasoning%20with%20Multimodal%20Large%20Language%20Models%22&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/154994>) · [实机图 3](<https://arxiv.org/html/2605.18431v3/Qualitative.png>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 集中 / N 独立。EgoTeam 的 2–4 台机器人拍同步第一视角视频。主表联合编码，附录另测局部投票与报告。 |
| 输入、输出与几何 | N 路视频 + 机器人身份 + 问题 → 选择答案。SG-CoR 训练用位姿监督，测试仅用视频，不给真值位姿或深度。 |
| 实测 | 🔓 完全开源 · 仿真 · ✅ 训练集开源。核到 qa_json.zip 内 6 份仿真 QA 与 realset.json，sim_videos.zip 有 MP4，finetune_coopsr.py 有场景划分。实机视频另走网盘，未核全包。 |
| 发布快照 | GitHub `bf7615bfe1c4` · HF `a84be205c570` |
| 原表最优或参照 | SG-CoR 70.55% / 70.82% · Habitat / iGibson |
| 复现局限 | 去中心化 N=4 时，结构化报告 42.67%，置信投票 25.78%。v3 的 SG-CoR 和 README 中的 SP-CoR 按一篇计。 |
| 建议切入 | 固定 Qwen2.5-VL-7B、Habitat 测试场景和总帧数，给每机相同的文本预算。先比较投票与结构化报告，再加入时间戳和目标标识。 |

**代码核查**　公开脚本按机器人缓存 [T, D] 特征，融合层最多容纳 4 路。D_VIS 为 512，缺位姿嵌入时用 [B, N, 64] 的零张量。finetune_coopsr.py 的 MC4 分支要求 A–D 单字母，数值题分支另评。不能据仓库旧命名确认已复现 v3 全部设置。  
[特征与融合](<https://raw.githubusercontent.com/KPeng9510/seeing-together/main/uacor_submit_ours.py>) · [训练和评分](<https://raw.githubusercontent.com/KPeng9510/seeing-together/main/finetune_coopsr.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2605.18431>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7161732000&per_page=150&select=id,title,doi,publication_date>)

未核到有可归属原文分数的外部复测。EgoExoMem 与后续多视频论文涉及相邻任务。未核到在 EgoTeam 的两个原始场景划分上重测的独立论文。

**表格索引**　[2 CoopSR · 场景隔离的模拟测试](#t2)（同表） · [2b Habitat · 单机先答，再汇合](#t2b)（单列） · [2c 仅以 2 / 3 机训练，迁移到 4 机](#t2c)（单列） · [2d 随机丢失一路机器人视频](#t2d)（不合排） · [2e 角色、视觉与位姿监督消融](#t2e)（不合排） · [2f 训练场景内留出探索轨迹](#t2f)（单列）

<a id="t2"></a>

#### Table 2　CoopSR · 场景隔离的模拟测试

原始出处　Seeing Together v3 · Tab. 2

| 组别 | 模型或配置 | 原文定位 | H均值 | I均值 | H-T1 | H-T2 | H-T3 | H-T4 | H-N2 | H-N3 | H-N4 | I-T1 | I-T2 | I-T3 | I-T4 | I-N2 | I-N3 | I-N4 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 开放零样本 | Qwen2.5-VL-7B-Instruct | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 33.51 | 33.95 | 23.57 | 39.61 | 28.40 | 34.35 | 34.66 | 34.99 | 31.03 | 39.44 | 50.89 | 28.12 | 29.21 | 31.38 | 35.61 | 34.84 |
| 开放零样本 | Qwen2.5-VL-72B-Instruct | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 31.75 | 30.93 | 18.84 | 43.57 | 19.82 | 33.61 | 30.91 | 33.18 | 31.15 | 18.84 | 43.57 | 19.82 | 33.61 | 27.45 | 30.18 | 33.18 |
| 开放零样本 | LLaVA-NeXT-Video-7B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 31.27 | 31.27 | 26.76 | 36.35 | 33.30 | 27.09 | 31.82 | 31.49 | 30.57 | 21.11 | 30.95 | 32.37 | 31.32 | 27.90 | 33.08 | 31.71 |
| 开放零样本 | InternVL3-8B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 41.56 | 38.84 | 20.77 | 49.86 | 36.08 | 43.01 | 41.03 | 42.04 | 41.57 | 28.15 | 52.25 | 34.80 | 36.34 | 42.07 | 38.61 | 38.23 |
| 开放零样本 | VideoLLaMA3-7B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 41.17 | 40.05 | 23.96 | 44.59 | 37.86 | 44.03 | 40.84 | 42.16 | 40.52 | 19.44 | 46.28 | 39.21 | 40.09 | 37.51 | 40.30 | 42.22 |
| 开放零样本 | VideoLLaMA3-2B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 37.04 | 41.44 | 21.26 | 41.69 | 35.10 | 37.83 | 33.77 | 38.02 | 39.08 | 12.78 | 55.51 | 31.61 | 42.64 | 40.90 | 40.67 | 42.66 |
| 开放零样本 | Qwen3-VL-8B-Instruct | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 39.24 | 38.46 | 20.77 | 45.65 | 37.32 | 39.25 | 42.18 | 39.35 | 36.46 | 35.56 | 47.72 | 37.66 | 35.54 | 37.60 | 40.21 | 35.33 |
| 专用 / 适配 | SFT · Qwen2.5-VL-7B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 66.68 | 63.67 | 46.67 | 76.30 | 53.02 | 72.53 | 75.04 | 63.82 | 61.77 | <u>80.00</u> | 65.77 | 54.10 | 64.74 | 63.40 | 63.92 | 63.68 |
| 专用 / 适配 | SFT · Qwen2.5-VL-72B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 63.65 | 60.83 | 43.96 | 74.47 | 49.90 | 68.66 | 71.05 | 60.88 | 59.56 | 73.89 | 70.39 | 49.09 | 60.24 | 58.19 | 63.17 | 61.16 |
| 专用 / 适配 | SFT · LLaVA-NeXT-Video-7B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 51.72 | 48.05 | 20.97 | 55.43 | 47.35 | 49.25 | 56.19 | 50.91 | 48.42 | 18.33 | 53.27 | 47.57 | 49.25 | 45.01 | 49.11 | 49.96 |
| 专用 / 适配 | SFT · InternVL3-8B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 63.12 | 59.38 | 39.03 | 75.51 | 47.60 | 68.97 | 69.86 | 61.76 | 58.25 | 79.44 | 69.35 | 47.60 | 68.97 | 57.09 | 62.61 | 58.56 |
| 专用 / 适配 | SFT · VideoLLaMA3-7B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 54.68 | 49.47 | 19.52 | 62.58 | 42.91 | 63.22 | 61.66 | 53.06 | 49.85 | 13.89 | 55.95 | 47.72 | 51.25 | 43.55 | 43.61 | 51.26 |
| 专用 / 适配 | SFT · VideoLLaMA3-2B | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 53.95 | 48.75 | 20.68 | 59.42 | 42.63 | 63.60 | 61.09 | 52.40 | 48.92 | 15.56 | 53.12 | 44.68 | 51.92 | 45.11 | 50.05 | 51.00 |
| 专用 / 适配 | SFT · Qwen3-VL-8B-Instruct | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 59.62 | 54.24 | 30.53 | 67.83 | 46.83 | 67.55 | 65.95 | 57.90 | 55.49 | 59.44 | 57.44 | 48.33 | 54.69 | 51.33 | 53.80 | 57.43 |
| 专用 / 适配 | VideoRAG (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 65.25 | 59.80 | 39.13 | 76.52 | 51.08 | 71.37 | 71.34 | 63.19 | 61.68 | 67.78 | 70.68 | 51.82 | 57.86 | 58.01 | 60.26 | 61.08 |
| 专用 / 适配 | VideoRAG (InternVL3-8B) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 59.88 | 50.29 | 22.03 | 72.92 | 45.46 | 67.00 | 66.69 | 57.92 | 55.53 | 12.22 | 64.14 | 45.90 | 50.53 | 47.94 | 52.39 | 50.56 |
| 专用 / 适配 | EgoRAG (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 65.63 | 63.70 | 48.31 | 74.93 | 51.80 | 71.36 | 73.51 | 63.61 | 60.37 | 77.78 | 68.15 | 54.41 | 64.02 | 61.94 | 64.14 | 64.03 |
| 专用 / 适配 | EgoRAG (InternVL3-8B) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 62.70 | 58.65 | 39.90 | 74.71 | 47.40 | 68.47 | 69.77 | 60.67 | 58.20 | 72.22 | 69.05 | 44.98 | 58.41 | 56.91 | 60.82 | 58.30 |
| 专用 / 适配 | TSPO (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 62.72 | 58.11 | 37.97 | 75.80 | 46.68 | 68.55 | 69.28 | 61.44 | 57.94 | **86.11** | 67.56 | 45.29 | 56.47 | 55.54 | 60.45 | 58.38 |
| 专用 / 适配 | TSPO (InternVL3-8B) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 65.09 | 63.12 | 42.51 | 76.21 | 50.77 | 70.79 | 72.21 | 63.25 | 60.35 | 79.44 | 72.02 | 49.54 | 63.13 | 62.21 | 64.67 | 62.55 |
| 专用 / 适配 | KTV (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 49.13 | 43.46 | 19.71 | 52.32 | 41.68 | 57.11 | 50.56 | 49.63 | 47.33 | 21.67 | 53.12 | 43.47 | 42.03 | 38.98 | 45.55 | 45.79 |
| 专用 / 适配 | KTV (InternVL3-8B) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 53.53 | 44.31 | 19.13 | 61.43 | 40.26 | 62.95 | 60.60 | 51.92 | 48.61 | 13.89 | 58.63 | 40.88 | 43.25 | 42.27 | 46.58 | 44.14 |
| 专用 / 适配 | SG-CoR (InternVL3-8B) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | 69.99 | 70.07 | **57.78** | <u>78.31</u> | 56.98 | **74.96** | 77.07 | **68.07** | <u>65.37</u> | 76.11 | **73.81** | 55.17 | <u>73.51</u> | 72.28 | 68.32 | <u>69.59</u> |
| 专用 / 适配 | SG-CoR (Qwen3-VL-8B-Instruct) | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | <u>70.11</u> | <u>70.70</u> | <u>57.20</u> | 78.14 | <u>58.38</u> | 74.54 | **78.28** | 67.32 | 65.31 | 79.44 | <u>72.77</u> | **59.42** | 73.18 | <u>72.37</u> | **70.29** | 69.50 |
| 专用 / 适配 | **SG-CoR (Qwen2.5-VL-7B-Instruct)** | [CoopSR Tab. 2](<https://arxiv.org/html/2605.18431v3#S5.T2>) | **70.55** | **70.82** | 55.36 | **78.72** | **59.36** | <u>74.94</u> | <u>78.26</u> | <u>67.34</u> | **66.60** | 74.44 | 71.88 | <u>58.36</u> | **74.63** | **72.74** | <u>69.92</u> | **69.85** |

表注　H / I 分别是 Habitat 与 iGibson。114,227 个仿真 QA，按场景分 train / val / test 为 119 / 12 / 23 和 8 / 2 / 4。AVG 按样本计。原卷含共同可见性与团队观测更新，仅引用其协作空间结果。N 改变时轨迹也变。实机 2,326 题另测，Fig. 3 无精确柱顶值，不据图估分。

<a id="t2b"></a>

#### Table 2b　Habitat · 单机先答，再汇合

原始出处　Seeing Together v3 · Tab. 9

> ⚠️ **非原基准原协议说明**　每个代理仅接收本地视频。这里只摘去中心化行，避免将联合编码与独立通信放在同榜。

| 组别 | 模型或配置 | 原文定位 | T1 | T2 | T3 | T4 | N=2 | N=3 | N=4 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Decentralized · 独立视野 | Confidence-Weighted Vote | [CoopSR Tab. 9](<https://arxiv.org/html/2605.18431v3#A1.T9>) | <u>24.44</u> | <u>38.98</u> | <u>26.79</u> | <u>27.89</u> | <u>31.79</u> | <u>33.94</u> | <u>25.78</u> |
| Decentralized · 独立视野 | Structured Report Aggregator | [CoopSR Tab. 9](<https://arxiv.org/html/2605.18431v3#A1.T9>) | **31.11** | **48.02** | **30.36** | **47.81** | **38.97** | **44.34** | **42.67** |

表注　统一使用 Qwen2.5-VL-7B。两行分别传置信票和结构化描述，原表没有单一 AVG。N=4 时结构化报告为 42.67%，可用作通信实验参照。

<a id="t2c"></a>

#### Table 2c　仅以 2 / 3 机训练，迁移到 4 机

原始出处　Seeing Together v3 · Tab. 4

> ⚠️ **非原基准原协议说明**　训练排除了 4 机样本，仅评 4 机，不能采用主表的全量 AVG。

| 组别 | 模型或配置 | 原文定位 | H均值 | I均值 | H-T1 | H-T2 | H-T3 | H-T4 | I-T1 | I-T2 | I-T3 | I-T4 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | SFT (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 52.30 | 47.18 | 18.84 | 62.39 | 41.81 | 58.24 | 15.00 | 63.44 | 37.08 | 48.24 |
| 专用 / 适配 | SFT (Qwen3-VL-8B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 52.09 | 52.22 | 22.03 | 60.65 | 41.30 | 58.68 | 41.67 | 57.71 | 45.42 | 53.85 |
| 专用 / 适配 | SFT (InternVL3-8B) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 58.23 | 54.91 | 29.86 | 69.49 | 47.32 | 62.81 | 45.00 | 66.96 | 42.92 | 56.09 |
| 专用 / 适配 | EgoRAG (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 46.12 | 46.22 | 24.06 | 48.41 | 37.54 | 54.12 | 53.33 | 54.19 | 39.17 | 45.35 |
| 专用 / 适配 | EgoRAG (Qwen3-VL-8B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 46.24 | 40.31 | 22.32 | 47.17 | 39.86 | 53.97 | 21.67 | 38.77 | 47.50 | 39.90 |
| 专用 / 适配 | EgoRAG (InternVL3-8B) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 48.65 | 44.31 | 19.13 | 53.91 | 39.35 | 56.38 | 26.67 | 59.47 | 35.42 | 43.91 |
| 专用 / 适配 | TSPO (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 53.63 | 51.35 | 23.33 | 63.19 | 38.19 | 62.83 | 23.33 | 45.00 | 45.00 | 58.64 |
| 专用 / 适配 | TSPO (Qwen3-VL-8B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 48.71 | 44.83 | 20.87 | 51.81 | 40.58 | 56.82 | 11.67 | 57.27 | 44.17 | 43.75 |
| 专用 / 适配 | TSPO (InternVL3-8B) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 49.80 | 50.04 | 20.58 | 56.96 | 39.71 | 56.72 | 18.33 | 59.47 | 43.33 | 52.24 |
| 专用 / 适配 | SG-CoR (Qwen2.5-VL-7B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | 63.56 | 66.20 | <u>50.14</u> | 70.94 | 51.81 | <u>68.79</u> | <u>71.67</u> | 66.96 | 51.25 | <u>71.15</u> |
| 专用 / 适配 | SG-CoR (Qwen3-VL-8B-Instruct) | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | <u>64.11</u> | <u>67.33</u> | 48.12 | <u>71.59</u> | **54.57** | 68.20 | 66.67 | <u>68.72</u> | **56.67** | 70.99 |
| 专用 / 适配 | **SG-CoR (InternVL3-8B)** | [CoopSR Tab. 4](<https://arxiv.org/html/2605.18431v3#S5.T4>) | **64.79** | **69.33** | **51.59** | **72.39** | <u>53.48</u> | **69.53** | **81.67** | **70.48** | <u>55.42</u> | **73.08** |

表注　N 是机器人数量，T 是问题难度层级。比较不同骨干在未见团队规模上的泛化。

<a id="t2d"></a>

#### Table 2d　随机丢失一路机器人视频

原始出处　Seeing Together v3 · Tab. 8

> ⚠️ **非原基准原协议说明**　只在推理时随机移除一路机器人视频。不能用跨队伍大小的平均准确率替代同题丢路实验。

| 组别 | 模型或配置 | 原文定位 | H-T1 | H-T2 | H-T3 | H-T4 | H均值 | I-T1 | I-T2 | I-T3 | I-T4 | I均值 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | SG-CoR · Robot Dropout | [CoopSR Tab. 8](<https://arxiv.org/html/2605.18431v3#A1.T8>) | 31.69 | 58.29 | 44.10 | 59.74 | 53.29 | 48.89 | 52.38 | 43.31 | 48.64 | 48.35 |
| 专用 / 适配 | SG-CoR | [CoopSR Tab. 8](<https://arxiv.org/html/2605.18431v3#A1.T8>) | 55.36 | 78.72 | 59.36 | 74.94 | 70.55 | 74.44 | 71.88 | 58.36 | 74.63 | 70.82 |

表注　同一个 SG-CoR。丢失一路后，Habitat / iGibson 分别下降 17.26 / 22.47 个百分点。模型可能失去解题必需证据。

<a id="t2e"></a>

#### Table 2e　角色、视觉与位姿监督消融

原始出处　Seeing Together v3 · Tab. 10

> ⚠️ **非原基准原协议说明**　按模块干预。移除视觉、角色或训练时位姿 token 会改变可用信息或监督，单列对照。

| 组别 | 模型或配置 | 原文定位 | H-N2 | H-N3 | H-N4 | H均值 | I-N2 | I-N3 | I-N4 | I均值 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | w/o role token | [CoopSR Tab. 10](<https://arxiv.org/html/2605.18431v3#A1.T10>) | 72.55 | 62.98 | 59.32 | 64.75 | 60.38 | 65.14 | 63.16 | 62.88 |
| 专用 / 适配 | w/o visual token | [CoopSR Tab. 10](<https://arxiv.org/html/2605.18431v3#A1.T10>) | 33.37 | 47.42 | 48.24 | 43.28 | 35.68 | 45.36 | 45.70 | 42.28 |
| 专用 / 适配 | w/o pose token (training) | [CoopSR Tab. 10](<https://arxiv.org/html/2605.18431v3#A1.T10>) | 72.15 | 63.06 | 59.42 | 64.69 | 59.93 | 64.85 | 62.47 | 62.40 |
| 专用 / 适配 | SG-CoR | [CoopSR Tab. 10](<https://arxiv.org/html/2605.18431v3#A1.T10>) | 78.26 | 67.34 | 66.60 | 70.55 | 72.74 | 69.92 | 69.85 | 70.82 |

表注　使用 Qwen2.5-VL-7B，移除训练位姿后两域均值分别为 64.69% 与 62.40%。表中完整 SG-CoR 测试时也没有真值位姿。

<a id="t2f"></a>

#### Table 2f　训练场景内留出探索轨迹

原始出处　Seeing Together v3 · Tab. 11

> ⚠️ **非原基准原协议说明**　更改场景划分。见过场景的测试只和同划分 SFT 比较。

| 组别 | 模型或配置 | 原文定位 | H-N2 | H-N3 | H-N4 | H均值 | I-N2 | I-N3 | I-N4 | I均值 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | SFT | [CoopSR Tab. 11](<https://arxiv.org/html/2605.18431v3#A1.T11>) | <u>61.83</u> | <u>61.03</u> | <u>55.69</u> | <u>59.43</u> | <u>53.42</u> | <u>67.61</u> | <u>53.95</u> | <u>58.18</u> |
| 专用 / 适配 | **SG-CoR** | [CoopSR Tab. 11](<https://arxiv.org/html/2605.18431v3#A1.T11>) | **76.08** | **66.47** | **63.46** | **68.46** | **70.07** | **73.38** | **62.34** | **68.41** |

表注　每个场景有 15 次探索，留出 3 次测试。主表在未见场景上评估，此处检验同场景下的新轨迹。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b3"></a>

### 3　MaRiO

**MaRiO: Multi-agent Collaborative Reasoning via Shared Observations in MLLMs**  
NeurIPS 2026 E&D · CCF A（按会议）  
[论文](<https://arxiv.org/abs/2611.10344>) · [项目](<https://omarftt.github.io/MaRiO-page/>) · [仓库](<https://github.com/devvansh1997/MaRIO-Benchmark>) · [数据](<https://huggingface.co/datasets/mariobench2026/MaRiO>) · [OpenReview](<https://api2.openreview.net/notes/search?term=%22MaRiO%3A%20Multi-agent%20Collaborative%20Reasoning%20via%20Shared%20Observations%20in%20MLLMs%22&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/139083>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。2–3 个主体看到不同区域。推理端可同时看各视图，没有强制语言通信。 |
| 输入、输出与几何 | JSONL + 按主体排序的 RGB + 四个选项 → A–D。原表不给共享外参或深度，不能把训练外的辅助视图当原输入。 |
| 实测 | 🔓 完全开源 · ❌ 无训练集。HF 有 22 个 test Parquet 分片，抽读首片 PAR1 文件头。仓库有转换、标注器及推理脚本。共 3,255 题。 |
| 发布快照 | GitHub `a64bd3c58c61` · HF `be2cebd92126` |
| 原表最优或参照 | Gemini-2.5-Pro 55.7% Overall · 56.7% Avg. |
| 复现局限 | 同名游戏或同名模型的 MaRiO 结果均排除。 |
| 建议切入 | 按相对位置和遮挡分桶，比较交换图序前后的答题一致率。新增指标单列，主表仍按全部题计算。 |

**代码核查**　Qwen 示例将 image_paths 顺序展开为图像消息，再附题面。提供 video_path 时会加入插值视频和提示。表 3 只取未添加视频的设置。  
[Qwen 输入](<https://raw.githubusercontent.com/devvansh1997/MaRIO-Benchmark/main/benchmark/Qwen/infer_qwen_greedy_updated.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2611.10344>)

未核到有可归属原文分数的外部复测。同名关键词命中较多。以 Shared Observations 和作者仓库交叉过滤后，未核到外部数字。

**表格索引**　[3 无共享外参 · 2–3 主体零样本四选一](#t3)（同表） · [3b 分层人类参照](#t3b)（不合排） · [3c 距离题 · 估计深度干预](#t3c)（不合排） · [3d 限定两主体 · RGB 与深度输入](#t3d)（不合排） · [3e 额外生成中间视角](#t3e)（不合排） · [3f 增加干扰选项](#t3f)（不合排）

<a id="t3"></a>

#### Table 3　无共享外参 · 2–3 主体零样本四选一

原始出处　MaRiO · Tab. 2

| 组别 | 模型或配置 | 原文定位 | Ego | Nav | Dist | Occ | Rel | Overall | Avg. |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT 4o | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 26.4 | 41.8 | 43.7 | 51.1 | 34.1 | 38.3 | 39.4 |
| 闭源零样本 | GPT 5.1 | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | <u>32.3</u> | 43.9 | 47.4 | <u>53.6</u> | <u>55.9</u> | <u>45.2</u> | <u>46.6</u> |
| 闭源零样本 | Gemini-2.5-Flash | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 31.2 | <u>44.7</u> | 46.9 | 49.4 | 46.3 | 42.8 | 43.7 |
| 闭源零样本 | **Gemini-2.5-Pro** | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | **49.5** | **52.1** | **58.4** | **60.3** | **63.4** | **55.7** | **56.7** |
| Open-Source Zero-Shot · Spatial | Spatial-MLLM-4B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 28.8 | 32.5 | 45.2 | 40.6 | 37.4 | 35.9 | 36.9 |
| Open-Source Zero-Shot · Spatial | VST-7B-RL | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 28.3 | 32.8 | 41.6 | 38.9 | 38.3 | 35.1 | 36.0 |
| Open-Source Zero-Shot · Spatial | VLM-3R-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 31.4 | 32.9 | 44.4 | 40.8 | 44.0 | 37.7 | 38.7 |
| 开放零样本 | Qwen2-VL-2B-Instruct | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 29.0 | 36.1 | 45.6 | 44.1 | 39.2 | 37.8 | 38.8 |
| 开放零样本 | Qwen2-VL-7B-Instruct | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 31.4 | 40.2 | <u>49.8</u> | 49.5 | 45.3 | 42.0 | 43.2 |
| 开放零样本 | Qwen2.5-VL-3B-Instruct | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 31.3 | 40.1 | 46.7 | 45.6 | 43.4 | 40.8 | 41.4 |
| 开放零样本 | Qwen2.5-VL-7B-Instruct | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 30.6 | 32.7 | 47.5 | 49.3 | 42.9 | 38.9 | 40.6 |
| 开放零样本 | LLaVa-onevision-qwen2-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 30.0 | 37.0 | 45.6 | 45.9 | 41.9 | 39.0 | 40.1 |
| 开放零样本 | LLaVA-Video-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 25.6 | 31.3 | 40.5 | 36.5 | 32.7 | 32.6 | 33.3 |
| 开放零样本 | LLaVA-NeXT-Video-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 24.5 | 29.5 | 39.8 | 34.7 | 37.5 | 32.4 | 33.2 |
| 开放零样本 | InternVL3-2B | [MaRiO Tab. 7 †](<https://arxiv.org/html/2611.10344v1#A2.T7>) | 29.2 | 32.9 | 37.9 | 39.7 | 33.6 | 34.0 | 34.6† |
| 开放零样本 | InternVL3-8B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 23.9 | 34.5 | 46.9 | 44.3 | 40.7 | 36.7 | 38.1 |
| 开放零样本 | MiniCPM-V-2.6 | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 27.1 | 30.4 | 48.3 | 44.8 | 38.8 | 36.4 | 37.9 |
| 开放零样本 | Molmo-7B-D | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 25.3 | 37.7 | 32.0 | 36.0 | 31.2 | 32.3 | 32.4 |
| 开放零样本 | mPLUG-Owl3-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 27.5 | 37.7 | 42.2 | 42.9 | 38.3 | 36.9 | 37.7 |
| 开放零样本 | VILA1.5-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 28.1 | 32.5 | 41.3 | 39.7 | 37.5 | 34.9 | 35.8 |
| 开放零样本 | Ovis2.5-9B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 27.1 | 41.7 | 49.0 | 53.2 | 42.5 | 41.2 | 42.7 |
| 开放零样本 | Oryx-7B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 24.3 | 30.8 | 32.8 | 32.0 | 29.7 | 29.6 | 29.9 |
| 开放零样本 | Phi-3.5-Vision-Instruct-4B | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 27.3 | 31.9 | 36.6 | 37.2 | 31.4 | 32.3 | 32.9 |

表注　Ego / Nav / Dist / Occ / Rel 依次为自运动、导航、距离、遮挡、相对位置。Overall 按题，Avg. 按五类宏平均。† InternVL3-2B 的 Avg. 用附录表 7 勘误 34.6，原表 2 写 34.7。

<a id="t3b"></a>

#### Table 3b　分层人类参照

原始出处　MaRiO · Tab. 2 + 参与者说明

> ⚠️ **非原基准原协议说明**　分层抽样与机器全量结果分列。

| 组别 | 模型或配置 | 原文定位 | Ego | Nav | Dist | Occ | Rel | Overall | Avg. |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 人类 | Human Evaluators | [MaRiO Tab. 2](<https://arxiv.org/html/2611.10344v1#S3.T2>) | 64.7 | 68.8 | 86.7 | 77.8 | 68.8 | 73.2 | 73.3 |

表注　受试者基线只覆盖 97 题。表 3 的 81 题分析还使用另一口径。

<a id="t3c"></a>

#### Table 3c　距离题 · 估计深度干预

原始出处　MaRiO · Tab. 5

> ⚠️ **非原基准原协议说明**　从全量五类改为距离子集，另给深度，且每个模型的分母不同。仅作行内比较。

| 组别 | 模型或配置 | 原文定位 | RGB | +Depth | Δ(pp) | 配对题数 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Gemini-2.5-Pro | [MaRiO Tab. 5](<https://arxiv.org/html/2611.10344v1#A2.T5>) | 61.9 | 48.3 | -13.6 | 470 |
| 干预 | Qwen2.5-VL-7B | [MaRiO Tab. 5](<https://arxiv.org/html/2611.10344v1#A2.T5>) | 53.2 | 39.8 | -13.3 | 472 |
| 干预 | LLaVA-OneVision-7B | [MaRiO Tab. 5](<https://arxiv.org/html/2611.10344v1#A2.T5>) | 49.7 | 47.1 | -2.6 | 467 |
| 干预 | LLaVA-NeXT-Video-7B | [MaRiO Tab. 5](<https://arxiv.org/html/2611.10344v1#A2.T5>) | 46.2 | 46.8 | +0.6 | 472 |

表注　配对题目必须在两种输入下均有有效回答。Δ 沿用原表未舍入前的差值。

<a id="t3d"></a>

#### Table 3d　限定两主体 · RGB 与深度输入

原始出处　MaRiO · Tab. 6

> ⚠️ **非原基准原协议说明**　只测两人子集。SpatialBot 接收深度，其他模型只看 RGB，各组单独展示且不排名。

| 组别 | 模型或配置 | 原文定位 | Ego | Nav | Dist | Occ | Rel | Overall |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| RGB | LLaVA-OneVision-7B | [MaRiO Tab. 6](<https://arxiv.org/html/2611.10344v1#A2.T6>) | 30.4 | 36.4 | 49.8 | 47.8 | 43.2 | 40.5 |
| RGB | Gemini-2.5-Flash | [MaRiO Tab. 6](<https://arxiv.org/html/2611.10344v1#A2.T6>) | 31.3 | 44.6 | 51.5 | 50.3 | 46.3 | 44.1 |
| RGB + Depth | SpatialBot | [MaRiO Tab. 6](<https://arxiv.org/html/2611.10344v1#A2.T6>) | 27.1 | 24.6 | 37.1 | 42.0 | 41.3 | 33.2 |

表注　两人子集覆盖 2,590 题，三人 665 题未参与。不同底座和不同模态同时变化，不能据此推断深度无效。

<a id="t3e"></a>

#### Table 3e　额外生成中间视角

原始出处　MaRiO · Tab. 4 / 7

> ⚠️ **非原基准原协议说明**　额外给过渡视角或视频，部分模型还要更改提示。对照本模型的原始输入，不作为新的原协议成绩。

| 组别 | 模型或配置 | 原文定位 | Ego | Nav | Dist | Occ | Rel | Overall | Avg. | ΔOverall(pp) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 干预 | VST-7B-RL | [MaRiO Tab. 4](<https://arxiv.org/html/2611.10344v1#S5.T4>) | 29.0 | 35.4 | 25.0 | 36.1 | 41.5 | 33.2 | 33.4 | -1.9 |
| 干预 | VLM-3R-7B | [MaRiO Tab. 4](<https://arxiv.org/html/2611.10344v1#S5.T4>) | 31.9 | 32.6 | 43.8 | 39.4 | 46.0 | 37.8 | 38.7 | +0.1 |
| 干预 | LLaVA-Video-7B | [MaRiO Tab. 4](<https://arxiv.org/html/2611.10344v1#S5.T4>) | 24.7 | 32.9 | 40.2 | 33.6 | 35.6 | 32.9 | 33.4 | +0.3 |
| 干预 | Qwen2.5-VL-7B | [MaRiO Tab. 4](<https://arxiv.org/html/2611.10344v1#S5.T4>) | 30.6 | 33.3 | 45.2 | 53.8 | 46.8 | 40.0 | 41.9 | +1.1 |
| 干预 | Phi-3.5-Vision-Instruct-4B | [MaRiO Tab. 7](<https://arxiv.org/html/2611.10344v1#A2.T7>) | 28.4 | 34.4 | 38.7 | 39.2 | 34.1 | 34.3 | 35.0 | +2.0 |
| 干预 | VILA1.5-7B | [MaRiO Tab. 7](<https://arxiv.org/html/2611.10344v1#A2.T7>) | 27.5 | 36.7 | 41.1 | 44.2 | 43.8 | 37.6 | 38.6 | +2.7 |
| 干预 | InternVL3-2B | [MaRiO Tab. 7](<https://arxiv.org/html/2611.10344v1#A2.T7>) | 30.4 | 31.2 | 45.5 | 38.0 | 35.6 | 35.4 | 36.1 | +1.4 |

表注　先重建场景、插值相机，再用扩散模型生成过渡视频或帧。末列为作者报告的相对原始 RGB 输入的百分点变化。Qwen2.5-VL-7B 的遮挡项增加 4.5 个百分点，距离项下降 2.3 个百分点。

<a id="t3f"></a>

#### Table 3f　增加干扰选项

原始出处　MaRiO · Tab. 10–12

> ⚠️ **非原基准原协议说明**　只取 600 个问题并改变选项数。即使四选一列也只覆盖这个子集。

| 组别 | 模型或配置 | 原文定位 | 4选1 | 6选1 | 8选1 |
| --- | --- | --- | ---: | ---: | ---: |
| 干预 | Gemini-2.5-Flash | [MaRiO Tab. 10](<https://arxiv.org/html/2611.10344v1#A3.T10>) | 41.33 | 30.50 | 24.50 |
| 干预 | LLaVA-OneVision-7B | [MaRiO Tab. 11](<https://arxiv.org/html/2611.10344v1#A3.T11>) | 40.33 | 27.00 | 21.33 |
| 干预 | Qwen2.5-VL-7B | [MaRiO Tab. 12](<https://arxiv.org/html/2611.10344v1#A3.T12>) | 39.67 | 26.50 | 26.00 |

表注　保留同一模型、相同子集的 Overall。随机正确率随候选数变化，按列读数，不能将差值全部归因于新干扰项的几何难度。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b4"></a>

### 4　CommCP / MM-EQA

**CommCP: Efficient Multi-Agent Coordination via LLM-Based Communication with Conformal Prediction**  
ICRA 2026 · CCF B · DOI `10.1109/icra57385.2026.11696967`  
[论文](<https://arxiv.org/abs/2602.06038>) · [项目](<https://comm-cp.github.io>) · [仓库](<https://github.com/tasl-lab/CommCP>) · [题库 CSV](<https://raw.githubusercontent.com/tasl-lab/CommCP/main/data_explore/questions_50.csv>) · [出版记录](<https://api.openalex.org/works/W7128041204>) · [曲线图 3](<https://arxiv.org/html/2602.06038v1/Fig3.png>) · [问答源码](<https://raw.githubusercontent.com/tasl-lab/CommCP/HEAD/explore_gym/lm_agent.py>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | EQA · N 独立大脑。2 台机器人各自探索并传消息，另有 3 机扩展。保形校准筛选相关物体，可共享答案。 |
| 输入、输出与几何 | 局部 RGB-D、位姿、问题与选项 → 语义地图、航点、对象消息和最终选项。Prismatic-VLM-13B + Llama-3-8B-Instruct。 |
| 实测 | ⚠️ 标注开源 · 需仿真 · ❌ 无训练集。需另配 Habitat 与 HM3D。questions_50.csv 实读 300 行、50 个 scene × floor 组合，论文写 70 场景 420 题，另有 20 个校准场景。 初始位姿表文件名与默认配置不同，50 组键可匹配。 |
| 发布快照 | GitHub `80f76078d72a` |
| 原表最优或参照 | CommCP SR 0.68 @ NTC 0.4 · 固定点 |
| 复现局限 | 公开题库 300 题中有 2 条真值含额外字符。分数按论文 420 题的明确读数保留，同预算全榜未核实。 |
| 建议切入 | 先固定 SR@NTC=0.4，记录通信量与无效探索步数。在 300 题公开版本上独立复测，不声称复现 420 题。 |

**代码核查**　run_multi_vlm_exp.py 默认每机 3 题，输入含 question、choices。lm_agent.py 用当前 RGB 分别获得选项概率与 Yes / No 置信度。配置要求 init_poses_50.csv，公开文件名为 scene_init_poses.csv，后者 1,015 行覆盖题库全部 50 个 scene_floor 键。先对齐路径、坐标与随机种子。explore.sh 的默认索引参数为 25–49，不能直接等同全量评测。 按 CSV 数据行从 1 起计，第 172 条（00170，楼层 0）与第 211 条（00204，楼层 2）的 answer 分别为 “B'” 和 “B s”。代码直接判断 pred_token 与原始答案是否相等。应保存原表，核对标注后再另报清洗版，不能直接改成 B。  
[主程序](<https://raw.githubusercontent.com/tasl-lab/CommCP/main/run_multi_vlm_exp.py>) · [代理问答](<https://raw.githubusercontent.com/tasl-lab/CommCP/HEAD/explore_gym/lm_agent.py>) · [位姿表](<https://raw.githubusercontent.com/tasl-lab/CommCP/main/data_explore/scene_init_poses.csv>) · [启动示例](<https://raw.githubusercontent.com/tasl-lab/CommCP/80f76078d72ae24b5d0923366ad1ee05573e3af8/explore.sh>) · [300 题](<https://raw.githubusercontent.com/tasl-lab/CommCP/main/data_explore/questions_50.csv>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2602.06038>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7128041204&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/icra57385.2026.11696967?fields=title,citationCount,citations.title>)

未核到有可归属原文分数的外部复测。ConEQsA 讨论并发问题调度。不同队伍、题库或导航成功率不能代替 MM-EQA 的 SR–NTC 曲线。

**表格索引**　[4 两机闭环 · SR 与 NTC 的正文读数](#t4)（只列读数）

<a id="t4"></a>

#### Table 4　两机闭环 · SR 与 NTC 的正文读数

原始出处　CommCP · Fig. 3(a) / §V-D

| 组别 | 模型或配置 | 原文定位 | SR↑ | NTC↓ |
| --- | --- | --- | ---: | ---: |
| 专用 / 适配 | CommCP | [CommCP Fig. 3a](<https://arxiv.org/html/2602.06038v1#S4.F3>) | 0.68 | 0.4 |
| 参照 | MMFBE | [CommCP Fig. 3a](<https://arxiv.org/html/2602.06038v1#S4.F3>) | 0.65 | 0.8 |
| 参照 | MMEuC | [CommCP Fig. 3a](<https://arxiv.org/html/2602.06038v1#S4.F3>) | — | — |

表注　SR 是已答对任务所占比例。NTC 含运动与发消息时间，默认速度 1 m/s、每秒 1 条消息。两个读数的预算不同，不能按 SR 差值排名。未逐点报告的基线值留空。 公开 CSV 第 172、211 条的真值含额外字符。按选项中排除占位项的计数，129 题有 2 个有效选项、5 题有 3 个、166 题有 4 个。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b5"></a>

### 5　OpenMAMS / LAQA

**Memory in the Sky: Low-Altitude Question Answering with Multi-Agent Memory Aggregation**  
IEEE TCOM 2026 已接收 · CCF B · DOI `10.1109/tcomm.2026.3763638`  
[论文](<https://arxiv.org/abs/2609.35431>) · [项目](<https://siat-invs.github.io/OpenMAMS-project/>) · [仓库](<https://github.com/SIAT-INVS/OpenMAMS>) · [PMAS](<https://raw.githubusercontent.com/SIAT-INVS/OpenMAMS/main/dataset/PMAS/README.md>) · [出版记录](<https://api.openalex.org/works/W7214702416>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | EQA · N 端 + 1 地面端。多机形成候选记忆。地面站选择上传者并分配功率，最后由共享检索器和 LLM 作答。 |
| 输入、输出与几何 | 图像、轨迹、时间与信道约束 → 描述、记忆检索、存在性或位置答案。PMAS 使用 Qwen3-VL-8B、Mxbai 嵌入和 Qwen3-30B。 |
| 实测 | ⚠️ 部分开源 · PMAS · ❌ 无公开训练划分。仓库有 PMAS 三机记忆库、20 题、地图、检索与 QA。README 明示未含记忆估值、GAE 和 MemCen 优化实现。CARLA 另配。 |
| 发布快照 | GitHub `6d3864179b00` |
| 原表最优或参照 | MemCen 92.4% / 84.0% / 88.50% · Town04 / Town05 / PMAS |
| 复现局限 | PMAS 存在题的真值全为 YES，需单看定位表现。仿真、实机回放与模型消融分开记录。 |
| 建议切入 | 先在 PMAS 固定问题与信道种子，比较全传、随机和按相似度上传。复现优化前分别报告链路速率和答题收益。 |

**代码核查**　逐项检查 PMAS 的 questions.json，10 道 exact 的真值全部为 YES，恒答 YES 即能拿满该分项。另 10 道 where 的 threshold_m 均为 1，覆盖脚本默认值 50。以 XY 欧氏距离判定，作者注明 COLMAP 尺度未做米制标定。应分别报告两类得分及位置误差。  
[20 题](<https://raw.githubusercontent.com/SIAT-INVS/OpenMAMS/HEAD/dataset/PMAS/qa/questions.json>) · [评分器](<https://raw.githubusercontent.com/SIAT-INVS/OpenMAMS/main/multi_agent_question_answering/multi_agent_qa/evaluation.py>) · [坐标说明](<https://raw.githubusercontent.com/SIAT-INVS/OpenMAMS/main/dataset/PMAS/README.md>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2609.35431>)

未核到有可归属原文分数的外部复测。未核到外部论文同时指明 Town04、Town05 或 PMAS 与可析出的 QA 正确率。

**表格索引**　[5 Town04 · 10 机、总功率 300 mW](#t5)（同表） · [5b Town05 动态场景](#t5b)（单列） · [5c PMAS 三机实采与链路回放](#t5c)（单列） · [5d Town05 · 每架固定翼的帧负载](#t5d)（不合排） · [5e PMAS · 替换视觉模型 · 20 题](#t5e)（不合排） · [5f PMAS · 替换回答模型和嵌入 · 30 题](#t5f)（不合排）

<a id="t5"></a>

#### Table 5　Town04 · 10 机、总功率 300 mW

原始出处　Memory in the Sky v2 · Tab. III

| 组别 | 模型或配置 | 原文定位 | QA(%) | ΣGAE | 入选机数 | 总速率(Mbps) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 专用 / 适配 | ComCen | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | 65.6 | 10.2 | 4.1 | **74.70** |
| 专用 / 适配 | SenCen | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | 88.6 | <u>19.9</u> | 8.1 | 25.48 |
| 专用 / 适配 | FairCen | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | 46.0 | 2.5 | 1.0 | 21.46 |
| 专用 / 适配 | Greedy | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | <u>89.8</u> | 17.3 | 4.4 | <u>44.56</u> |
| 专用 / 适配 | Remember | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | 41.0 | — | — | — |
| 专用 / 适配 | **MemCen** | [OpenMAMS Tab. III](<https://arxiv.org/html/2609.35431v2#S5.T3>) | **92.4** | **20.7** | 7.4 | 24.31 |

表注　初始地面记忆来自随机 5 机。以 QA 为主指标。总速率最高的 ComCen 在问答上落后，优化传输量不能代替评估答题价值。

<a id="t5b"></a>

#### Table 5b　Town05 动态场景

原始出处　Memory in the Sky v2 · Tab. V

> ⚠️ **非原基准原协议说明**　Town05 动态场景改变了场景或平台，单独解读。

| 组别 | 模型或配置 | 原文定位 | QA(%) | ΣQoM | 入选机数 | 总速率(Mbps) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 专用 / 适配 | Remember | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | 33.0 ± 14.9 | 0.000 ± 0.000 | 0.00 ± 0.00 | 0.00 ± 0.00 |
| 专用 / 适配 | FairCen | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | 33.0 ± 14.9 | 0.000 ± 0.000 | 0.00 ± 0.00 | 31.06 ± 0.29 |
| 专用 / 适配 | ComCen | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | 59.0 ± 16.5 | 1.505 ± 0.544 | 4.00 ± 0.00 | **369.10 ± 0.29** |
| 专用 / 适配 | SenCen | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | 71.0 ± 15.2 | 2.435 ± 0.509 | 7.00 ± 0.00 | <u>289.84 ± 0.22</u> |
| 专用 / 适配 | SemCom | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | <u>79.0 ± 16.5</u> | <u>2.770 ± 0.540</u> | 7.80 ± 0.41 | 230.18 ± 25.07 |
| 专用 / 适配 | **MemCen** | [OpenMAMS Tab. V](<https://arxiv.org/html/2609.35431v2#S5.T5>) | **84.0 ± 10.5** | **2.775 ± 0.454** | 6.70 ± 0.73 | 285.91 ± 0.29 |

表注　20 次随机试验，原样保留均值和离散量。另一个城市场景和负载设定，不与 Town04 汇总。

<a id="t5c"></a>

#### Table 5c　PMAS 三机实采与链路回放

原始出处　Memory in the Sky v2 · Tab. VII

> ⚠️ **非原基准原协议说明**　PMAS 三机实采与链路回放改变了场景或平台，单独解读。

| 组别 | 模型或配置 | 原文定位 | QA(%) | Yes/No | Where | ΣQoM | 上传次数 | 总速率(Mbps) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | Remember | [OpenMAMS Tab. VII](<https://arxiv.org/html/2609.35431v2#S6.T7>) | 45.25 ± 4.32 | 50.5 | 40.0 | 0.000 | 0.00 | — |
| 专用 / 适配 | SenCen | [OpenMAMS Tab. VII](<https://arxiv.org/html/2609.35431v2#S6.T7>) | <u>76.50 ± 8.67</u> | <u>83.5</u> | <u>69.5</u> | <u>0.640</u> | 1.90 | 36.53 |
| 专用 / 适配 | ComCen | [OpenMAMS Tab. VII](<https://arxiv.org/html/2609.35431v2#S6.T7>) | 61.50 ± 12.05 | 71.0 | 52.0 | 0.320 | 1.15 | **36.68** |
| 专用 / 适配 | FairCen | [OpenMAMS Tab. VII](<https://arxiv.org/html/2609.35431v2#S6.T7>) | 62.00 ± 12.19 | 72.5 | 51.5 | 0.310 | 1.30 | <u>36.63</u> |
| 专用 / 适配 | **MemCen** | [OpenMAMS Tab. VII](<https://arxiv.org/html/2609.35431v2#S6.T7>) | **88.50 ± 4.50** | **98.0** | **79.0** | **0.990** | 1.90 | 25.65 |

表注　20 次随机试验，原样保留均值和离散量。20 道题包括存在与定位各 10 题。视频真实采集，信道采用抽样回放，不是在线空口端到端实测。 公开真值中的存在题全为 YES，定位阈值为 1 个未标定的 COLMAP 单位。

<a id="t5d"></a>

#### Table 5d　Town05 · 每架固定翼的帧负载

原始出处　Memory in the Sky v2 · Tab. VI

> ⚠️ **非原基准原协议说明**　改变采集和传输负载。93.0% 属于较轻负载，不能据此改写表 5b 的 84.0%。

| 组别 | 模型或配置 | 原文定位 | QA(%) | ΣQoM | 入选机数 | 总速率(Mbps) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | MemCen · 1,000 帧 | [OpenMAMS Tab. VI](<https://arxiv.org/html/2609.35431v2#S5.T6>) | 93.0 ± 9.8 | 3.390 ± 0.409 | 9.00 ± 0.00 | 184.87 ± 0.03 |
| 干预 | MemCen · 1,500 帧 | [OpenMAMS Tab. VI](<https://arxiv.org/html/2609.35431v2#S5.T6>) | 89.0 ± 12.1 | 3.185 ± 0.627 | 8.45 ± 0.83 | 244.66 ± 4.14 |
| 干预 | MemCen · 2,000 帧 | [OpenMAMS Tab. VI](<https://arxiv.org/html/2609.35431v2#S5.T6>) | 84.0 ± 10.5 | 2.775 ± 0.454 | 6.70 ± 0.73 | 285.91 ± 0.29 |

表注　多旋翼每架固定 1,000 帧。固定翼任务量增大时，选中机器数减少，适合比较不同带宽与上传量对回答的影响。

<a id="t5e"></a>

#### Table 5e　PMAS · 替换视觉模型 · 20 题

原始出处　Memory in the Sky v2 · Tab. VIII

> ⚠️ **非原基准原协议说明**　视觉模型容量变化。固定 20 题和检索配置，与 20 轮信道回放的协议不同。

| 组别 | 模型或配置 | 原文定位 | QA(%) | Mean-QoM |
| --- | --- | --- | ---: | ---: |
| 干预 | VLM 4B | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 80.00 | 0.500 |
| 干预 | VLM 8B | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 90.00 | 0.567 |
| 干预 | VLM 32B | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 100.00 | 0.450 |

表注　固定 30B 答题模型和 Mxbai 嵌入，首列为视觉模型规模。检索均固定 top-5。该表的 100% 不表示在线系统每次都能答对。

<a id="t5f"></a>

#### Table 5f　PMAS · 替换回答模型和嵌入 · 30 题

原始出处　Memory in the Sky v2 · Tab. VIII

> ⚠️ **非原基准原协议说明**　另用 30 道绑定源记忆的题目，只比较回答模型及文本向量。

| 组别 | 模型或配置 | 原文定位 | QA(%) | Mean-QoM |
| --- | --- | --- | ---: | ---: |
| 干预 | LLM 4B · Mxbai | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 80.00 | 0.717 |
| 干预 | LLM 4B · BGE | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 86.67 | 0.683 |
| 干预 | LLM 8B · Mxbai | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 90.00 | 0.650 |
| 干预 | LLM 8B · BGE | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 96.67 | 0.617 |
| 干预 | LLM 30B · Mxbai | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 96.67 | 0.517 |
| 干预 | LLM 30B · BGE | [OpenMAMS Tab. VIII](<https://arxiv.org/html/2609.35431v2#S6.T8>) | 100.00 | 0.383 |

表注　视觉端固定 8B，描述保持不变，首列为回答模型规模和嵌入方案。检索均固定 top-5。该表的 100% 不表示在线系统每次都能答对。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b6"></a>

### 6　CoSMIC

**Communicating about Space: Language-Mediated Spatial Integration Across Partial Views**  
arXiv 2026 · TMLR 在审 · 未核到正式录用  
[论文](<https://arxiv.org/abs/2603.27183>) · [仓库](<https://github.com/ankursikarwar/Cosmic>) · [数据](<https://huggingface.co/datasets/mair-lab/Cosmic>) · [审稿状态](<https://api2.openreview.net/notes/search?term=%22Communicating%20about%20Space%3A%20Language-Mediated%20Spatial%20Integration%20Across%20Partial%20Views%22&limit=10>) · [原图 5a](<https://arxiv.org/html/2603.27183v2/img/bootstrap_confidence_intervals_barplot_finall.png>) · [原图 5b](<https://arxiv.org/html/2603.27183v2/img/bootstrap_ci_human_subset_barplot_with_avg_finall.png>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 2 独立大脑。Answerer 和 Helper 各看一张私有图，最多 10 轮自然语言，无图像或隐藏状态交换。 |
| 输入、输出与几何 | 两路互补 RGB，各有对话史，由 Answerer 单独作答。四类四选一，认知地图为二选一且含候选地图，无共享位姿或深度。 |
| 实测 | 🔓 完全开源 · ❌ 无训练集。五个任务目录均有 JSON 与 test Parquet。899 个房间场景、1,250 题。仓库含双主体及单模型脚本，下载脚本要求 HF token。 |
| 发布快照 | GitHub `8ffef02d9c4c` · HF `68d17ec08234` |
| 原表最优或参照 | Gemini-3-Pro-Thinking 71.64% |
| 复现局限 | VDrop 让一个模型同时看两图且只评四项，不能替换对话榜。 |
| 建议切入 | 固定 2 / 4 / 10 轮和每轮字数，先交换锚点再交换相对方向。另设双图集中上界，逐题对比重复计数。 |

**代码核查**　TwoAgentConv 保留 Answerer、Helper 两个独立上下文，认知地图题有 global_map_image 时给 Answerer 初始化地图。SingleBothViews 才能直接看到两路图。max_num_turns 是轮次上限，单轮可含双方消息，不能等同于总消息条数。  
[角色与视野](<https://raw.githubusercontent.com/ankursikarwar/Cosmic/main/src/conversation.py>) · [对话循环](<https://raw.githubusercontent.com/ankursikarwar/Cosmic/main/main.py>)

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2603.27183>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7147130834&per_page=150&select=id,title,doi,publication_date>)

#### 2026-05-26　VDrop　·　[Table 6c](#t6c)

**How and What to Imagine? Visual Thinking in Unified Multimodal Models for Cross-View Spatial Reasoning**  
EMNLP 2026 主会 · 方法 · [arXiv 2605.27310](<https://arxiv.org/abs/2605.27310>) · [Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) · [GitHub](<https://github.com/MyLittleChange/VDrop>) · [会议 / 项目 / 模型](<https://aclanthology.org/2026.emnlp-main.1404/>)

- **方法与底座**　BAGEL 同时读取两张图，先生成全景、点匹配或俯视中间表示，再用视觉丢弃训练。
- **协议**　单模型、四类任务、同域训练，省去认知地图。与双主体私有视野不同。
- **读数**　点匹配 85.4 → 85.3，全景 85.2 → 84.0，俯视 84.3 → 83.1，均为四项 ID 均值。

**表格索引**　[6 两方对话 · 1,250 题](#t6)（同表） · [6b CoSMIC-Human · 250 题](#t6b)（不合排） · [6c VDrop · 双图集中、四项域内测试](#t6c)（单列） · [6d 隔离视野的代价 · 同文配对](#t6d)（不合排）

<a id="t6"></a>

#### Table 6　两方对话 · 1,250 题

原始出处　CoSMIC v2 · Fig. 5 上 / §5.1

| 组别 | 模型或配置 | 原文定位 | Avg.↑ | 锚点 | 全局计数 | 相对距离 | 相对方向 | 认知地图 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | **Gemini-3-Pro-Thinking** | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | **71.64** | 91.99 | — | — | 46.21 | — |
| 闭源零样本 | Gemini-3-Flash-Thinking | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | <u>67.88</u> | 87.19 | — | 88.00 | — | — |
| 闭源零样本 | Gemini-3-Flash · No Thinking | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | — | 77.78 | — | 76.81 | — | — |
| 闭源零样本 | GPT-5.2 · Thinking | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | — | 76.83 | — | 74.01 | 51.61 | — |
| 闭源零样本 | GPT-5.2 · No Thinking | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | — | 64.34 | — | 58.01 | — | — |
| 开放零样本 | Qwen3-VL-32B-Instruct | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 52.47 | 66.59 | — | — | — | — |
| 开放零样本 | Qwen3-VL-8B-Instruct | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 40.08 | — | — | — | — | — |
| 开放零样本 | InternVL3.5-38B | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 39.45 | — | — | — | — | — |
| 开放零样本 | Gemma-3-12B | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 37.43 | — | — | — | — | — |
| 开放零样本 | InternVL3.5-8B | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 37.39 | — | — | — | — | — |
| 开放零样本 | Gemma-3-27B | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 36.22 | — | — | — | — | — |

表注　两代理各看私图，由 Answerer 发起。论文写至多 10 轮，代码参数 max_num_turns 为 10。正文明确给出 8 个均值和部分分项，其余柱状图不估读。仅对明确均值标名次。开放权重模型重复 4 次、闭源模型重复 2 次，图示为 90% 自举区间。 仅凭图 5 未取得全局计数与认知地图各模型的精确分项。

<a id="t6b"></a>

#### Table 6b　CoSMIC-Human · 250 题

原始出处　CoSMIC v2 · Fig. 5 下

> ⚠️ **非原基准原协议说明**　人类实验只覆盖五分之一的题目。

| 组别 | 模型或配置 | 原文定位 | Avg.↑ | 认知地图 |
| --- | --- | --- | ---: | ---: |
| 闭源零样本 | Gemini-3-Pro-Thinking | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 71.82 | — |
| 人类 | Human–Human | [CoSMIC §5.1 · Fig. 5](<https://arxiv.org/html/2603.27183v2#S5.SS1>) | 95.22 | 94 |

表注　每类抽 50 道题，人类与模型在相同子集上比较。 人类认知地图准确率 94% 来自 §5.1。

<a id="t6c"></a>

#### Table 6c　VDrop · 双图集中、四项域内测试

原始出处　How and What to Imagine? · Tab. 2

> ⚠️ **非原基准原协议说明**　不再隔离两个视野，移除认知地图，并在同域 Infinigen 数据上训练。85.4 不代表多脑对话达到该值。

| 组别 | 模型或配置 | 原文定位 | 锚点 | 计数 | 相对距离 | 相对方向 | ID均值 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | BAGEL · No-Think | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | 86.8 | 82.4 | 67.6 | 85.6 | 80.6 |
| 专用 / 适配 | BAGEL · Text CoT | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | 56.0 | 60.4 | 44.4 | 40.8 | 50.4 |
| 专用 / 适配 | BAGEL · Panoramic | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | <u>93.6</u> | **83.6** | <u>76.4</u> | 87.2 | 85.2 |
| 专用 / 适配 | BAGEL · Panoramic + VDrop | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | 89.2 | 78.8 | 74.8 | <u>93.2</u> | 84.0 |
| 专用 / 适配 | **BAGEL · Point Matching** | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | 92.8 | 81.2 | 73.2 | **94.4** | **85.4** |
| 专用 / 适配 | BAGEL · Point Matching + VDrop | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | 92.8 | 78.8 | **78.0** | 91.6 | <u>85.3</u> |
| 专用 / 适配 | BAGEL · Top-down | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | <u>93.6</u> | <u>83.2</u> | 68.4 | 92.0 | 84.3 |
| 专用 / 适配 | BAGEL · Top-down + VDrop | [VDrop Tab. 2](<https://arxiv.org/html/2605.27310v2#S4.T2>) | **94.4** | 76.8 | 72.0 | 89.2 | 83.1 |

表注　原文 ID 均值只覆盖四项，OOD 列来自其他数据集，不移入此表。VDrop 的收益应分域内和域外判断。

<a id="t6d"></a>

#### Table 6d　隔离视野的代价 · 同文配对

原始出处　CoSMIC v2 · Fig. 6 右 / §5.1

> ⚠️ **非原基准原协议说明**　单模型同时看双图并直接答题，两方私图条件需通过自然语言沟通。仅在本图中按行比较。

| 组别 | 模型或配置 | 原文定位 | 单模型双图 | 两方对话 |
| --- | --- | --- | ---: | ---: |
| 干预 | Qwen3-VL-32B-Instruct | [CoSMIC Fig. 6 / §5.1](<https://arxiv.org/html/2603.27183v2#S5.F6>) | 64.62 | 52.62 |
| 干预 | Gemini-3-Flash-Thinking | [CoSMIC Fig. 6 / §5.1](<https://arxiv.org/html/2603.27183v2#S5.F6>) | 78.38 | 68.07 |

表注　§5.1 对图 6 的文字明确给出双主体 52.62% 与 68.07%，与图 5 的 52.47% 和 67.88% 有差异。作者未在该段说明原因，不做替换或平均。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b7"></a>

### 7　AirGroundBench

**AirGroundBench: How Well Do Multimodal Large Language Models Perceive, Align, Reason, and Act in Air-Ground Embodied Environments?**  
arXiv 2026 · v2 · 未核到正式录用  
[论文](<https://arxiv.org/abs/2606.28049>) · [仓库](<https://github.com/Eighteen-S/AirGroundBench>) · [数据](<https://huggingface.co/datasets/AirGroundBench/AirGroundBench>) · [评测说明](<https://raw.githubusercontent.com/Eighteen-S/AirGroundBench/main/docs/evaluation.md>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。无人机与地面车同步采集。仅考 VQA，不纳入 115 条导航轨迹。 |
| 输入、输出与几何 | image 按 UAV、UGV 排列，按 marks 绘参考框，与问题、四选项一并输入 → 单个字母。metadata 与几何真值仅供评分。 |
| 实测 | 🔓 完全开源 · VQA 题库与评测 · ⚠️ 训练划分未核。12 月 23 日 v2 改题名。仓库 manual / llm / rule_based 分别实读 1,723 / 126 / 44,251 题，共 46,100。图像另在 HF。未见论文场景划分清单。 |
| 发布快照 | GitHub `14d84012a83b` · HF `29e28d820579` |
| 原表最优或参照 | Qwen3.5-Plus 58.38% · 适配组 4B 61.52% |
| 复现局限 | HF 默认 train 是媒体索引。三份题库按生成方式区分，不能当作 train / val / test。 |
| 建议切入 | 以同一题号清单测试单视角和双视角。主表仅报告双视角，额外真值距离或对应关系留在干预实验。 |

**代码核查**　dataset.py 校验四个非空选项和 A–D 真值。parse_multiple_choice 默认仅收一个字母，思考模式要求末行恰有一次 Final Answer 声明。无法解析时无有效选项。  
[题目构造](<https://raw.githubusercontent.com/Eighteen-S/AirGroundBench/main/eval_system/dataset.py>) · [答案解析](<https://raw.githubusercontent.com/Eighteen-S/AirGroundBench/main/eval_system/parser.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.28049>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166534173&per_page=150&select=id,title,doi,publication_date>)

未核到有可归属原文分数的外部复测。空地目标搜索、VLN 的成功率不是该基准 VQA 准确率。原作者外测两套标尺，按目标基准收录。

**表格索引**　[7 v2 · 空地双图 VQA](#t7)（同表） · [7b 域内适配 · 三轮微调](#t7b)（单列） · [7c 移除一种或全部视觉输入](#t7c)（不合排） · [7d 几何真值干预](#t7d)（不合排）

<a id="t7"></a>

#### Table 7　v2 · 空地双图 VQA

原始出处　AirGroundBench v2 · Tab. 2

| 组别 | 模型或配置 | 原文定位 | Avg. | P-Sce | P-Obj | P-Bear | A-Scale | A-Match | A-Dist | R-CF | R-View | R-Loc |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | Gemini-3.1-Pro | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 53.11 | 86.21 | 68.97 | 51.65 | <u>55.48</u> | <u>50.68</u> | **69.44** | <u>50.77</u> | 28.52 | 48.75 |
| 闭源零样本 | Claude-Sonnet-4.6 | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 47.84 | 82.91 | <u>90.04</u> | 54.97 | 49.06 | 28.85 | 53.70 | 44.41 | 39.44 | 56.51 |
| 闭源零样本 | GPT-5.2 | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 47.30 | 92.62 | **93.10** | 51.89 | 44.22 | 47.26 | 48.15 | 44.85 | 30.95 | 40.77 |
| 闭源零样本 | **Qwen3.5-Plus** | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | **58.38** | 92.80 | 86.35 | **72.41** | **58.90** | 45.89 | 66.71 | **52.31** | **50.00** | 57.06 |
| 闭源零样本 | Kimi-K2.5 | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 51.22 | 82.96 | 85.90 | 61.62 | 48.70 | 41.10 | 62.53 | 41.54 | 39.77 | 55.00 |
| 闭源零样本 | Doubao-Seed-2.0-Pro | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | <u>58.24</u> | <u>92.91</u> | 89.50 | 54.87 | 54.11 | **56.85** | 62.96 | 44.88 | 43.94 | **68.75** |
| 闭源零样本 | GLM-4.6V | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 47.70 | **93.38** | 79.09 | 55.16 | 43.84 | 39.04 | 58.00 | 38.46 | 29.89 | <u>57.46</u> |
| 闭源零样本 | Hunyuan-Vision | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 35.81 | 79.26 | 65.78 | 48.61 | 34.25 | 34.93 | 43.52 | 28.87 | 24.07 | 20.53 |
| 闭源零样本 | ERNIE-5.0 | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 47.62 | 89.83 | 78.96 | 61.72 | 41.10 | 50.12 | 58.01 | 37.31 | 27.78 | 45.65 |
| 开放零样本 | Qwen3.5-397B-A17B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 56.08 | 92.83 | 85.94 | 65.07 | 52.05 | 46.58 | <u>68.52</u> | 44.35 | <u>48.15</u> | 56.41 |
| 开放零样本 | Qwen3.5-27B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 53.78 | 92.81 | 79.16 | <u>68.97</u> | 48.95 | 43.15 | 66.95 | 44.76 | 44.78 | 56.30 |
| 开放零样本 | Qwen3-VL-235B-A22B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 45.68 | 89.33 | 82.76 | 62.04 | 44.32 | 37.67 | 62.21 | 34.90 | 25.93 | 40.84 |
| 开放零样本 | Qwen3-VL-8B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 43.78 | 89.68 | 75.86 | 62.42 | 36.30 | 42.47 | 59.26 | 35.15 | 26.98 | 33.75 |
| 开放零样本 | Qwen2.5-VL-7B-Instruct | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 37.16 | 75.55 | 55.17 | 44.83 | 29.83 | 27.89 | 37.96 | 43.08 | 26.35 | 42.71 |
| 开放零样本 | Qwen2.5-VL-3B-Instruct | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 36.22 | 83.19 | 65.41 | 65.38 | 31.06 | 30.82 | 35.19 | 33.85 | 29.43 | 37.50 |
| Open-Source Zero-Shot · Spatial | Spatial-MLLM-Instruct | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 31.89 | 76.06 | 65.60 | 51.59 | 36.99 | 18.49 | 23.15 | 36.98 | 35.19 | 15.47 |
| Open-Source Zero-Shot · Spatial | ViLaSR-7B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 36.89 | 79.11 | 65.57 | 48.23 | 29.45 | 22.60 | 38.89 | 36.55 | 38.89 | 41.66 |
| Open-Source Zero-Shot · Spatial | VST-7B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 35.27 | 89.96 | 62.07 | 51.55 | 31.34 | 28.10 | 40.74 | 29.67 | 28.55 | 26.25 |
| Open-Source Zero-Shot · Spatial | SpatialEvo-7B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 36.35 | 83.06 | 51.72 | 47.87 | 30.56 | 24.66 | 41.67 | 36.87 | 31.04 | 42.26 |
| Open-Source Zero-Shot · Spatial | SenseNova-SI-7B | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 31.49 | 78.86 | 44.83 | 52.16 | 28.08 | 28.43 | 28.70 | 27.69 | 22.22 | 32.50 |
| 人类 | Human | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 80.93 | 95.62 | 93.21 | 91.67 | 76.67 | 74.37 | 77.98 | 73.33 | 77.78 | 78.13 |
| 参照 | Random | [AirGroundBench Tab. 2](<https://arxiv.org/html/2606.28049v2#Sx3.T2>) | 25.24 | 25.95 | 24.71 | 25.88 | 24.73 | 25.57 | 25.34 | 25.39 | 24.59 | 24.64 |

表注　四选一准确率。P / A / R 对应感知、对齐、推理。只摘 VQA 的九项与原表 Avg.。固定选项顺序、题库哈希和有效请求数，格式错误记错。

<a id="t7b"></a>

#### Table 7b　域内适配 · 三轮微调

原始出处　AirGroundBench v2 · Tab. 5

> ⚠️ **非原基准原协议说明**　训练条件有变，表 5 的评测清单与表 2 未核到逐项一致。

| 组别 | 模型或配置 | 原文定位 | Base | Adapted |
| --- | --- | --- | ---: | ---: |
| 专用 / 适配 | **Qwen3.5-4B** | [AirGroundBench Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | **33.74** | **61.52** |
| 专用 / 适配 | Qwen3.5-2B | [AirGroundBench Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 32.56 | <u>54.11</u> |
| 专用 / 适配 | LLaVA-OneVision-7B | [AirGroundBench Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | <u>32.82</u> | 48.53 |

表注　原文对 4B 报告提升 27.78 个百分点。论文称场景互斥，发布库缺可逐题对齐的集合映射，单列适配结果。

<a id="t7c"></a>

#### Table 7c　移除一种或全部视觉输入

原始出处　AirGroundBench v2 · Tab. 4

> ⚠️ **非原基准原协议说明**　这是缺失输入的消融，各列分别改变可见证据。

| 组别 | 模型或配置 | 原文定位 | 无图 | 仅地面 | 仅空中 | 双视角 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Doubao-Seed-2.0-Pro | [AirGroundBench Tab. 4](<https://arxiv.org/html/2606.28049v2#Sx4.T4>) | 28.08 | 34.91 | 38.68 | 58.24 |
| 干预 | Qwen3.5-Plus | [AirGroundBench Tab. 4](<https://arxiv.org/html/2606.28049v2#Sx4.T4>) | 27.74 | 37.50 | 40.94 | 58.38 |
| 干预 | Qwen3.5-397B | [AirGroundBench Tab. 4](<https://arxiv.org/html/2606.28049v2#Sx4.T4>) | 27.59 | 35.42 | 40.25 | 56.08 |
| 干预 | Qwen3.5-27B | [AirGroundBench Tab. 4](<https://arxiv.org/html/2606.28049v2#Sx4.T4>) | 28.46 | 38.87 | 43.81 | 53.78 |
| 干预 | Kimi-K2.5 | [AirGroundBench Tab. 4](<https://arxiv.org/html/2606.28049v2#Sx4.T4>) | 26.89 | 35.50 | 40.66 | 51.22 |

表注　仅摘 VQA accuracy。比较同一模型内不同的视角可用性，保留双视角作配对参照。

<a id="t7d"></a>

#### Table 7d　几何真值干预

原始出处　AirGroundBench v2 · Tab. 6

> ⚠️ **非原基准原协议说明**　显式提供真值对应关系或真值距离，改变输入和可评测子集。

| 组别 | 模型或配置 | 原文定位 | 无提示 | 对应关系 | 距离 | 两者 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Doubao-Seed-2.0-Pro | [AirGroundBench Tab. 6](<https://arxiv.org/html/2606.28049v2#Sx4.T6>) | 57.14 | 87.06 | 74.02 | 90.91 |
| 干预 | Qwen3.5-Plus | [AirGroundBench Tab. 6](<https://arxiv.org/html/2606.28049v2#Sx4.T6>) | 55.42 | 82.11 | 72.98 | 89.54 |
| 干预 | GPT-5.2 | [AirGroundBench Tab. 6](<https://arxiv.org/html/2606.28049v2#Sx4.T6>) | 45.89 | 77.95 | 65.20 | 86.52 |

表注　固定同一组可干预题目后再比较。Qwen3.5-Plus 在两项提示下达到 89.54%，不属于纯视觉能力。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b8"></a>

### 8　SpatialUAV

**SpatialUAV: Benchmarking Spatial Intelligence for Low-Altitude UAV Perception, Collaboration, and Motion**  
arXiv 2026 · v2 · 未核到正式录用  
[论文](<https://arxiv.org/abs/2606.27876>) · [仓库](<https://github.com/Hyu-Zhang/SpatialUAV>) · [数据](<https://huggingface.co/datasets/iLearn-Lab/SpatialUAV>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。包含单机、空空、空地和运动任务。只用空空与空地子项支持协作结论。 |
| 输入、输出与几何 | 按题给单图、多图或运动观测 → 选项、框、方位或数值。按任务给提示，不假定统一提供标定或深度。 |
| 实测 | 🔓 完全开源 · ❌ 无训练集。HF 已重定向到 iLearn-Lab。分卷首段可读，有推理与评分脚本。4,331 题，13 项用规则，运动项另评。 |
| 发布快照 | GitHub `3f7e9424c150` · HF `0c3df2496c26` |
| 原表最优或参照 | GPT-5.4 56.7% · 全量 14 项 |
| 复现局限 | CrossViewReasoner 去掉 GM，重算 13 项等权均值。 |
| 建议切入 | 固定分辨率和解析器，优先检查空空相机变换 CT 的有效输出率，再看有效输出中的几何正确率。 |

**代码核查**　build_summary 同时产生 score_pct 与 exact_match_accuracy_pct。部分任务还有集合、匹配或角度评分。不要把样本级精确匹配率当作论文逐项聚合的 Avg.。  
[评测脚本](<https://raw.githubusercontent.com/Hyu-Zhang/SpatialUAV/HEAD/eval_spatialuav.py>)

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.27876>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166578259&per_page=150&select=id,title,doi,publication_date>)

#### 2026-12-17　CrossViewReasoner　·　[Table 8c](#t8c)

**CrossViewReasoner: Spatial Reasoning for Active Perception**  
arXiv 2026 · 方法 · [arXiv 2612.28172](<https://arxiv.org/abs/2612.28172>) · [Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) · [GitHub](<https://github.com/ZhongyaoTuo/CrossViewReasoner>)

- **方法与底座**　Qwen3.6-27B 经 QLoRA 在 59,323 条 CrossView3D 样本上适配。核到采集工具，训练和评测全链待核。
- **协议**　删去全局运动，保留 13 个任务等权均值。
- **读数**　Base Qwen 46.62 → CrossViewReasoner 58.05。

**表格索引**　[8 14 项全量 · 多种输出格式](#t8)（同表） · [8b 带星号的 20% 子集](#t8b)（单列） · [8c CrossViewReasoner · 非运动任务](#t8c)（单列）

<a id="t8"></a>

#### Table 8　14 项全量 · 多种输出格式

原始出处　SpatialUAV v2 · Tab. III

| 组别 | 模型或配置 | 原文定位 | Avg. | RR | AD | DR | DC | AA-CR | AA-SA | AA-OM | AA-CT | AA-OR | AG-SA | AG-CR | AG-VT | AG-PP | GM |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | **GPT-5.4** | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | **56.7** | 56.7 | <u>64.7</u> | 50.6 | 53.6 | **92.6** | **32.8** | **28.8** | **8.2** | **49.2** | **44.2** | <u>79.8</u> | 54.0 | 45.8 | **66.6** |
| 闭源零样本 | Gemini-3.1-Flash | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 45.9 | **72.1** | **76.5** | <u>53.6</u> | 64.4 | 46.9 | <u>31.6</u> | 6.1 | 7.2 | 36.5 | <u>41.2</u> | 65.2 | <u>60.5</u> | **54.9** | 37.6 |
| 闭源零样本 | Claude-Opus-4-7 | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | <u>51.3</u> | <u>71.3</u> | <u>64.7</u> | 39.1 | 60.2 | <u>85.7</u> | 26.2 | <u>22.2</u> | 5.4 | 22.2 | 0.0 | **80.4** | 0.0 | <u>51.4</u> | 51.9 |
| 开放零样本 | Qwen2.5-7B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 28.4 | 38.9 | 5.9 | 18.5 | 40.2 | 22.1 | 4.4 | 11.8 | 7.1 | 20.6 | 18.1 | 26.4 | 29.0 | 6.9 | 46.9 |
| 开放零样本 | Qwen3.5-9B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 42.5 | 70.0 | <u>64.7</u> | 51.0 | <u>66.3</u> | 37.9 | 11.1 | 7.1 | 6.2 | 33.3 | 21.7 | 37.0 | **64.5** | 36.1 | 48.4 |
| 开放零样本 | Qwen3.6-27B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 49.5 | 66.2 | **76.5** | **60.4** | **69.7** | 61.9 | 24.7 | 9.0 | 7.4 | 33.3 | 36.5 | 58.2 | 47.4 | **54.9** | 50.5 |
| 开放零样本 | Qwen3.6-35B-A3B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 37.3 | 54.6 | 17.7 | 51.9 | 65.5 | 19.5 | 16.8 | 10.4 | 0.9 | 30.2 | 30.1 | 34.8 | 50.0 | 28.5 | 47.7 |
| 开放零样本 | InternVL3.5-8B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 30.8 | 44.6 | 11.8 | 13.9 | 50.6 | 26.2 | 6.2 | 6.1 | 7.4 | 20.6 | 9.9 | 35.4 | 22.4 | 6.9 | 49.1 |
| 开放零样本 | InternVL3.5-14B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 30.4 | 39.0 | 5.9 | 22.6 | 49.4 | 21.9 | 4.6 | 5.2 | 4.7 | 22.2 | 7.5 | 18.6 | 18.4 | 34.0 | <u>55.3</u> |
| Open-Source Zero-Shot · Spatial | SpatialVLM | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 25.7 | 30.8 | 5.9 | 8.4 | 32.6 | 26.7 | 5.1 | 9.0 | <u>8.0</u> | 20.6 | 8.4 | 24.6 | 38.2 | 4.2 | 46.3 |
| Open-Source Zero-Shot · Spatial | SenseNova-SI-1.1-InternVL3-8B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 22.2 | 45.3 | 5.9 | 7.9 | 40.6 | 26.2 | 5.1 | 4.2 | 3.5 | 44.4 | 1.2 | 38.6 | 13.2 | 25.0 | 14.7 |
| Open-Source Zero-Shot · Spatial | SenseNova-SI-1.2-InternVL3-8B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 24.5 | 41.1 | 2.9 | 7.9 | 43.3 | 43.3 | 5.3 | 5.7 | 1.9 | 44.4 | 0.3 | 45.2 | 9.2 | 18.1 | 17.7 |
| Open-Source Zero-Shot · Spatial | SenseNova-SI-1.3-InternVL3-8B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 21.0 | 50.0 | 5.9 | 6.4 | 36.8 | 26.0 | 6.6 | 8.5 | 1.0 | 41.3 | 0.9 | 31.0 | 7.9 | 0.0 | 16.6 |
| Open-Source Zero-Shot · Spatial | Spatial-VLM-4B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 20.9 | 34.0 | 14.7 | 0.0 | 37.2 | 27.1 | 1.1 | 4.3 | 0.0 | 22.2 | 0.0 | 24.4 | 14.5 | 0.0 | 25.4 |
| Open-Source Zero-Shot · Spatial | Cambrian-S-7B | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 24.1 | 11.4 | 11.8 | 12.8 | 40.2 | 24.3 | 1.1 | 1.4 | 0.0 | 23.8 | 1.7 | 26.4 | 10.5 | 19.4 | 42.7 |
| Open-Source Zero-Shot · Spatial | VST-7B-SFT | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 29.7 | 47.1 | 8.8 | 9.9 | 47.5 | 15.5 | 2.4 | 3.8 | 7.7 | <u>46.0</u> | 2.1 | 23.4 | 10.5 | 20.8 | 54.4 |
| Open-Source Zero-Shot · Spatial | SpaceEra | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 27.3 | 42.8 | 6.4 | 8.1 | 43.6 | 40.8 | 5.8 | 6.7 | 3.0 | 43.7 | 1.3 | 42.2 | 12.9 | 20.2 | 30.1 |
| Open-Source Zero-Shot · Spatial | SpaceEra++ | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 28.2 | 43.6 | 6.1 | 8.7 | 44.3 | 41.7 | 6.2 | 6.3 | 3.3 | 44.4 | 1.6 | 43.1 | 13.8 | 19.7 | 31.9 |
| 参照 | Random Choice | [SpatialUAV Tab. III](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 14.4 | 8.0 | 17.7 | 7.5 | 9.2 | 26.9 | 0.8 | 1.4 | 0.9 | 25.4 | 1.0 | 22.6 | 5.3 | 14.6 | 24.1 |

表注　AA 为空空，AG 为空地。CR 识别协作、SA 共享关联、OM 匹配、CT 相机变换、OR 遮挡消除、VT 视点变换、PP 路径方向。GM 全局运动采用语义裁判，论文用 GPT-5.4-mini，当前 README 示例用 GPT-5.5-mini，复现须锁定版本。Avg. 直接转录。

<a id="t8b"></a>

#### Table 8b　带星号的 20% 子集

原始出处　SpatialUAV v2 · Tab. III ∗

> ⚠️ **非原基准原协议说明**　人类、GPT-5.4 与 Qwen3.6-27B 星号行均非全量。

| 组别 | 模型或配置 | 原文定位 | Avg. | RR | AD | DR | DC | AA-CR | AA-SA | AA-OM | AA-CT | AA-OR | AG-SA | AG-CR | AG-VT | AG-PP | GM |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.4 ∗ | [SpatialUAV Tab. III ∗](<https://arxiv.org/html/2606.27876v2#S3.T3>) | **50.2** | <u>40.6</u> | <u>33.3</u> | <u>47.3</u> | <u>48.1</u> | **86.9** | **8.6** | <u>4.8</u> | <u>7.6</u> | **41.7** | <u>18.4</u> | **77.0** | <u>40.0</u> | **50.0** | **64.8** |
| 开放零样本 | Qwen3.6-27B ∗ | [SpatialUAV Tab. III ∗](<https://arxiv.org/html/2606.27876v2#S3.T3>) | <u>49.8</u> | **66.4** | **66.7** | **62.6** | **71.2** | <u>60.7</u> | <u>5.7</u> | **9.5** | **9.8** | <u>25.0</u> | **34.8** | <u>61.0</u> | **66.7** | <u>46.4</u> | <u>50.2</u> |
| 人类 | Human Level ∗ | [SpatialUAV Tab. III ∗](<https://arxiv.org/html/2606.27876v2#S3.T3>) | 89.0 | 99.3 | 100 | 95.4 | 97.6 | 99.5 | 92.9 | 85.6 | 40.2 | 98.3 | 92.7 | 97.8 | 98.2 | 96.4 | 89.1 |

表注　按每个任务随机抽取 20% 的样本。原表人类行只用于子集参照。

<a id="t8c"></a>

#### Table 8c　CrossViewReasoner · 非运动任务

原始出处　CrossViewReasoner · Tab. 1

> ⚠️ **非原基准原协议说明**　去掉 GM，按 13 项等权平均。原表 GPT-5.4 的 56.7 与此处的 50.85 分母不同。

| 组别 | 模型或配置 | 原文定位 | Mean-13 | RR | AD | DR | DC | AA-CR | AA-SA | AA-OM | AA-CT | AA-OR | AG-SA | AG-CR | AG-VT | AG-PP |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 人类 | Human | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 91.84 | 99.3 | 100.0 | 95.4 | 97.6 | 99.5 | 92.9 | 85.6 | 40.2 | 98.3 | 92.7 | 97.8 | 98.2 | 96.4 |
| 参照 | Random | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 10.87 | 8.0 | 17.7 | 7.5 | 9.2 | 26.9 | 0.8 | 1.4 | 0.9 | 25.4 | 1.0 | 22.6 | 5.3 | 14.6 |
| 参照 | GPT-Astra | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 70.41 | 78.05 | 76.47 | 60.88 | 72.80 | 91.43 | 65.93 | 60.85 | 19.74 | 68.25 | 77.51 | 88.20 | 81.58 | 73.61 |
| 闭源零样本 | GPT-5.4 | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | <u>50.85</u> | 56.7 | 64.7 | 50.6 | 53.6 | **92.6** | <u>32.8</u> | **28.8** | <u>8.2</u> | **49.2** | <u>44.2</u> | 79.8 | 54.0 | 45.8 |
| 闭源零样本 | Gemini-3.1-Flash | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 47.44 | **72.1** | <u>76.5</u> | 53.6 | 64.4 | 46.9 | 31.6 | 6.1 | 7.2 | 36.5 | 41.2 | 65.2 | 60.5 | <u>54.9</u> |
| 闭源零样本 | Claude-Opus-4-7 | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 40.68 | <u>71.3</u> | 64.7 | 39.1 | 60.2 | 85.7 | 26.2 | <u>22.2</u> | 5.4 | 22.2 | 0.0 | <u>80.4</u> | 0.0 | 51.4 |
| 开放零样本 | SpatialVLM | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 17.12 | 30.8 | 5.9 | 8.4 | 32.6 | 26.7 | 5.1 | 9.0 | 8.0 | 20.6 | 8.4 | 24.6 | 38.2 | 4.2 |
| 开放零样本 | VST-7B-SFT | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 18.88 | 47.1 | 8.8 | 9.9 | 47.5 | 15.5 | 2.4 | 3.8 | 7.7 | <u>46.0</u> | 2.1 | 23.4 | 10.5 | 20.8 |
| 开放零样本 | Qwen3.5-9B | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 38.99 | 70.0 | 64.7 | 51.0 | 66.3 | 37.9 | 11.1 | 7.1 | 6.2 | 33.3 | 21.7 | 37.0 | **64.5** | 36.1 |
| 开放零样本 | Base Qwen3.6-27B | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | 46.62 | 66.2 | <u>76.5</u> | <u>60.4</u> | <u>69.7</u> | 61.9 | 24.7 | 9.0 | 7.4 | 33.3 | 36.5 | 58.2 | 47.4 | <u>54.9</u> |
| 专用 / 适配 | **CrossViewReasoner** | [CVReasoner Tab. 1](<https://arxiv.org/html/2612.28172v1#S4.T1>) | **58.05** | 68.27 | **82.35** | **65.93** | **70.88** | <u>92.14</u> | **40.43** | 13.68 | **10.04** | 42.86 | **55.79** | **83.00** | <u>60.53</u> | **68.75** |

表注　原表将 Human、Random、GPT-Astra 作为参考，不参加模型排序。GPT-Astra 的 70.41 是该表引述值，独立来源与输入未核实。Base Qwen 46.62，适配后 58.05。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b9"></a>

### 9　AeroGround

**AeroGround: A Comprehensive Benchmark for Aerial-Ground Collaborative Reasoning**  
arXiv 2026 · 未核到正式录用  
[论文](<https://arxiv.org/abs/2608.14721>) · [数据](<https://huggingface.co/datasets/ysh12321/AeroGround_v1>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。空中俯视与地面平视配对，无强制代理对话。 |
| 输入、输出与几何 | RGB 对、题目及选项 → 分类或配对答案。按题型解析，不把真值几何标注作为模型输入。 |
| 实测 | ⚠️ 图像与标注开源 · ⚠️ 训练集未发布。HF 有图片、题目、SCHEMA 和 REFERENCE_PROTOCOL。数据卡明确排除 9,475 条训练样本。预测与 API 评测脚本未随包。 |
| 发布快照 | HF `0cfb7b2e4a32` |
| 原表最优或参照 | Doubao-seed-2.0-pro 54.4% |
| 复现局限 | 名称相近的航拍定位同名数据集不纳入。 |
| 建议切入 | 固定候选项，比较不同高度下单目标与多目标匹配。不要用测试答案调整对齐阈值。 |

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2608.14721>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7203681087&per_page=150&select=id,title,doi,publication_date>)

未核到有可归属原文分数的外部复测。CrossViewReasoner 引述低空基准，未核到其在 AeroGround 2,250 道模拟题上的同卷得分。

**表格索引**　[9 模拟空地视角 · 11 类](#t9)（同表）

<a id="t9"></a>

#### Table 9　模拟空地视角 · 11 类

原始出处　AeroGround · Tab. 1

| 组别 | 模型或配置 | 原文定位 | Avg. | Single | Multi | Rel. | Dist. | Count | Ori. | Loc. | Occ. | ViewTr. | RevSeq. | Traj. |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.4 | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 40.1 | 37.4 | 14.7 | 68.9 | 48.8 | <u>39.1</u> | 30.0 | 38.0 | 42.2 | 33.9 | 41.2 | 26.0 |
| 闭源零样本 | Gemini-3.1-Pro | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | <u>47.8</u> | 37.0 | <u>25.9</u> | <u>78.9</u> | **71.2** | 23.4 | 30.0 | **48.7** | 36.6 | **71.0** | 35.0 | 21.0 |
| 闭源零样本 | **Doubao-seed-2.0-pro** | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | **54.4** | **50.0** | **30.6** | **83.3** | <u>69.0</u> | 20.3 | **43.3** | <u>45.3</u> | **45.0** | <u>64.0</u> | **77.5** | <u>45.0</u> |
| 开放零样本 | Kimi-K2.5 | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 39.3 | <u>39.8</u> | 17.6 | 53.3 | 58.5 | 37.5 | 11.1 | 34.0 | 38.1 | 30.1 | 5.0 | **53.0** |
| 开放零样本 | Qwen3-VL-8B-Thinking | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 28.8 | 28.0 | 10.0 | 52.8 | 36.8 | <u>39.1</u> | 7.8 | 16.7 | 28.4 | 36.0 | 11.2 | 21.0 |
| 开放零样本 | InternVL3.5-8B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 31.0 | 35.2 | 8.8 | 45.0 | 37.3 | 35.9 | 27.8 | 18.7 | 34.1 | 25.3 | 13.8 | 29.0 |
| 开放零样本 | GLM-4.1V-9B-Base | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 34.5 | 32.4 | 5.3 | 41.7 | 48.0 | 37.5 | <u>34.4</u> | 32.7 | 40.3 | 28.5 | 17.5 | 33.0 |
| 开放零样本 | LLaVA-OneVision-7B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 30.5 | 27.4 | 1.2 | 50.0 | 34.1 | 34.4 | 26.7 | 30.7 | 36.6 | 38.7 | 15.0 | 24.0 |
| 开放零样本 | Qwen3-VL-32B-Instruct | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 37.4 | 33.6 | 8.8 | 51.7 | 50.7 | 34.4 | 18.9 | 38.0 | 38.8 | 38.2 | <u>50.0</u> | 27.0 |
| 开放零样本 | Qwen3-VL-32B-Thinking | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 41.6 | 37.2 | 14.1 | 68.9 | 62.7 | **45.3** | 11.1 | 34.7 | 37.5 | 40.3 | 42.5 | 26.0 |
| 开放零样本 | InternVL3.5-38B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 38.8 | 38.6 | 10.0 | 62.8 | 50.0 | 35.9 | 16.7 | 24.7 | <u>42.8</u> | 48.4 | 27.5 | 22.0 |
| Open-Source Zero-Shot · Spatial | Spatial-SSRL-Qwen3VL-4B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 33.8 | 35.4 | 7.6 | 60.6 | 37.3 | 17.2 | 28.9 | 22.7 | 36.6 | 33.3 | 43.8 | 23.0 |
| Open-Source Zero-Shot · Spatial | SpaceOm-4B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 30.1 | 28.0 | 0.0 | 33.3 | 45.6 | 28.1 | <u>34.4</u> | 31.3 | 36.6 | 21.5 | 10.0 | 29.0 |
| Open-Source Zero-Shot · Spatial | SpaceThinker-Qwen2.5VL-3B | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 26.6 | 29.4 | 0.0 | 26.1 | 33.9 | 34.4 | 28.9 | 18.0 | 32.8 | 26.9 | 17.5 | 21.0 |
| 专用 / 适配 | Qwen3-VL-2B-Instruct | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 29.4 | 30.8 | 2.9 | 51.1 | 34.6 | 21.9 | 23.3 | 24.7 | 34.1 | 28.0 | 23.8 | 17.0 |
| 专用 / 适配 | Qwen3-VL-2B-Instruct-LoRA | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 30.9 | 34.2 | 0.0 | 43.3 | 40.2 | 15.6 | 25.6 | 29.3 | 35.0 | 33.9 | 16.2 | 17.0 |
| 专用 / 适配 | Qwen3-VL-8B-Instruct | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 33.3 | 32.0 | 10.0 | 49.4 | 38.1 | 34.4 | 27.8 | 24.0 | <u>42.8</u> | 32.8 | 35.0 | 18.0 |
| 专用 / 适配 | Qwen3-VL-8B-Instruct-LoRA | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 35.5 | 34.2 | 7.7 | 46.7 | 42.0 | **45.3** | 24.4 | 40.0 | 38.1 | 39.8 | 33.8 | 25.0 |
| 人类 | Human Level | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 93.3 | 100.0 | 93.3 | 83.3 | 93.3 | 93.3 | 96.7 | 90.0 | 86.7 | 96.7 | 96.7 | 96.7 |
| 参照 | Random Baseline | [AeroGround Tab. 1](<https://arxiv.org/html/2608.14721v1#S5.T1>) | 24.6 | 23.6 | 0.0 | 35.0 | 23.2 | 15.6 | 23.3 | 22.7 | 34.4 | 32.8 | 22.5 | 23.0 |

表注　Avg. 为 2,250 道模拟题的整体准确率。四名人类评估者覆盖全题。300 题真实试点是另一协议，未混入。表内 LoRA 的场景隔离训练集未随包发布。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b10"></a>

### 10　MA-EgoQA

**MA-EgoQA: Question Answering over Egocentric Videos from Multiple Embodied Agents**  
arXiv 2026 · ARR 投稿 · 未核到正式录用  
[论文](<https://arxiv.org/abs/2603.09827>) · [项目](<https://ma-egoqa.github.io>) · [仓库](<https://github.com/KangsanKim07/MA-EgoQA>) · [数据](<https://huggingface.co/datasets/KangsanKim71/MA-EgoQA>) · [ARR 投稿](<https://api2.openreview.net/notes/search?term=%22MA-EgoQA%3A%20Question%20Answering%20over%20Egocentric%20Videos%20from%20Multiple%20Embodied%20Agents%22&limit=10>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 多源记忆 + 集中回答。6 人、7 天、266 小时 EgoLife 视频。EgoMAS 组织分人记忆再跨主体检索，不能等同于 6 个在线大脑。 |
| 输入、输出与几何 | caption 和共享记忆或视频帧 + 五个选项 → 单选。无统一相机位姿输入。 |
| 实测 | ⚠️ 标注开源 · ❌ 无训练集。实读 1,741 题与记忆文件，另需 EgoLife 视频复跑原始视觉链。仅保留 SI 376、TC 484、TR 287、EI 359 题，合计 1,506。 |
| 发布快照 | GitHub `67ae23ccfed9` · HF `eaae32138dee` |
| 原表最优或参照 | 保留四项分列 · 无可用非心智总分 |
| 复现局限 | DeLoVi 用作开发与验证来源，未核到独立全测分数。 |
| 建议切入 | 冻结字幕与检索 token 预算，比较分人检索、共享检索与按时间合并。只报四项分数，不从舍入值拼总分。 |

**代码核查**　compute_accuracy 比较解析出的选项序号与 options 中答案所在的序号。做非心智题复测时须先按类别筛选，再调用评分器。  
[准确率](<https://raw.githubusercontent.com/KangsanKim07/MA-EgoQA/main/egomas/utils/eval.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2603.09827>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7134962445&per_page=150&select=id,title,doi,publication_date>)

未核到有可归属原文分数的外部复测。DeLoVi 表 8 列开发 120、验证 80 的样本来源。没有单列 MA-EgoQA 测试分数。

**表格索引**　[10 字幕拼接 · 仅保留四个原始分项](#t10)（单列） · [10b 视频帧拼接 · 仅保留四个原始分项](#t10b)（单列） · [10c 检索与共享记忆 · 仅保留四个原始分项](#t10c)（单列）

<a id="t10"></a>

#### Table 10　字幕拼接 · 仅保留四个原始分项

原始出处　MA-EgoQA v2 · Tab. 2

> ⚠️ **非原基准原协议说明**　分项摘录。只读字幕的输入与视频、记忆检索分开，去掉心智题和含该类的合计。

| 组别 | 模型或配置 | 原文定位 | SI | TC | TR | EI |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 闭源零样本 | Gemini-2.5-Flash | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | **41.22** | **36.36** | **46.59** | <u>33.98</u> |
| 开放零样本 | Llama-3.1-Nemotron-8B | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 20.48 | 22.93 | 22.65 | 21.17 |
| 开放零样本 | Qwen2.5-7B-Instruct-1M | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 27.13 | 28.93 | 24.04 | 26.18 |
| 闭源零样本 | GPT-5 | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | <u>36.17</u> | <u>33.88</u> | <u>39.71</u> | **38.72** |
| 开放零样本 | Qwen3-30b-a3b-instruct | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 29.52 | 27.69 | 23.00 | 26.46 |
| 开放零样本 | gpt-oss-120b | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 28.72 | 27.48 | 28.22 | 25.63 |
| 开放零样本 | gpt-oss-20b | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 19.15 | 28.10 | 26.83 | 25.35 |

表注　SI 社交互动、TC 任务协调、TR 时间推理、EI 环境互动。EgoMAS 的 41.41% 是含心智题的全卷值，不作本专题排名。Oracle 读真值证据，已排除。

<a id="t10b"></a>

#### Table 10b　视频帧拼接 · 仅保留四个原始分项

原始出处　MA-EgoQA v2 · Tab. 2

> ⚠️ **非原基准原协议说明**　拼接视频帧，与字幕输入及检索输入分开。按研究范围去掉心智题及总分，四个分项数值直接取自原表。

| 组别 | 模型或配置 | 原文定位 | SI | TC | TR | EI |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 开放零样本 | VideoChat-Flash | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | <u>23.67</u> | <u>25.00</u> | **24.39** | 20.73 |
| 开放零样本 | VideoXL-2 | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 20.21 | 19.83 | 20.91 | <u>21.73</u> |
| 开放零样本 | Qwen2.5-VL-7B | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | **26.33** | **26.45** | <u>22.22</u> | **25.07** |

表注　SI 社交互动、TC 任务协调、TR 时间推理、EI 环境互动。Oracle 读真值证据，已排除。

<a id="t10c"></a>

#### Table 10c　检索与共享记忆 · 仅保留四个原始分项

原始出处　MA-EgoQA v2 · Tab. 2

> ⚠️ **非原基准原协议说明**　检索或共享记忆输入，与全量视频和字幕拼接分开。按研究范围去掉心智题及总分，四个分项数值直接取自原表。

| 组别 | 模型或配置 | 原文定位 | SI | TC | TR | EI |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 专用 / 适配 | VideoRAG | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 27.13 | 26.03 | 25.09 | 25.63 |
| 专用 / 适配 | EgoRAG | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 22.34 | 21.07 | 15.33 | 18.87 |
| 专用 / 适配 | Ego-R1-Agent-3B | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 22.34 | 25.62 | 26.83 | 28.41 |
| 专用 / 适配 | WorldMM-8B | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 29.26 | 34.50 | 25.09 | 22.56 |
| 专用 / 适配 | BM25 | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | **44.68** | 37.60 | 33.45 | 30.64 |
| 专用 / 适配 | DPR | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 31.12 | 28.31 | 26.48 | 22.84 |
| 专用 / 适配 | EgoMAS (Gemini-2.5-Flash) | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 41.49 | **41.32** | <u>39.37</u> | **48.19** |
| 专用 / 适配 | EgoMAS (Qwen3VL-8B-Thinking) | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 38.03 | <u>39.88</u> | **47.39** | <u>44.85</u> |
| 专用 / 适配 | EgoMAS (Qwen3VL-8B-Instruct) | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | <u>43.09</u> | 39.05 | 35.54 | 40.67 |
| 专用 / 适配 | EgoMAS (Qwen2.5VL-7B-Instruct) | [MA-EgoQA Tab. 2](<https://arxiv.org/html/2603.09827v2#S6.T2>) | 37.77 | 38.64 | 34.15 | 36.49 |

表注　SI 社交互动、TC 任务协调、TR 时间推理、EI 环境互动。Oracle 读真值证据，已排除。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b11"></a>

### 11　All-Angles Bench

**Seeing from Another Perspective: Evaluating Multi-View Understanding in MLLMs**  
AAAI 2026 · CCF A · DOI `10.1609/aaai.v40i14.38188`  
[论文](<https://arxiv.org/abs/2504.15280>) · [项目](<https://danielchyeh.github.io/All-Angles-Bench/>) · [仓库](<https://github.com/Chenyu-Wang567/All-Angles-Bench>) · [数据](<https://huggingface.co/datasets/ch-chenyu/All-Angles-Bench>) · [出版记录](<https://api.openalex.org/works/W7138285799>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。90 个真实场景，多相机看同一场景，考视角变换与实体对应。 |
| 输入、输出与几何 | RGB 图组 + 问题 + A/B/C → 选项。无外参。Manip. 属于原表六类之一，整套任务不以机械臂控制为目标。 |
| 实测 | ⚠️ 标注开源 · ❌ 无训练集。实读 data.json 2,132 题。EgoHumans 170 题有配图，Ego-Exo4D 1,962 题需自行获取底层素材并处理。仓库有 VLMEvalKit。 |
| 发布快照 | GitHub `33b952312bcc` · HF `bb91c32faa9c` |
| 原表最优或参照 | 官方全卷 Qwen2.5-VL-72B 55.7% · 另测 GT-VLM 57.41% |
| 复现局限 | 只将可核实的完整题库与同口径答案列为主表候选。 |
| 建议切入 | 先用配对题做视角交换一致性测试，再做 2,132 题全测。不要把只答三类任务的结果当作六类总分。 |

**代码核查**　VLMEvalKit 的 ImageMCQDataset 会顺序插入图片再附 Question、Options 和选项指令。模型适配器可能继续包装提示。复查外部结果时要保留最终请求和具体判分分支。  
[多选题模板](<https://raw.githubusercontent.com/Chenyu-Wang567/All-Angles-Bench/main/VLMEvalkit/vlmeval/dataset/image_mcq.py>)

**后续工作 21 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2504.15280>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7138285799&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1609/aaai.v40i14.38188?fields=title,citationCount,citations.title>)

#### 2025-05-11　Seed1.5-VL　·　[Table 11h](#t11h)

**Seed1.5-VL Technical Report**  
arXiv 2025 · 技术报告 · [arXiv 2505.07062](<https://arxiv.org/abs/2505.07062>) · [Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) · [会议 / 项目 / 模型](<https://seed.bytedance.com/en/seed1_5_vl>) · GitHub 未核实

- **方法与底座**　Seed1.5-VL 分思考与非思考模式评估多视角理解。
- **协议**　表 6 用 Pass@1，Seed 采用贪婪解码，附录 B.3 要求直接输出选项字母。题号、图序及具体解析器未核实。
- **读数**　Thinking 58.6，Non-thinking 59.0。

#### 2025-07-01　GLM-V　·　[Table 11i](#t11i)

**GLM-4.5V and GLM-4.1V-Thinking: Towards Versatile Multimodal Reasoning with Scalable Reinforcement Learning**  
arXiv 2025 / 2026 v6 · 技术报告 · [arXiv 2507.01006](<https://arxiv.org/abs/2507.01006>) · [Tab. 2](<https://arxiv.org/html/2507.01006v6#S6.T2>) · [GitHub](<https://github.com/zai-org/GLM-V>)

- **方法与底座**　同一份技术报告的更新版。GLM-4.1V-9B-Thinking 与 4.5V、4.6V 使用可扩展强化学习。
- **协议**　2026 年 1 月 v6。推理模式与全量清单未核实，版本不重复计篇。
- **读数**　4.1V 52.7，4.5V 56.9，4.6V 56.2。

#### 2025-07-02　Kwai Keye-VL　·　[Table 11j](#t11j)

**Kwai Keye-VL Technical Report**  
arXiv 2025 · 技术报告 · [arXiv 2507.01949](<https://arxiv.org/abs/2507.01949>) · [Tab. 3](<https://arxiv.org/html/2507.01949v1#S6.T3>) · [GitHub](<https://github.com/Kwai-Keye/Keye>)

- **方法与底座**　在 Keye-VL-8B 上比较固定思考与自动选择推理模式。
- **协议**　思考模式改变生成策略。逐题清单与原评测脚本未核实。
- **读数**　Thinking 47.3，Auto-Think 50.3。

#### 2025-09-08　Ego3D-VLM　·　[Table 11k](#t11k)

**Spatial Reasoning with Vision-Language Models in Ego-Centric Multi-View Scenes**  
ICLR 2026 · 方法 · [arXiv 2509.06266](<https://arxiv.org/abs/2509.06266>) · [Tab. 5](<https://arxiv.org/html/2509.06266v2#S5.T5>) · [GitHub](<https://github.com/vbdi/Ego3D-Bench>) · [会议 / 项目 / 模型](<https://iclr.cc/virtual/2026/poster/10008200>)

- **方法与底座**　InternVL3-8B / 14B 先学习第一人称视角的几何关系，再作跨数据评测。
- **协议**　原表列名为 All-Angle-Bench。未核验完整题号与输入模板。
- **读数**　8B 47.9 → 49.5，14B 50.3 → 52.1。

#### 2025-09-29　VideoAnchor　·　[Table 11d](#t11d)

**VideoAnchor: Reinforcing Subspace-Structured Visual Cues for Coherent Visual-Spatial Reasoning**  
ICLR 2026 · 方法 · [arXiv 2509.25151](<https://arxiv.org/abs/2509.25151>) · [Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) · [GitHub](<https://github.com/feufhd/VideoAnchor>) · [会议 / 项目 / 模型](<https://iclr.cc/virtual/2026/poster/10011757>)

- **方法与底座**　增强视觉子空间线索，对多种现成 VLM 作推理期干预。
- **协议**　汇报全部六项。原始题号与逐字提示未核实，保留其自测基线。
- **读数**　InternVL2.5-38B 53.1 → 55.0，LLaVA-Video-72B 49.9 → 53.0。

#### 2025-09-29　Visual Jigsaw　·　[Table 11l](#t11l)

**Visual Jigsaw Post-Training Improves MLLMs**  
ICLR 2026 · 方法 · [arXiv 2509.25190](<https://arxiv.org/abs/2509.25190>) · [Tab. 3 / 5](<https://arxiv.org/html/2509.25190v1#A1.T5>) · [GitHub](<https://github.com/penghao-wu/visual_jigsaw>) · [会议 / 项目 / 模型](<https://iclr.cc/virtual/2026/poster/10007002>)

- **方法与底座**　用深度排序、视角运动配对或俯视图位姿配对后训练 Qwen2.5-VL-7B。
- **协议**　表 5 标记 test，完整清单与后缀提示未核实。
- **读数**　47.56 → 深度排序 49.06，另两种配对任务均为 48.22。

#### 2025-12-22　OSI-Bench　·　[Table 11m](#t11m)

**From Indoor to Open World: Revealing the Spatial Reasoning Gap in MLLMs**  
CVPR 2026 · 诊断实验 · [arXiv 2512.19683](<https://arxiv.org/abs/2512.19683>) · [Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) · [GitHub](<https://github.com/mingrui-wu/OSI-Bench>) · [会议 / 项目 / 模型](<https://cvpr.thecvf.com/virtual/2026/poster/37677>)

- **方法与底座**　比较 InternVL2、InternVL3.5、QwenVL2.5 与 QwenVL3 四个系列的规模效应。
- **协议**　外部诊断表，逐题配置未核实。规模合并桶不是同参数量的对照。
- **读数**　QwenVL3 的 32B 档 55.7。

#### 2026-01-14　STEP3-VL-10B　·　[Table 11n](#t11n)

**STEP3-VL-10B Technical Report**  
arXiv 2026 · 技术报告 · [arXiv 2601.09668](<https://arxiv.org/abs/2601.09668>) · [Tab. 1 / 3](<https://arxiv.org/html/2601.09668v2#S4.T3>) · [GitHub](<https://github.com/stepfun-ai/Step3-VL-10B>)

- **方法与底座**　比较 STEP3-VL-10B 的顺序推理与 PaCoRe 并行推理聚合。
- **协议**　沿用官方指标，但放开过程推理、末尾取字母，并改变推理算力。
- **读数**　SeRe 57.21 → PaCoRe 64.71。

#### 2026-03-05　3D-RFT　·　[Table 11o](#t11o)

**3D-RFT: Reinforcement Fine-Tuning for Video-based 3D Scene Understanding**  
ICML 2026 · 方法 · [arXiv 2603.04976](<https://arxiv.org/abs/2603.04976>) · [Tab. 5](<https://arxiv.org/html/2603.04976v2#A2.T5>) · [GitHub](<https://github.com/3D-RFT/3D-RFT>) · [会议 / 项目 / 模型](<https://icml.cc/virtual/2026/poster/61166>)

- **方法与底座**　对 VG-LLM 系列进行视频三维场景强化微调，报告跨任务迁移表现。
- **协议**　附录只给总分，输入详单与划分未核实。
- **读数**　4B 41.6，8B 43.1。

#### 2026-04-08　OpenSpatial　·　[Table 11p](#t11p)

**OpenSpatial: A Principled Data Engine for Empowering Spatial Intelligence**  
ECCV 2026 · 方法 · [arXiv 2604.07296](<https://arxiv.org/abs/2604.07296>) · [Tab. 1](<https://arxiv.org/html/2604.07296v2#S4.T1>) · [GitHub](<https://github.com/VINHYU/OpenSpatial>) · [会议 / 项目 / 模型](<https://eccv.ecva.net/virtual/2026/poster/4681>)

- **方法与底座**　以多源空间训练数据增强 InternVL2.5、InternVL3、Qwen2.5-VL 和 Qwen3-VL。
- **协议**　只报告 AllAngles 列。题号与提示细节未核实。
- **读数**　依次为 58.3、58.3、58.4、59.8。

#### 2026-04-08　HY-Embodied-0.5　·　[Table 11q](#t11q)

**HY-Embodied-0.5: Embodied Foundation Models for Real-World Agents**  
arXiv 2026 · 技术报告 · [arXiv 2604.07430](<https://arxiv.org/abs/2604.07430>) · [Tab. 1 / 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) · [GitHub](<https://github.com/Tencent-Hunyuan/HY-Embodied>)

- **方法与底座**　比较 MoT-2B 与 MoE A32B 两种具身模型，并使用 API 模型作参照。
- **协议**　方法按模型选择较优思考模式。原题清单、预算与输出协议未核齐。
- **读数**　MoT-2B 55.1，MoE A32B 71.8。表 2 的 Gemini-3.0-Pro 为 73.4。

#### 2026-05-05　JoyAI-Image　·　[Table 11r](#t11r)

**JoyAI-Image: Awaking Spatial Intelligence in Unified Multimodal Understanding and Generation**  
arXiv 2026 · 方法 · [arXiv 2605.04128](<https://arxiv.org/abs/2605.04128>) · [Tab. 3](<https://arxiv.org/html/2605.04128v2#S3.T3>) · [GitHub](<https://github.com/jd-opensource/JoyAI-Image>)

- **方法与底座**　以 Qwen3-VL-8B-Instruct 为基础进行统一理解与生成训练，取其理解分支。
- **协议**　原表仅有 AllAngles 总分，题号与输出脚本未核实。
- **读数**　JoyAI-Image-Und 61.0。

#### 2026-05-28　GASP　·　[Table 11f](#t11f)

**Beyond 3D VQAs: Injecting 3D Spatial Priors into Vision-Language Models for Enhanced Geometric Reasoning**  
CVPR 2026 · 方法 · [arXiv 2605.30231](<https://arxiv.org/abs/2605.30231>) · [Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) · [GitHub](<https://github.com/danielchyeh/GASP>) · [会议 / 项目 / 模型](<https://cvpr.thecvf.com/virtual/2026/poster/38927>)

- **方法与底座**　在 LLaVA-NeXT-Video 与 Qwen2.5-VL 上引入对应点和深度监督。
- **协议**　只报告相机位姿、操作和相对方向。未报告六项总分，不补算。
- **读数**　Qwen2.5-VL-7B 全模型三项 52.8 / 40.1 / 37.2。

#### 2026-06-30　Seed2.0　·　[Table 11s](#t11s)

**Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity**  
arXiv 2026 · 模型卡 · [arXiv 2607.00248](<https://arxiv.org/abs/2607.00248>) · [Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) · [会议 / 项目 / 模型](<https://seed.bytedance.com/en/seed2_0>) · GitHub 未核实

- **方法与底座**　在 Seed2.0 Mini / Lite / Pro 及外部模型上记录 Pass@1，区分推理档位。
- **协议**　核对 arXiv v1 表 8 的 All-Angles 行，列含高推理档，按 Pass@1 报分。题号及生成约束未核实。
- **读数**　Mini 61.3、Lite 65.2、Pro 72.1。Gemini 3 Pro High 73.5。

#### 2026-07-14　Hy-Embodied-VLM-1.0　·　[Table 11t](#t11t)

**Hy-Embodied-VLM-1.0: Efficient Physical-World Agents**  
arXiv 2026 · 技术报告 · [arXiv 2607.12894](<https://arxiv.org/abs/2607.12894>) · [Tab. 1](<https://arxiv.org/html/2607.12894v1#S5.T1>) · [GitHub](<https://github.com/Tencent-Hunyuan/HY-Embodied>)

- **方法与底座**　使用 A3B 规模的稀疏具身视觉语言模型。
- **协议**　仅报分项总分。推理策略和逐题输入未核实。
- **读数**　A3B 63.4。

#### 2026-08-07　Capek 0.5　·　[Table 11u](#t11u)

**Capek 0.5: An Execution-Centric Vision-Language Model for Embodied Intelligence**  
arXiv 2026 · 技术报告 · [arXiv 2608.06756](<https://arxiv.org/abs/2608.06756>) · [Tab. 2 / 3](<https://arxiv.org/html/2608.06756v1#S5.T2>) · [会议 / 项目 / 模型](<https://huggingface.co/xpeng-robotics/Capek0.5-35B-A3B>) · GitHub 未核实

- **方法与底座**　以任务执行为目标训练具身 VLM，比较 Qwen3.6-35B-A3B 和 Qwen3.5-2B 两种规模。
- **协议**　保留同文配对，未核实逐题协议。HF 仅作模型链接，代码入口待核。
- **读数**　35B-A3B 65.43 → 64.12，2B 49.11 → 53.38。

#### 2026-09-01　Understanding–Generation Synergy　·　[Table 11v](#t11v)

**Uncovering Understanding-Generation Synergy in Native Unified Multimodal Models: From Representation, Task to System**  
arXiv 2026 · 诊断实验 · [arXiv 2609.01607](<https://arxiv.org/abs/2609.01607>) · [Tab. 4](<https://arxiv.org/html/2609.01607v1#S4.T4>) · GitHub 未核实

- **方法与底座**　以 Qwen3-1.7B 及 16 层前置模块研究联合生成训练对视觉理解的影响。
- **协议**　只记录 ALL-Angles 列。未核实逐题输入与提示。
- **读数**　仅理解 42.50，理解与生成联合 46.11。

#### 2026-09-03　FactoSR　·　[Table 11e](#t11e)

**Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning**  
ECCV 2026 · 方法 · [arXiv 2609.03729](<https://arxiv.org/abs/2609.03729>) · [Tab. 1](<https://arxiv.org/html/2609.03729v1#S5.T1>) · [GitHub](<https://github.com/ZimaBlue-WAM/FactoSR>) · [会议 / 项目 / 模型](<https://eccv.ecva.net/virtual/2026/poster/3149>)

- **方法与底座**　以 Qwen3-VL-8B-Instruct 为底座，分解 4D 属性，先监督微调再按一致性奖励做强化学习。
- **协议**　六项齐全。样本 ID、提示与答案抽取脚本未核实，限同文比较。
- **读数**　SFT 51.6 → RL 55.4。

#### 2026-11-30　GT-VLM　·　[Table 11c](#t11c)

**GT-VLM: Learning to Reason and Act with Geometry Tokens**  
arXiv 2026 · 方法 · [arXiv 2611.41145](<https://arxiv.org/abs/2611.41145>) · [Tab. 1 / 4 / S4 / S5](<https://arxiv.org/html/2611.41145v1#S3.T1>) · GitHub 未核实

- **方法与底座**　Qwen3.5-4B 增加基于 VGGT-Ω 的几何 token，改变局部压缩率及融合方式。
- **协议**　题量 2,132、每题 2–5 张图、原顺序和贪婪非思考解码均可核对。逐字提示与解析器未核实，作为接近原协议的独立复测。
- **读数**　基座 51.27 → c2 57.41，c4 54.13，c8 52.49。

#### 2026-12-17　Turn or Move?　·　[Table 11w](#t11w)

**Turn or Move? Vision-Language Models Cannot Tell When the Camera Does Both**  
arXiv 2026 · 诊断实验 · [arXiv 2612.29751](<https://arxiv.org/abs/2612.29751>) · [Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) · GitHub 未核实

- **方法与底座**　Qwen3.5-9B 的转向与平移诊断，比较监督训练、回放、GRPO 和 OPSD。
- **协议**　外部对照列的题号、样本量未核实。单值为 seed 0，不当作多次均值。
- **读数**　基座 64.1，SFT 回放 68.2，GRPO 回放起点 16 次更新 70.6。

#### 2026-12-23　AirGroundBench v2　·　[Table 11g](#t11g)

**AirGroundBench: How Well Do Multimodal Large Language Models Perceive, Align, Reason, and Act in Air-Ground Embodied Environments?**  
arXiv 2026 · 迁移评测 · [arXiv 2606.28049](<https://arxiv.org/abs/2606.28049>) · [Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) · [GitHub](<https://github.com/Eighteen-S/AirGroundBench>)

- **方法与底座**　用空地数据微调 Qwen3.5 和 LLaVA-OneVision，再测外部多视角任务。
- **协议**　跨数据迁移。题量、划分及提示未核实，表中两位小数不保证为全卷。
- **读数**　4B 44.33 → 46.39，2B 47.42 → 54.64，LLaVA 46.39 → 44.33。

**表格索引**　[11 全卷 · 真实多视角三选一](#t11)（同表） · [11b 250 题人类对照](#t11b)（单列） · [11c GT-VLM · 方法](#t11c)（单列） · [11d VideoAnchor · 方法](#t11d)（单列） · [11e FactoSR · 方法](#t11e)（单列） · [11f GASP · 方法](#t11f)（单列） · [11g AirGroundBench v2 · 迁移评测](#t11g)（不合排） · [11h Seed1.5-VL · 技术报告](#t11h)（不合排） · [11i GLM-V · 技术报告](#t11i)（不合排） · [11j Kwai Keye-VL · 技术报告](#t11j)（不合排） · [11k Ego3D-VLM · 方法](#t11k)（不合排） · [11l Visual Jigsaw · 方法](#t11l)（不合排） · [11m OSI-Bench · 诊断实验](#t11m)（不合排） · [11n STEP3-VL-10B · 技术报告](#t11n)（不合排） · [11o 3D-RFT · 方法](#t11o)（不合排） · [11p OpenSpatial · 方法](#t11p)（不合排） · [11q HY-Embodied-0.5 · 技术报告](#t11q)（不合排） · [11r JoyAI-Image · 方法](#t11r)（不合排） · [11s Seed2.0 · 模型卡](#t11s)（不合排） · [11t Hy-Embodied-VLM-1.0 · 技术报告](#t11t)（不合排） · [11u Capek 0.5 · 技术报告](#t11u)（不合排） · [11v Understanding–Generation Synergy · 诊断实验](#t11v)（不合排） · [11w Turn or Move? · 诊断实验](#t11w)（不合排）

<a id="t11"></a>

#### Table 11　全卷 · 真实多视角三选一

原始出处　All-Angles v2 · Fig. 5 / 官网 Tab. 1–2

| 组别 | 模型或配置 | 原文定位 | Avg. | 属性 | 相机位姿 | 计数 | 操作 | 相对方向 | 相对距离 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-4o | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 47.8 | 66.8 | 35.8 | 43.0 | 42.6 | 38.9 | 51.2 |
| 闭源零样本 | Gemini-1.5-Pro | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 47.4 | 59.8 | 33.5 | 39.4 | 45.2 | 38.6 | 55.1 |
| 闭源零样本 | Gemini-1.5-Flash | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 46.6 | 62.9 | <u>43.8</u> | 35.9 | 43.9 | 33.2 | 52.4 |
| 闭源零样本 | Gemini-2.0-Flash | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 52.3 | 68.4 | 33.0 | **64.9** | 41.0 | 41.8 | 58.9 |
| 闭源零样本 | Claude-3.5-Sonnet | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 48.2 | 63.2 | 33.0 | 41.8 | 41.2 | 43.5 | 55.3 |
| 闭源零样本 | Claude-3.7-Sonnet | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 50.0 | 68.4 | 35.8 | 41.4 | 40.1 | 46.9 | 56.7 |
| 开放零样本 | DeepSeek-VL2-Small | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 45.5 | 65.3 | 27.8 | 39.0 | 42.6 | 32.7 | 51.6 |
| 开放零样本 | DeepSeek-VL2 | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 47.8 | 70.5 | 24.4 | 39.0 | **46.2** | 33.5 | 54.7 |
| 开放零样本 | InternVL2.5-2B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 41.0 | 59.5 | 15.9 | 42.6 | 34.2 | 30.7 | 48.8 |
| 开放零样本 | InternVL2.5-4B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 45.8 | 66.6 | 18.2 | 47.8 | 36.6 | 35.8 | 54.7 |
| 开放零样本 | InternVL2.5-8B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 49.9 | 73.9 | 28.4 | 48.6 | 41.6 | 40.3 | 54.5 |
| 开放零样本 | InternVL2.5-38B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | <u>55.6</u> | **80.4** | 31.3 | <u>56.6</u> | 45.2 | 49.7 | 58.7 |
| 开放零样本 | InternVL2.5-78B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 52.5 | <u>79.4</u> | 27.3 | 52.6 | 39.7 | 43.5 | 59.3 |
| 开放零样本 | Qwen2.5-VL-3B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 45.2 | 62.7 | 22.2 | 45.0 | 37.2 | 36.4 | 53.8 |
| 开放零样本 | **Qwen2.5-VL-72B** | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | **55.7** | 77.5 | 29.5 | 55.4 | 43.7 | **54.3** | <u>60.7</u> |
| 开放零样本 | Ovis2-2B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 46.2 | 61.9 | 26.7 | 49.0 | 42.0 | 35.5 | 51.4 |
| 开放零样本 | Ovis2-4B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 46.6 | 65.5 | 21.6 | 53.4 | 34.0 | 36.1 | 56.9 |
| 开放零样本 | Ovis2-8B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 49.1 | 70.5 | 17.0 | 49.4 | 43.5 | 41.2 | 54.7 |
| 开放零样本 | Ovis2-16B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 53.2 | 75.5 | 29.5 | <u>56.6</u> | 44.3 | 46.3 | 56.1 |
| 开放零样本 | Ovis2-34B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 55.3 | <u>79.4</u> | 26.7 | 53.8 | **46.2** | <u>50.6</u> | 59.7 |
| 开放零样本 | Cambrian-8B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 39.2 | 59.8 | 19.9 | 33.1 | 33.0 | 33.0 | 43.5 |
| 开放零样本 | Cambrian-13B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 36.5 | 59.0 | 25.6 | 30.7 | 27.3 | 32.1 | 37.9 |
| 开放零样本 | Cambrian-34B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 41.9 | 63.7 | 20.5 | 38.2 | 37.2 | 35.2 | 43.7 |
| 开放零样本 | LLaVA-Onevision-Qwen2-7B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 45.9 | 64.5 | 22.2 | 39.4 | 44.5 | 35.2 | 52.0 |
| 开放零样本 | LLaVA-Onevision-Qwen2-72B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 52.5 | 73.4 | 26.7 | 45.4 | <u>45.6</u> | 46.3 | 60.3 |
| 开放零样本 | LLaVA-Video-Qwen2-7B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 42.8 | 64.8 | 12.5 | 42.2 | 32.6 | 37.2 | 50.8 |
| 开放零样本 | LLaVA-Video-Qwen2-72B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 53.1 | 73.6 | 27.8 | 46.2 | 45.2 | 46.6 | **61.9** |
| 专用 / 适配 | VG-LLM | [All-Angles 官网 Tab. 2](<https://danielchyeh.github.io/All-Angles-Bench/>) | 33.7 | 56.7 | 16.5 | 26.3 | 30.0 | 26.9 | 34.2 |
| 专用 / 适配 | AoTD | [All-Angles 官网 Tab. 2](<https://danielchyeh.github.io/All-Angles-Bench/>) | 36.8 | 41.5 | 32.4 | 27.9 | 37.6 | 26.7 | 45.5 |
| 专用 / 适配 | VLM-3R | [All-Angles 官网 Tab. 2](<https://danielchyeh.github.io/All-Angles-Bench/>) | 40.3 | 56.1 | 22.7 | 39.4 | 35.9 | 30.9 | 45.6 |
| 专用 / 适配 | CoF | [All-Angles 官网 Tab. 2](<https://danielchyeh.github.io/All-Angles-Bench/>) | 47.8 | 75.7 | 35.8 | 41.4 | 38.7 | 38.7 | 49.0 |
| 专用 / 适配 | SpaceR | [All-Angles 官网 Tab. 2](<https://danielchyeh.github.io/All-Angles-Bench/>) | 49.7 | 72.8 | **51.1** | 46.2 | 41.2 | 38.1 | 49.4 |

表注　2,132 题。复现时保留题序、图序、选项及只输出一个字母的指令，温度为 0。末组五个模型由原作者在项目页补测，不计入后续论文篇数。后续结果按证据强度另列。

<a id="t11b"></a>

#### Table 11b　250 题人类对照

原始出处　All-Angles v2 · Fig. 5 上

> ⚠️ **非原基准原协议说明**　只在 250 个问题上比较人类与五个模型。

| 组别 | 模型或配置 | 原文定位 | Avg. | 属性 | 相机位姿 | 计数 | 操作 | 相对方向 | 相对距离 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-4o | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 52.4 | <u>66.7</u> | 16.7 | 52.9 | 40.0 | 53.8 | 63.8 |
| 闭源零样本 | Gemini-2.0-Flash | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | <u>58.4</u> | 62.2 | **38.9** | <u>64.7</u> | **48.0** | 56.4 | 68.1 |
| 闭源零样本 | Claude-3.7-Sonnet | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 52.8 | 60.0 | **38.9** | 37.3 | 38.0 | 56.4 | **80.9** |
| 开放零样本 | **InternVL2.5-38B** | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | **60.8** | **73.3** | <u>27.8</u> | **70.6** | 42.0 | **64.1** | 68.1 |
| 开放零样本 | Qwen2.5-VL-72B | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | <u>58.4</u> | **73.3** | 22.2 | 52.9 | <u>44.0</u> | <u>61.5</u> | <u>76.6</u> |
| 人类 | Human Level | [All-Angles Fig. 5](<https://arxiv.org/html/2504.15280v2#S3.F5>) | 82.0 | 93.3 | 88.9 | 86.3 | 72.0 | 79.5 | 95.7 |

表注　人类 82.0% 与机器全量最优不能直接作差。

<a id="t11c"></a>

#### Table 11c　GT-VLM · 方法

原始出处　GT-VLM · Tab. 1 / 4 / S4 / S5

> ⚠️ **非原基准原协议说明**　题量 2,132、每题 2–5 张图、原顺序和贪婪非思考解码均可核对。逐字提示与解析器未核实，作为接近原协议的独立复测。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | Qwen3.5-4B | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 51.27 |
| 专用 / 适配 | Qwen3.5 finetune | [GT-VLM Tab. 4](<https://arxiv.org/html/2611.41145v1#S5.T4>) | 51.97 |
| 专用 / 适配 | **GT-VLM · c2** | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | **57.41** |
| 专用 / 适配 | GT-VLM · c4 | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | <u>54.13</u> |
| 专用 / 适配 | GT-VLM · c8 | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | 52.49 |
| 专用 / 适配 | GT-VLM · Direct Fusion | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | 52.20 |
| 专用 / 适配 | GT-VLM · Token Merge | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | 51.69 |
| 专用 / 适配 | GT-VLM · PatchOnly | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | 53.19 |
| 专用 / 适配 | GT-VLM · SpatialStack-style | [GT-VLM Tab. S5](<https://arxiv.org/html/2611.41145v1#A4.T5>) | 53.28 |
| 参照 | MiMo-Embodied | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 49.00 |
| 参照 | GeoSR3D | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 42.92 |
| 参照 | Embodied-R1.5 | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 48.40 |
| 参照 | Cosmos3-Nano | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 51.90 |
| 参照 | SenseNova-SI1.5 | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 47.51 |
| 参照 | GeoVR-4B | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 34.99 |
| 参照 | Spatial-MLLM-1.1 | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 41.93 |
| 参照 | RoboBrain 2.5-4B | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 43.80 |
| 参照 | HY-Embodied-0.5 | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 55.10 |
| 参照 | SpatialStack | [GT-VLM Tab. 1](<https://arxiv.org/html/2611.41145v1#S3.T1>) | 44.65 |

表注　表 S4 列评测样本，2,130 是耗时分析去掉两道热身题后的计数。c2 相对同文基座提升 6.14 个百分点。 同文其他模型按参照列示，不将这些复测值回填到相应原论文。

<a id="t11d"></a>

#### Table 11d　VideoAnchor · 方法

原始出处　VideoAnchor · Tab. 2

> ⚠️ **非原基准原协议说明**　汇报全部六项。原始题号与逐字提示未核实，保留其自测基线。

| 组别 | 模型或配置 | 原文定位 | Avg. | 属性 | 相机位姿 | 计数 | 操作 | 相对方向 | 相对距离 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | InternVL2.5-2B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 44.2 | 58.7 | 26.7 | 38.6 | 47.8 | 31.8 | 47.5 |
| 专用 / 适配 | InternVL2.5-2B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 45.5 | 61.1 | 27.9 | 41.1 | 47.5 | 33.3 | 48.6 |
| 专用 / 适配 | InternVL2.5-8B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 48.5 | 77.5 | 26.7 | 48.6 | 39.9 | 34.6 | 51.8 |
| 专用 / 适配 | InternVL2.5-8B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 50.2 | 76.3 | 24.3 | 52.4 | 44.0 | 38.2 | 52.5 |
| 专用 / 适配 | InternVL2.5-38B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | <u>53.1</u> | <u>80.5</u> | 32.3 | <u>54.9</u> | 45.7 | 40.9 | 54.0 |
| 专用 / 适配 | **InternVL2.5-38B + VideoAnchor** | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | **55.0** | **82.3** | 33.0 | **57.0** | 48.6 | <u>43.8</u> | <u>54.7</u> |
| 专用 / 适配 | LLaVA-OneVision-0.5B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 42.4 | 51.4 | <u>35.2</u> | 25.1 | <u>49.4</u> | 34.0 | 45.9 |
| 专用 / 适配 | LLaVA-OneVision-0.5B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 43.9 | 55.4 | **36.4** | 26.0 | **49.6** | 37.3 | 46.2 |
| 专用 / 适配 | LLaVA-OneVision-7B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 44.1 | 63.7 | 16.5 | 37.0 | 42.4 | 35.8 | 50.0 |
| 专用 / 适配 | LLaVA-OneVision-7B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 46.7 | 63.3 | 23.9 | 40.6 | 46.0 | 37.7 | 52.0 |
| 专用 / 适配 | LLaVA-Video-7B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 43.1 | 65.5 | 14.8 | 37.4 | 42.6 | 31.5 | 47.3 |
| 专用 / 适配 | LLaVA-Video-7B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 44.3 | 65.8 | 16.5 | 41.0 | 40.1 | 34.1 | 50.4 |
| 专用 / 适配 | LLaVA-Video-72B | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 49.9 | 75.7 | 29.0 | 40.6 | 44.5 | 42.3 | 52.8 |
| 专用 / 适配 | LLaVA-Video-72B + VideoAnchor | [VideoAnchor Tab. 2](<https://arxiv.org/html/2509.25151v1#S4.T2>) | 53.0 | 77.1 | 33.0 | 41.9 | 45.8 | **44.1** | **60.2** |

表注　同底座前后配对。仅在论文内标记前两名。

<a id="t11e"></a>

#### Table 11e　FactoSR · 方法

原始出处　FactoSR · Tab. 1

> ⚠️ **非原基准原协议说明**　六项齐全。样本 ID、提示与答案抽取脚本未核实，限同文比较。

| 组别 | 模型或配置 | 原文定位 | Avg. | 属性 | 相机位姿 | 计数 | 操作 | 相对方向 | 相对距离 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | FactoSR-8B-SFT | [FactoSR Tab. 1](<https://arxiv.org/html/2609.03729v1#S5.T1>) | <u>51.6</u> | <u>77.5</u> | <u>40.9</u> | <u>50.2</u> | **45.6** | <u>38.9</u> | <u>50.8</u> |
| 专用 / 适配 | **FactoSR-8B-RL** | [FactoSR Tab. 1](<https://arxiv.org/html/2609.03729v1#S5.T1>) | **55.4** | **79.1** | **44.3** | **51.0** | <u>45.2</u> | **44.6** | **61.1** |

表注　RL 主要改善相对距离，操作分项从 45.6 降至 45.2。

<a id="t11f"></a>

#### Table 11f　GASP · 方法

原始出处　GASP · Tab. 1

> ⚠️ **非原基准原协议说明**　只报告相机位姿、操作和相对方向。未报告六项总分，不补算。

| 组别 | 模型或配置 | 原文定位 | 相机位姿 | 操作 | 相对方向 |
| --- | --- | --- | ---: | ---: | ---: |
| 专用 / 适配 | LLaVA-NeXT-Video-7B · SFT | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 22.7 | 39.9 | 24.7 |
| 专用 / 适配 | LLaVA-NeXT-Video-7B · + DL3DV | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 19.8 | 38.1 | 28.2 |
| 专用 / 适配 | LLaVA-NeXT-Video-7B · + 匹配 | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 34.7 | **44.3** | 26.4 |
| 专用 / 适配 | LLaVA-NeXT-Video-7B · + GASP | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 40.9 | <u>43.5</u> | 29.8 |
| 专用 / 适配 | Qwen2.5-VL-7B · SFT | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 34.1 | 41.3 | 36.9 |
| 专用 / 适配 | Qwen2.5-VL-7B · + DL3DV | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | 31.5 | 41.5 | 36.2 |
| 专用 / 适配 | Qwen2.5-VL-7B · + 匹配 | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | <u>50.0</u> | 39.3 | **37.8** |
| 专用 / 适配 | Qwen2.5-VL-7B · + GASP | [GASP Tab. 1](<https://arxiv.org/html/2605.30231v1#S5.T1>) | **52.8** | 40.1 | <u>37.2</u> |

表注　只在同一分项内标注前两名。表 4 对三个选中任务的消融不能视为全卷复测。

<a id="t11g"></a>

#### Table 11g　AirGroundBench v2 · 迁移评测

原始出处　AirGroundBench v2 · Tab. 5

> ⚠️ **非原基准原协议说明**　跨数据迁移。题量、划分及提示未核实，表中两位小数不保证为全卷。

| 组别 | 模型或配置 | 原文定位 | Base | Adapted |
| --- | --- | --- | ---: | ---: |
| 专用 / 适配 | Qwen3.5-4B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 44.33 | 46.39 |
| 专用 / 适配 | Qwen3.5-2B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 47.42 | 54.64 |
| 专用 / 适配 | LLaVA-OneVision-7B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 46.39 | 44.33 |

表注　以 12 月 23 日 v2 表 5 外部 All-Angles 列为准，未把本表与空地本域结果合并。

<a id="t11h"></a>

#### Table 11h　Seed1.5-VL · 技术报告

原始出处　Seed1.5-VL v1 · Tab. 6

> ⚠️ **非原基准原协议说明**　表 6 用 Pass@1，Seed 采用贪婪解码，附录 B.3 要求直接输出选项字母。题号、图序及具体解析器未核实。

| 组别 | 模型或配置 | 原文定位 | Pass@1 |
| --- | --- | --- | ---: |
| 协议待核 | Seed1.5-VL · Thinking | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 58.6 |
| 协议待核 | Seed1.5-VL · Non-thinking | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 59.0 |
| 参照 | Gemini 2.5 Pro · Thinking ∗ | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 53.4 |
| 参照 | OpenAI o1 · Thinking ∗ | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 54.0 |
| 参照 | Claude 3.7 Sonnet · Thinking | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 50.0 |
| 参照 | OpenAI GPT-4o ∗ | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 49.1 |
| 参照 | Qwen2.5-VL-72B | [Seed1.5-VL Tab. 6](<https://www.alphaxiv.org/abs/2505.07062v1.md>) | 55.7 |

表注　按 arXiv v1 表 6 及附录 B.3。带 ∗ 的值由作者在 2025 年 4 月通过 API 采集。Claude 用默认采样，其余模型贪婪解码。只记录同文读数。

<a id="t11i"></a>

#### Table 11i　GLM-V · 技术报告

原始出处　GLM-V · Tab. 2

> ⚠️ **非原基准原协议说明**　2026 年 1 月 v6。推理模式与全量清单未核实，版本不重复计篇。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 协议待核 | GLM-4.1V-9B-Thinking | [GLM-V Tab. 2](<https://arxiv.org/html/2507.01006v6#S6.T2>) | 52.7 |
| 协议待核 | GLM-4.5V | [GLM-V Tab. 2](<https://arxiv.org/html/2507.01006v6#S6.T2>) | 56.9 |
| 协议待核 | GLM-4.6V | [GLM-V Tab. 2](<https://arxiv.org/html/2507.01006v6#S6.T2>) | 56.2 |

表注　同一份技术报告的更新版。GLM-4.1V-9B-Thinking 与 4.5V、4.6V 使用可扩展强化学习。

<a id="t11j"></a>

#### Table 11j　Kwai Keye-VL · 技术报告

原始出处　Kwai Keye-VL · Tab. 3

> ⚠️ **非原基准原协议说明**　思考模式改变生成策略。逐题清单与原评测脚本未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 协议待核 | Keye-VL-8B · Thinking | [Keye-VL Tab. 3](<https://arxiv.org/html/2507.01949v1#S6.T3>) | 47.3 |
| 协议待核 | Keye-VL-8B · Auto-Think | [Keye-VL Tab. 3](<https://arxiv.org/html/2507.01949v1#S6.T3>) | 50.3 |

表注　在 Keye-VL-8B 上比较固定思考与自动选择推理模式。

<a id="t11k"></a>

#### Table 11k　Ego3D-VLM · 方法

原始出处　Ego3D-VLM · Tab. 5

> ⚠️ **非原基准原协议说明**　原表列名为 All-Angle-Bench。未核验完整题号与输入模板。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | InternVL3-8B | [Ego3D-VLM Tab. 5](<https://arxiv.org/html/2509.06266v2#S5.T5>) | 47.9 |
| 专用 / 适配 | Ego3D-VLM InternVL3-8B | [Ego3D-VLM Tab. 5](<https://arxiv.org/html/2509.06266v2#S5.T5>) | 49.5 |
| 专用 / 适配 | InternVL3-14B | [Ego3D-VLM Tab. 5](<https://arxiv.org/html/2509.06266v2#S5.T5>) | 50.3 |
| 专用 / 适配 | Ego3D-VLM InternVL3-14B | [Ego3D-VLM Tab. 5](<https://arxiv.org/html/2509.06266v2#S5.T5>) | 52.1 |

表注　只追踪其外部 All-Angles 问答列，不将单机源任务作为本次基准。

<a id="t11l"></a>

#### Table 11l　Visual Jigsaw · 方法

原始出处　Visual Jigsaw · Tab. 3 / 5

> ⚠️ **非原基准原协议说明**　表 5 标记 test，完整清单与后缀提示未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | Qwen2.5-VL-7B | [Visual Jigsaw Tab. 5](<https://arxiv.org/html/2509.25190v1#A1.T5>) | 47.56 |
| 专用 / 适配 | Depth Ordering | [Visual Jigsaw Tab. 5](<https://arxiv.org/html/2509.25190v1#A1.T5>) | 49.06 |
| 专用 / 适配 | View–Motion Matching | [Visual Jigsaw Tab. 5](<https://arxiv.org/html/2509.25190v1#A1.T5>) | 48.22 |
| 专用 / 适配 | BEV–Pose Matching | [Visual Jigsaw Tab. 5](<https://arxiv.org/html/2509.25190v1#A1.T5>) | 48.22 |

表注　用深度排序、视角运动配对或俯视图位姿配对后训练 Qwen2.5-VL-7B。

<a id="t11m"></a>

#### Table 11m　OSI-Bench · 诊断实验

原始出处　OSI-Bench · Tab. 9

> ⚠️ **非原基准原协议说明**　外部诊断表，逐题配置未核实。规模合并桶不是同参数量的对照。

| 组别 | 模型或配置 | 原文定位 | InternVL2 | InternVL3.5 | QwenVL2.5 | QwenVL3 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 协议待核 | 2B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 40.9 | 45.9 | — | 44.6 |
| 协议待核 | 3B/4B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 43.2 | 49.0 | 42.7 | 49.2 |
| 协议待核 | 7B/8B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 47.7 | 52.1 | 48.5 | 50.9 |
| 协议待核 | 14B/26B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 50.3 | 51.0 | — | — |
| 协议待核 | 32B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 50.8 | 53.7 | 54.6 | 55.7 |
| 协议待核 | 72B/76B | [OSI-Bench Tab. 9](<https://arxiv.org/html/2512.19683v2#S6.T9>) | 50.9 | — | 55.1 | — |

表注　保留原文合并的参数档及缺失值。作为一篇定量对照研究，不重复计算各基线。

<a id="t11n"></a>

#### Table 11n　STEP3-VL-10B · 技术报告

原始出处　STEP3-VL-10B · Tab. 1 / 3

> ⚠️ **非原基准原协议说明**　沿用官方指标，但放开过程推理、末尾取字母，并改变推理算力。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 协议待核 | STEP3-VL-10B · SeRe | [STEP3-VL-10B Tab. 1 / 3](<https://arxiv.org/html/2601.09668v2#S4.T3>) | 57.21 |
| 协议待核 | STEP3-VL-10B · PaCoRe | [STEP3-VL-10B Tab. 3](<https://arxiv.org/html/2601.09668v2#S4.T3>) | 64.71 |

表注　比较 STEP3-VL-10B 的顺序推理与 PaCoRe 并行推理聚合。

<a id="t11o"></a>

#### Table 11o　3D-RFT · 方法

原始出处　3D-RFT · Tab. 5

> ⚠️ **非原基准原协议说明**　附录只给总分，输入详单与划分未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | 3D-RFT-4B (ours) | [3D-RFT Tab. 5](<https://arxiv.org/html/2603.04976v2#A2.T5>) | 41.6 |
| 专用 / 适配 | 3D-RFT-8B (ours) | [3D-RFT Tab. 5](<https://arxiv.org/html/2603.04976v2#A2.T5>) | 43.1 |

表注　对 VG-LLM 系列进行视频三维场景强化微调，报告跨任务迁移表现。

<a id="t11p"></a>

#### Table 11p　OpenSpatial · 方法

原始出处　OpenSpatial · Tab. 1

> ⚠️ **非原基准原协议说明**　只报告 AllAngles 列。题号与提示细节未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | OpenSpatial-InternVL2.5-8B | [OpenSpatial Tab. 1](<https://arxiv.org/html/2604.07296v2#S4.T1>) | 58.3 |
| 专用 / 适配 | OpenSpatial-InternVL3-8B | [OpenSpatial Tab. 1](<https://arxiv.org/html/2604.07296v2#S4.T1>) | 58.3 |
| 专用 / 适配 | OpenSpatial-Qwen2.5-VL-7B | [OpenSpatial Tab. 1](<https://arxiv.org/html/2604.07296v2#S4.T1>) | 58.4 |
| 专用 / 适配 | OpenSpatial-Qwen3-VL-8B | [OpenSpatial Tab. 1](<https://arxiv.org/html/2604.07296v2#S4.T1>) | 59.8 |

表注　以多源空间训练数据增强 InternVL2.5、InternVL3、Qwen2.5-VL 和 Qwen3-VL。

<a id="t11q"></a>

#### Table 11q　HY-Embodied-0.5 · 技术报告

原始出处　HY-Embodied-0.5 · Tab. 1 / 2

> ⚠️ **非原基准原协议说明**　方法按模型选择较优思考模式。原题清单、预算与输出协议未核齐。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 协议待核 | HY-Embodied-0.5 · MoT-2B | [HY-Embodied-0.5 Tab. 1](<https://arxiv.org/html/2604.07430v1#S5.T1>) | 55.1 |
| 协议待核 | HY-Embodied-0.5 · MoE A32B | [HY-Embodied-0.5 Tab. 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) | 71.8 |
| 参照 | Kimi K2.5 | [HY-Embodied-0.5 Tab. 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) | 64.8 |
| 参照 | Seed 2.0 ∗ | [HY-Embodied-0.5 Tab. 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) | 69.3 |
| 参照 | Qwen3.5 A17B | [HY-Embodied-0.5 Tab. 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) | 72.1 |
| 参照 | Gemini-3.0 Pro ∗ | [HY-Embodied-0.5 Tab. 2](<https://arxiv.org/html/2604.07430v1#S5.T2>) | 73.4 |

表注　保留同文 API 参照的星号。参数称谓按 0.5 表 2 的 A32B 记，1.0 回引写 A30B，不重复计分。

<a id="t11r"></a>

#### Table 11r　JoyAI-Image · 方法

原始出处　JoyAI-Image · Tab. 3

> ⚠️ **非原基准原协议说明**　原表仅有 AllAngles 总分，题号与输出脚本未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | JoyAI-Image-Und | [JoyAI-Image Tab. 3](<https://arxiv.org/html/2605.04128v2#S3.T3>) | 61.0 |

表注　只录 AllAngles。相邻的 64.4 是多套空间基准的均值，60.1 是 VSI。

<a id="t11s"></a>

#### Table 11s　Seed2.0 · 模型卡

原始出处　Seed2.0 v1 · Tab. 8

> ⚠️ **非原基准原协议说明**　核对 arXiv v1 表 8 的 All-Angles 行，列含高推理档，按 Pass@1 报分。题号及生成约束未核实。

| 组别 | 模型或配置 | 原文定位 | Pass@1 |
| --- | --- | --- | ---: |
| 协议待核 | Seed2.0 Mini | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 61.3 |
| 协议待核 | Seed2.0 Lite | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 65.2 |
| 协议待核 | Seed2.0 Pro | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 72.1 |
| 参照 | Seed1.8 | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 61.6 |
| 参照 | Claude Opus 4.5 | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 63.1 |
| 参照 | GPT-5.2 High | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 71.5 |
| 参照 | Gemini 3 Pro High | [Seed2.0 Tab. 8](<https://www.alphaxiv.org/abs/2607.00248v1.md>) | 73.5 |

表注　arXiv v1 表 8 原表文本的 7 列与早期卡片在本任务上的读数一致。Gemini 3 Pro High 为同文参照，同表模型不重复计篇。

<a id="t11t"></a>

#### Table 11t　Hy-Embodied-VLM-1.0 · 技术报告

原始出处　Hy-Embodied-VLM-1.0 · Tab. 1

> ⚠️ **非原基准原协议说明**　仅报分项总分。推理策略和逐题输入未核实。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 协议待核 | Hy-Embodied-VLM-1.0 A3B | [Hy-Embodied-VLM-1.0 Tab. 1](<https://arxiv.org/html/2607.12894v1#S5.T1>) | 63.4 |

表注　使用 A3B 规模的稀疏具身视觉语言模型。

<a id="t11u"></a>

#### Table 11u　Capek 0.5 · 技术报告

原始出处　Capek 0.5 · Tab. 2 / 3

> ⚠️ **非原基准原协议说明**　保留同文配对，未核实逐题协议。HF 仅作模型链接，代码入口待核。

| 组别 | 模型或配置 | 原文定位 | Base | Capek |
| --- | --- | --- | ---: | ---: |
| 专用 / 适配 | Qwen3.6 → Capek 35B-A3B | [Capek 0.5 Tab. 2](<https://arxiv.org/html/2608.06756v1#S5.T2>) | 65.43 | 64.12 |
| 专用 / 适配 | Qwen3.5 → Capek 2B | [Capek 0.5 Tab. 3](<https://arxiv.org/html/2608.06756v1#S5.T3>) | 49.11 | 53.38 |

表注　以任务执行为目标训练具身 VLM，比较 Qwen3.6-35B-A3B 和 Qwen3.5-2B 两种规模。

<a id="t11v"></a>

#### Table 11v　Understanding–Generation Synergy · 诊断实验

原始出处　Understanding–Generation Synergy · Tab. 4

> ⚠️ **非原基准原协议说明**　只记录 ALL-Angles 列。未核实逐题输入与提示。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | Und only | [Und + Gen Tab. 4](<https://arxiv.org/html/2609.01607v1#S4.T4>) | 42.50 |
| 专用 / 适配 | Und+Gen | [Und + Gen Tab. 4](<https://arxiv.org/html/2609.01607v1#S4.T4>) | 46.11 |

表注　以 Qwen3-1.7B 及 16 层前置模块研究联合生成训练对视觉理解的影响。

<a id="t11w"></a>

#### Table 11w　Turn or Move? · 诊断实验

原始出处　Turn or Move? · Tab. C.2

> ⚠️ **非原基准原协议说明**　外部对照列的题号、样本量未核实。单值为 seed 0，不当作多次均值。

| 组别 | 模型或配置 | 原文定位 | All-Angles |
| --- | --- | --- | ---: |
| 专用 / 适配 | Qwen3.5-9B | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 64.1 |
| 专用 / 适配 | SFT · 无思考 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 45.9 |
| 专用 / 适配 | SFT · 回放 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 68.2 |
| 专用 / 适配 | GRPO · 基座 48 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 64.7 |
| 专用 / 适配 | GRPO · 回放 16 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 70.6 |
| 专用 / 适配 | GRPO · 回放 32 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 57.1 |
| 专用 / 适配 | GRPO · 回放 48 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 62.4 |
| 专用 / 适配 | OPSD · 回放 32 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 61.8 |
| 专用 / 适配 | OPSD · 回放 48 | [Turn or Move? Tab. C.2](<https://arxiv.org/html/2612.29751v1#A3.T2>) | 67.1 |

表注　仅摘附录明确给出外部 All-Angles 数字的行，未测配置不填零。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b12"></a>

### 12　CrossView

**CrossView: Can Vision-Language Models Reason Across Cameras?**  
ECCV 2026 · CCF B · DOI `10.1007/978-3-032-37464-6_15`  
[论文](<https://arxiv.org/abs/2608.15539>) · [项目](<https://utaustin-swarmlab.github.io/CrossView>) · [仓库](<https://github.com/UTAustin-SwarmLab/CrossView>) · [数据](<https://huggingface.co/datasets/SWARM-Lab/CrossView>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/5961>) · [出版记录](<https://api.openalex.org/works/W7203668984>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。nuScenes、AgiBot、Ego-Exo4D、MEVA 的同步视频。用于跨机位时序诊断。 |
| 输入、输出与几何 | 各机位独立均匀抽帧 + 题面 → 选择字母、数值或摘要。计数采用部分得分。构建标签用的轨迹不作为额外提示。 |
| 实测 | ⚠️ 标注开源 · ❌ 无训练集。HF 有四域 QA JSON，仓库提供构建与评测。须另配四域视频、访问许可与相应推理服务。 |
| 发布快照 | GitHub `8b5616f74f5a` · HF `042ce4af26ba` |
| 原表最优或参照 | 无统一总分 · MEVA 排序 Qwen2.5-7B 83.2% |
| 复现局限 | CrossViewReasoner 与 CrossView Suite 名称相近，不自动算作该基准评测。 |
| 建议切入 | 冻结总视觉 token、帧时间与机位顺序，分别跑原采样与拼图。按域报告，防止某个任务掩盖另一个任务的退化。 |

**代码核查**　选择题匹配字母。计数输出单个数值，真值 g 非零时给 max(0, 1 − |预测 − g| / |g|) 的部分分，g 为 0 时只接受 0，未解析给零。摘要用 ROUGE。三者分别解读。  
[推理与计分](<https://raw.githubusercontent.com/UTAustin-SwarmLab/CrossView/8b5616f74f5a273d3023daf02ea687fbf038aabe/vqa/vqa.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2608.15539>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7203668984&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1007/978-3-032-37464-6_15?fields=title,citationCount,citations.title>)

未核到有可归属原文分数的外部复测。CrossView Suite、CrossViewReasoner 名称相近。未见其复报四域分项。

**表格索引**　[12 车辆与机器人场景](#t12)（同表） · [12b 行人与安防场景](#t12b)（同表） · [12c 摘要 · ROUGE × 100](#t12c)（单列） · [12d 同一模型更换抽帧法](#t12d)（不合排）

<a id="t12"></a>

#### Table 12　车辆与机器人场景

原始出处　CrossView · Tab. 2

| 组别 | 模型或配置 | 原文定位 | Nu-计数 | Nu-排序 | Nu-空间 | Nu-时间 | Ag-时间 | Ag-排序 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.2 | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | **47.8** | 29.2 | 36.5 | 25.4 | <u>66.8</u> | **66.0** |
| 开放零样本 | Qwen2.5-3B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 32.5 | 36.8 | 30.1 | 32.2 | 52.0 | 50.8 |
| 开放零样本 | Qwen2.5-7B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 27.5 | 24.4 | **45.9** | 21.6 | 58.8 | <u>54.4</u> |
| 开放零样本 | Qwen3-4B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | <u>46.6</u> | **46.4** | 28.9 | 33.8 | 66.4 | 49.2 |
| 开放零样本 | Qwen3-8B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 43.2 | 41.2 | 33.1 | 36.0 | **69.6** | 49.2 |
| 开放零样本 | InternVL2-8B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 28.8 | 36.8 | 37.3 | 29.2 | 42.0 | 40.4 |
| 开放零样本 | InternVL2.5-8B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 37.1 | 28.4 | 32.1 | 33.4 | 60.0 | 46.4 |
| 开放零样本 | InternVL3.5-4B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 40.2 | 30.0 | 26.1 | <u>38.4</u> | 52.8 | 42.0 |
| 开放零样本 | InternVL3.5-14B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 46.2 | 36.4 | <u>43.3</u> | **44.8** | 54.8 | 47.6 |
| 开放零样本 | Gemma-3-4B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 44.7 | 41.6 | 18.6 | 38.2 | 50.8 | 36.8 |
| 开放零样本 | Gemma-3-12B | [CrossView Tab. 2](<https://arxiv.org/html/2608.15539v1#S4.T2>) | 43.8 | <u>43.2</u> | 26.4 | 35.6 | 60.4 | 41.2 |

表注　Nu = nuScenes，Ag = AgiBot。只列问答任务，场景来源不代表多机独立推理。 每列各自标最优和次优。 计数允许部分得分，其他选择题按字母精确匹配。

<a id="t12b"></a>

#### Table 12b　行人与安防场景

原始出处　CrossView · Tab. 3

| 组别 | 模型或配置 | 原文定位 | E-时间 | E-排序 | E-选机 | M-计数 | M-排序 | M-空间 | M-时间 | M-选机 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.2 | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 49.2 | **52.8** | **34.6** | 27.8 | 21.9 | 31.6 | 23.3 | 34.8 |
| 开放零样本 | Qwen2.5-3B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 50.0 | 48.0 | 20.6 | 22.9 | 21.9 | 41.8 | 32.5 | 27.3 |
| 开放零样本 | Qwen2.5-7B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 45.2 | 49.2 | 25.8 | 11.1 | **83.2** | 17.6 | 49.2 | 34.1 |
| 开放零样本 | Qwen3-4B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 48.8 | <u>50.0</u> | <u>33.2</u> | 20.4 | 34.7 | **49.0** | 48.9 | 34.8 |
| 开放零样本 | Qwen3-8B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 51.6 | 46.4 | 28.8 | 23.8 | 36.7 | 40.4 | 52.1 | **38.6** |
| 开放零样本 | InternVL2-8B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 28.8 | 43.6 | 20.2 | 18.9 | <u>41.4</u> | <u>47.3</u> | <u>52.8</u> | 36.6 |
| 开放零样本 | InternVL2.5-8B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | <u>54.0</u> | 41.6 | 26.0 | 16.2 | <u>41.4</u> | 35.0 | 52.5 | 30.3 |
| 开放零样本 | InternVL3.5-4B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 42.8 | 41.6 | 23.8 | 14.3 | 27.9 | 46.5 | 51.9 | 36.1 |
| 开放零样本 | InternVL3.5-14B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | **54.4** | 43.2 | 27.6 | 15.5 | 26.8 | 45.5 | **60.0** | 29.4 |
| 开放零样本 | Gemma-3-4B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 39.6 | 40.8 | 26.6 | **47.8** | 7.4 | 32.5 | 46.2 | 27.3 |
| 开放零样本 | Gemma-3-12B | [CrossView Tab. 3](<https://arxiv.org/html/2608.15539v1#S4.T3>) | 47.6 | 36.8 | 31.4 | <u>36.9</u> | 19.2 | 46.2 | 51.1 | <u>37.0</u> |

表注　E = Ego-Exo4D，M = MEVA。各题独立均匀抽帧，没有统一跨域总分。 每列各自标最优和次优。 计数允许部分得分，其他选择题按字母精确匹配。

<a id="t12c"></a>

#### Table 12c　摘要 · ROUGE × 100

原始出处　CrossView · Tab. 4

> ⚠️ **非原基准原协议说明**　从问答计分切换为文本摘要重叠度，不能与前两表取均值。

| 组别 | 模型或配置 | 原文定位 | R1-Nu | R1-E | R1-Ag | R1-M | R2-Nu | R2-E | R2-Ag | R2-M | RL-Nu | RL-E | RL-Ag | RL-M |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.2 | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 11.5 | **37.5** | **35.1** | <u>10.1</u> | 2.5 | **7.2** | <u>9.6</u> | 0.6 | 7.0 | **21.2** | 22.3 | 6.3 |
| 开放零样本 | Qwen2.5-3B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | **26.3** | 28.8 | <u>34.4</u> | 9.5 | **5.3** | <u>4.3</u> | 7.9 | 0.5 | 15.0 | 17.7 | 21.8 | 7.6 |
| 开放零样本 | Qwen2.5-7B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 24.7 | 18.6 | 33.2 | **12.3** | 4.6 | 3.7 | **11.4** | 0.3 | 15.2 | 13.1 | **24.2** | **11.5** |
| 开放零样本 | Qwen3-4B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 17.9 | 25.9 | 21.8 | 6.7 | 4.9 | <u>4.3</u> | 6.3 | **1.0** | 11.8 | 15.5 | 14.3 | 4.9 |
| 开放零样本 | Qwen3-8B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 16.4 | 28.0 | 29.1 | 6.5 | 4.5 | 3.8 | 7.5 | <u>0.8</u> | 10.9 | 16.8 | 18.4 | 5.0 |
| 开放零样本 | InternVL2-8B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 16.1 | 23.0 | 31.4 | 5.7 | 4.0 | 2.6 | 6.2 | 0.6 | 10.8 | 15.8 | 21.2 | 4.2 |
| 开放零样本 | InternVL2.5-8B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 15.9 | 26.9 | 31.0 | 9.8 | 4.1 | 3.1 | 6.1 | <u>0.8</u> | 10.8 | 17.3 | 20.3 | 6.8 |
| 开放零样本 | InternVL3.5-4B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 23.7 | <u>29.3</u> | 31.9 | 6.2 | <u>5.2</u> | 4.2 | 6.6 | 0.5 | <u>15.4</u> | <u>18.3</u> | 20.6 | 4.9 |
| 开放零样本 | InternVL3.5-14B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | <u>25.3</u> | 28.9 | 31.5 | <u>10.1</u> | 5.1 | 4.0 | 6.6 | 0.6 | **15.7** | 17.9 | 20.5 | <u>8.0</u> |
| 开放零样本 | Gemma-3-4B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 14.9 | 23.7 | 31.6 | 7.0 | 3.2 | 2.5 | 6.5 | 0.5 | 9.2 | 15.5 | 20.7 | 5.5 |
| 开放零样本 | Gemma-3-12B | [CrossView Tab. 4](<https://arxiv.org/html/2608.15539v1#S4.T4>) | 15.0 | 27.8 | 34.3 | 6.7 | 4.0 | 4.2 | 8.1 | 0.6 | 9.6 | 17.7 | <u>22.9</u> | 5.6 |

表注　按 n-gram 与最长公共子序列评摘要。域顺序均为 nuScenes、Ego-Exo4D、AgiBot、MEVA。 每列各自标最优和次优。

<a id="t12d"></a>

#### Table 12d　同一模型更换抽帧法

原始出处　CrossView · Tab. 6

> ⚠️ **非原基准原协议说明**　拼图改变视觉输入和每路可分配的分辨率，只看域内配对。

| 组别 | 模型或配置 | 原文定位 | 计数 | 时间 | 排序 | 空间 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| nuScenes | Qwen2.5-7B · Uniform | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | 27.5 | 21.6 | 24.4 | 45.9 |
| nuScenes | Qwen2.5-7B · Stitched | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | 38.0 | 26.2 | 39.6 | 46.3 |
| AgiBot | Qwen2.5-7B · Uniform | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | — | 58.8 | 54.4 | — |
| AgiBot | Qwen2.5-7B · Stitched | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | — | 58.4 | 48.4 | — |
| Ego-Exo4D | Qwen2.5-7B · Uniform | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | — | 45.2 | 49.2 | — |
| Ego-Exo4D | Qwen2.5-7B · Stitched | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | — | 53.6 | 48.0 | — |
| MEVA | Qwen2.5-7B · Uniform | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | 11.1 | 49.2 | 83.2 | 17.6 |
| MEVA | Qwen2.5-7B · Stitched | [CrossView Tab. 6](<https://arxiv.org/html/2608.15539v1#S5.T6>) | 13.3 | 52.2 | 70.9 | 34.2 |

表注　Uniform 独立抽帧。Stitched 同一时刻横拼机位。MEVA 排序由 83.2 降至 70.9，空间由 17.6 升至 34.2。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b13"></a>

### 13　MVVBench

**MVVBench: Benchmarking 4D Reasoning in Vision-Language Models**  
NeurIPS 2026 E&D · CCF A（按会议）  
[论文](<https://arxiv.org/abs/2609.30952>) · [标注及脚本](<https://huggingface.co/datasets/everex/MVVBench>) · [OpenReview](<https://api2.openreview.net/notes/search?term=MVVBench&limit=10>) · [会议海报](<https://neurips.cc/virtual/2026/poster/139519>) · [题库 JSON](<https://huggingface.co/datasets/everex/MVVBench/resolve/main/all_questions.json>) · [原表文本](<https://www.alphaxiv.org/abs/2609.30952v1.md>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。库外新增。题目要求联合多个视角，多数还需要跨时刻追踪。 |
| 输入、输出与几何 | 按 views 和题目给 2–6 路视频及选项 → 输出 Final Answer 后的选项字母（附录表 6）。未提供统一外参、深度或真值时间窗。 |
| 实测 | ⚠️ 标注开源 · ⚠️ 双视角 954 题训练子集未单列。HF 实读 608 个 sample、1,323 题，其中双视角 1,254 题。仅有题库、prepare_videos.py 与 video_mapping.csv 等，另配 Ego-Exo4D、MMPTRACK、Panoptic。 |
| 发布快照 | HF `614331fd5a9f` |
| 原表最优或参照 | GPT-5-mini 54.20% · 原表基线 |
| 复现局限 | 论文另用双视角 1,254 题做 954 / 300 留出实验，未核到题号。CrossSwitch 为视频生成，不计入 QA 追榜。 |
| 建议切入 | 优先用同一实体跨时刻匹配做压力测试，固定每路采样数。单帧、单路和动态场景须分别标记。 |

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2609.30952>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7214594574&select=id,title,doi>)

未核到有可归属原文分数的外部复测。CrossSwitch 做跨视角生成，未核到 MVVBench 问答准确率。

**表格索引**　[13 多机位时序证据 · 33 个 VLM](#t13)（同表） · [13b 视频输入与时序先验的影响](#t13b)（不合排） · [13c 按场景动静分解推理方法](#t13c)（不合排） · [13d 双视角训练与留出评测](#t13d)（单列）

<a id="t13"></a>

#### Table 13　多机位时序证据 · 33 个 VLM

原始出处　MVVBench v1 · Tab. 1

| 组别 | 模型或配置 | 原文定位 | 隐属性 | 显属性 | 隐距离 | 显距离 | 相对位姿 | 计数 | Overall |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | **GPT-5-mini †** | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | **54.20** |
| 闭源零样本 | Gemini-2.5-pro | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 60.82 | 47.11 | 72.62 | 74.07 | 53.33 | 35.20 | <u>53.51</u> |
| 闭源零样本 | Gemini-3.1-pro | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 60.82 | 47.93 | 57.14 | 58.02 | 40.00 | 34.36 | 50.19 |
| 闭源零样本 | GPT-5.4 | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 56.71 | 48.76 | 57.14 | 58.02 | 35.83 | 40.22 | 49.74 |
| 闭源零样本 | Gemini-3.0-flash † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 49.66 |
| 闭源零样本 | GPT-4.1 | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 54.56 | 37.19 | 64.29 | 62.96 | 40.00 | 41.06 | 49.13 |
| 闭源零样本 | Gemini-2.5-flash | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 54.92 | 46.28 | 70.24 | 62.96 | 39.17 | 32.68 | 48.15 |
| 闭源零样本 | GPT-5-nano | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 52.77 | 35.54 | 67.86 | 53.09 | 33.33 | 40.22 | 47.01 |
| 闭源零样本 | GPT-4.1-mini | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 50.27 | 38.84 | 64.29 | 51.85 | 40.83 | 36.59 | 45.65 |
| 闭源零样本 | GPT-5.2 † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 45.65 |
| 闭源零样本 | GPT-5.4-mini | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 45.44 | 33.06 | 59.52 | 55.56 | 40.00 | 41.62 | 44.29 |
| 闭源零样本 | Gemini-3.0-pro † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 42.78 |
| 开放零样本 | LLaVA-OneVision-72B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 55.81 | 42.98 | 65.48 | 60.49 | 48.33 | 39.11 | 50.34 |
| 开放零样本 | MiniCPM-o-2.6-8B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 57.07 | 41.32 | 55.95 | 50.62 | 30.83 | 41.90 | 48.68 |
| 开放零样本 | InternVL3.5-4B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 54.92 | 37.19 | 59.52 | 46.91 | 28.33 | 39.66 | 46.56 |
| 开放零样本 | InternVL3.5-38B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 53.67 | 39.67 | 65.48 | 49.38 | 34.17 | 35.75 | 46.26 |
| 开放零样本 | InternVL3.5-8B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 51.70 | 37.19 | 58.33 | 43.21 | 37.50 | 40.50 | 45.96 |
| 开放零样本 | InternVL3.5-14B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 52.06 | 39.67 | 64.29 | 50.62 | 19.17 | 36.59 | 44.44 |
| 开放零样本 | Qwen3-VL-32B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 46.15 | 38.02 | 57.14 | 49.38 | 37.50 | 37.71 | 43.24 |
| 开放零样本 | Qwen3-VL-4B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 43.83 | 37.19 | 63.10 | 58.02 | 41.67 | 35.20 | 42.78 |
| 开放零样本 | Qwen3-VL-8B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 45.08 | 41.32 | 59.52 | 58.02 | 40.00 | 33.24 | 42.78 |
| 开放零样本 | Qwen3.5-27B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 49.02 | 39.67 | 55.95 | 54.32 | 37.50 | 29.89 | 42.71 |
| 开放零样本 | LLaVA-OneVision-7B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 42.63 |
| 开放零样本 | Qwen3.5-35B-A3B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 49.91 | 38.02 | 55.95 | 56.79 | 36.67 | 28.21 | 42.55 |
| 开放零样本 | Gemma3-27B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 40.61 | 34.71 | 48.81 | 49.38 | 53.33 | 40.22 | 42.18 |
| 开放零样本 | Qwen3.5-9B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 47.41 | 35.54 | 47.62 | 48.15 | 35.00 | 31.56 | 40.97 |
| 开放零样本 | Cambrian-S-7B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 45.80 | 34.71 | 58.33 | 50.62 | 35.00 | 29.61 | 40.51 |
| 开放零样本 | Gemma3-12B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 40.36 |
| 开放零样本 | Qwen3.5-4B | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 45.08 | 36.36 | 53.57 | 51.85 | 31.67 | 31.01 | 40.21 |
| 开放零样本 | GLM-4.6V-Flash-9B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 39.76 |
| 开放零样本 | VideoLLaMA3-7B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 39.68 |
| 开放零样本 | Gemma3-4B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 37.94 |
| 开放零样本 | Video-LLaVA-7B † | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 34.24 |
| 人类 | Human performance | [MVVBench Tab. 1 / 5](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 85.87 | 74.38 | 86.90 | 90.12 | 58.33 | 77.09 | 80.27 |
| 参照 | Random guess (lower bound) | [MVVBench Tab. 1](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 41.50 | 32.64 | 49.70 | 47.84 | 25.00 | 25.63 | 35.81 |

表注　按附录表 5，各列题量依次 559、121、84、81、120、358，共 1,323。人类一人答完全卷，1,062 题正确。† 标出 10 行分项未核实，例如 GPT-5-mini 在公开文本中按表头加权得到 59.12%，与表 1 和 §4.2 的 54.20% 不同。保留原报 Overall，六项留空，不猜测列序。仅对全卷总分标名次。

<a id="t13b"></a>

#### Table 13b　视频输入与时序先验的影响

原始出处　MVVBench v1 · Tab. 2

> ⚠️ **非原基准原协议说明**　只读题面、额外机位、真值时间窗以及改用 Thinking 都是诊断条件，分别与 Instruct 基线配对，不进入表 13 排名。

| 组别 | 模型或配置 | 原文定位 | 隐属性 | 显属性 | 隐距离 | 显距离 | 相对位姿 | 计数 | Overall |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 参照 | Qwen3-VL-4B · 原始视图 | [MVVBench Tab. 2](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 43.83 | 37.19 | 63.10 | 58.02 | 41.67 | 35.20 | 42.78 |
| 干预 | Qwen3-VL-4B · 仅文本 | [MVVBench Tab. 2](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 39.36 | 27.27 | 57.14 | 46.91 | 44.17 | 29.05 | 37.49 |
| 干预 | Qwen3-VL-4B · 全部机位 | [MVVBench Tab. 2](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 44.72 | 35.54 | 55.95 | 55.56 | 45.00 | 37.43 | 43.31 |
| 干预 | Qwen3-VL-4B · 真值时间窗 | [MVVBench Tab. 2](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 44.72 | 41.32 | 55.95 | 59.26 | 45.83 | 35.75 | 43.69 |
| 干预 | Qwen3-VL-4B · Thinking † | [MVVBench Tab. 2](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | — | — | — | — | — | — | 40.65 |

表注　原始视图指向题面指定的机位。全部机位可能引入单路即可解题的视角。† 的相对位姿分项无法按表 5 的 120 题分母核实，保留原报总分。

<a id="t13c"></a>

#### Table 13c　按场景动静分解推理方法

原始出处　MVVBench v1 · Tab. 3

> ⚠️ **非原基准原协议说明**　改变推理提示，TADSG 还引入检测和跨视角身份匹配工具。静态与动态子集分开，读数限同文诊断。

| 组别 | 模型或配置 | 原文定位 | 静态(232) | 动态(1091) | Overall |
| --- | --- | --- | ---: | ---: | ---: |
| 专用 / 适配 | CoT | [MVVBench Tab. 3](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 52.16 | 40.51 | 42.55 |
| 专用 / 适配 | MV-Guided CoT | [MVVBench Tab. 3](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 48.28 | 44.09 | 44.82 |
| 专用 / 适配 | M3CoT | [MVVBench Tab. 3](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 49.57 | 44.45 | 45.35 |
| 专用 / 适配 | TADSG | [MVVBench Tab. 3](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | 50.00 | 47.02 | 47.54 |

表注　按表 3 抄录三种范围各自的 Overall。TADSG 先检测及重识别人物，再构建问题相关的动态图，低置信度时退回提示法。不能将收益全部归给提示。

<a id="t13d"></a>

#### Table 13d　双视角训练与留出评测

原始出处　MVVBench v1 · §4.5 / App. G

> ⚠️ **非原基准原协议说明**　从 1,254 道双视角问题中留 300 题测试，其余 954 题训练。该设置不再是 1,323 道全卷零样本评测。

| 组别 | 模型或配置 | 原文定位 | 双视角准确率 |
| --- | --- | --- | ---: |
| 开放零样本 | Qwen3-VL-4B-Instruct | [MVVBench §4.5](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | <u>43.67</u> |
| 专用 / 适配 | **+ DAPO · LoRA** | [MVVBench §4.5](<https://www.alphaxiv.org/abs/2609.30952v1.md>) | **47.67** |

表注　§4.5 正文报告 43.67% → 47.67%，奖励为选项字母精确匹配。未核到单独的 300 题清单，不能直接沿用随机划分。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b14"></a>

### 14　X-Stream

**X-Stream: Exploring MLLMs as Multiplexers for Multi-Stream Understanding**  
ECCV 2026 · CCF B · DOI `10.1007/978-3-032-37083-9_5`  
[论文](<https://arxiv.org/abs/2606.02482>) · [项目](<https://peiwensun2000.github.io/xstream/>) · [仓库](<https://github.com/PeiwenSun2000/X-Stream>) · [数据](<https://huggingface.co/datasets/spw2000/X-stream>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/3686>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。2–5 路流进入同一模型。涵盖同时窗、多视角、多设备，涉及视角或流之间的引用与协作。 |
| 输入、输出与几何 | 空间拼接或按时间交替送入视频、时间戳与查询 → 按条件静默或应答。主表空间拼接，Qwen3-235B-A22B 裁判，无统一真值位姿或深度。 |
| 实测 | 🔓 完全开源 · ✅ 训练集开源。HF 的 eval_relative.json 按行实读 628 组、4,222 个 verified_responses，论文报 451 takes、4,220 题。训练 JSON 及视频压缩分卷抽读 HTTP 206，仓库有在线推理与评分。 |
| 发布快照 | GitHub `7eaf7ba5bc99` · HF `eb3e571f79cc` |
| 原表最优或参照 | Gemini 3 Pro 49.60 分 · 含时机的 Overall |
| 复现局限 | 按文件计 3,678 条标 False、536 条 True、8 条空值。原论文全卷得分不能视作纯跨镜头子集分。 |
| 建议切入 | 按 can_answer_with_single_stream 分层。固定平均视频 token 速率，分开测拼接与时分复用，报告提前回答与漏答。 |

**代码核查**　流式提示允许回答 Silent，评分器先跳过占位符。以首次实际回复相对人类回答时点的延迟计，future / proactive 的接受窗为 0–2 秒，其余为 0–0.1 秒。超前、超时或未回答计零，窗内才交给裁判。  
[流式提示](<https://raw.githubusercontent.com/PeiwenSun2000/X-Stream/HEAD/prompts/streaming_prompt/system_prompt.txt>) · [时机判分](<https://raw.githubusercontent.com/PeiwenSun2000/X-Stream/main/third_party/stream-eval/stream_eval/main.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.02482>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7163210006&per_page=150&select=id,title,doi,publication_date>)

未核到有可归属原文分数的外部复测。后续的自动驾驶流式基准使用独立任务与评分。未核到 X-Stream 的完整复测。

**表格索引**　[14 在线流式问答 · 空间复用](#t14)（同表） · [14b 空间、时间与语义复用 · 四类能力](#t14b)（不合排） · [14c 空间、时间与语义复用 · 按流数划分](#t14c)（不合排） · [14d 附加音频与复用方式](#t14d)（不合排）

<a id="t14"></a>

#### Table 14　在线流式问答 · 空间复用

原始出处　X-Stream v3 · Tab. 2

| 组别 | 模型或配置 | 原文定位 | Overall | 即时 | 回溯 | 前瞻 | 综合 | ER↓ | NR↓ | 单流 | 协作 | 跨流指代 | 跨流交互 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | **Gemini 3 Pro** | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | **49.60** | **73.38** | **72.23** | **20.77** | **82.04** | 73.13 | **0.23** | **72.45** | **71.16** | **74.79** | **66.96** |
| 闭源零样本 | GPT-5 | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 27.78 | 44.28 | 37.18 | 6.51 | 59.83 | 81.73 | 1.14 | 39.08 | 44.12 | 52.75 | 45.65 |
| 闭源零样本 | GPT-4o | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 22.46 | 37.28 | 32.72 | 4.05 | 47.01 | 87.14 | 0.74 | 34.83 | 34.90 | 43.77 | 37.52 |
| 闭源零样本 | Doubao-Seed-1.8 | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | <u>36.79</u> | 55.49 | <u>57.18</u> | <u>14.52</u> | 59.13 | 66.19 | 3.95 | 47.55 | 35.69 | 56.52 | 60.82 |
| 开放零样本 | Qwen2.5-VL-7B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 25.49 | 40.02 | 36.02 | 8.34 | 45.28 | 68.10 | 11.36 | 43.80 | 41.43 | 42.72 | 40.01 |
| 开放零样本 | Qwen2.5-Omni-7B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 26.82 | 41.96 | 41.17 | 9.03 | 45.04 | <u>53.19</u> | 22.51 | 38.60 | 40.80 | 41.86 | 44.35 |
| 开放零样本 | Qwen3-VL-8B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 26.78 | 43.41 | 33.30 | 7.53 | 51.01 | 78.40 | 6.50 | 49.88 | 43.41 | 33.30 | 51.01 |
| 开放零样本 | Qwen3-Omni-30B-A3B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 34.28 | <u>63.92</u> | 53.40 | 0.61 | <u>69.16</u> | 98.81 | <u>0.27</u> | <u>63.41</u> | 55.68 | <u>66.08</u> | 56.58 |
| 开放零样本 | Qwen3-VL-30B-A3B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 34.19 | 52.09 | 38.54 | 14.46 | 57.26 | 73.91 | 1.18 | 54.68 | <u>57.90</u> | 65.98 | <u>65.22</u> |
| Open-Source · Streaming | Dispider | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 15.44 | 21.71 | 19.29 | 8.09 | 23.90 | 55.63 | 7.26 | 38.01 | 21.97 | 23.65 | 31.37 |
| Open-Source · Streaming | VideoLLM-online-8B | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 8.48 | 15.00 | 15.53 | 0.03 | 17.67 | 99.10 | 0.66 | 13.15 | 16.90 | 10.15 | 6.70 |
| Open-Source · Streaming | MMDuet2 | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 6.79 | 11.76 | 10.37 | 1.44 | 11.27 | **31.49** | 54.11 | 15.84 | 14.44 | 9.16 | 4.96 |
| 人类 | Human Preference | [X-Stream Tab. 2](<https://arxiv.org/html/2606.02482v3#S5.T2>) | 91.84 | 91.73 | 95.19 | 85.10 | 97.50 | 9.50 | 2.55 | 94.12 | 92.05 | 90.10 | 98.55 |

表注　Overall 是重标到 0–100 的在线评分，含响应时机。能力列剔除时机影响。ER 为提前回答率，NR 为不响应率，均越低越好。原文人类偏好作独立参照。

<a id="t14b"></a>

#### Table 14b　空间、时间与语义复用 · 四类能力

原始出处　X-Stream v3 · Tab. 4

> ⚠️ **非原基准原协议说明**　输入分别改为空间拼接、时序交错和语义选择，按同一模型分开读。保留原表分值，不与在线 Overall 混排。

| 组别 | 模型或配置 | 原文定位 | 单流 | 协作 | 跨流指代 | 跨流交互 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Qwen3-Omni-30B-A3B · Spatial | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 63.41 | 55.68 | 66.08 | 56.58 |
| 干预 | Qwen3-Omni-30B-A3B · Time | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 69.78 | 58.76 | 58.62 | 69.14 |
| 干预 | Qwen3-Omni-30B-A3B · Semantic | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 61.58 | 52.13 | 55.34 | 59.03 |
| 干预 | Gemini 3 Pro · Spatial | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 72.45 | 71.16 | 74.79 | 66.96 |
| 干预 | Gemini 3 Pro · Time | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 79.62 | 75.13 | 67.08 | 80.74 |
| 干预 | Gemini 3 Pro · Semantic | [X-Stream Tab. 4](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 70.30 | 66.64 | 70.92 | 68.94 |

表注　原表能力列不计响应时机。Gemini 3 Pro 的跨流指代在空间拼接下为 74.79，切换为时分后降到 67.08。

<a id="t14c"></a>

#### Table 14c　空间、时间与语义复用 · 按流数划分

原始出处　X-Stream v3 · Tab. 5

> ⚠️ **非原基准原协议说明**　输入分别改为空间拼接、时序交错和语义选择，按同一模型分开读。保留原表分值，不与在线 Overall 混排。

| 组别 | 模型或配置 | 原文定位 | N=2 | N=3 | N=4 | N=5 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Qwen3-Omni-30B-A3B · Spatial | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 36.61 | 36.88 | 34.22 | 25.84 |
| 干预 | Qwen3-Omni-30B-A3B · Time | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 40.55 | 36.17 | 35.83 | 25.44 |
| 干预 | Qwen3-Omni-30B-A3B · Semantic | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 36.15 | 38.46 | 40.64 | 29.82 |
| 干预 | Gemini 3 Pro · Spatial | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 57.47 | 19.86 | 30.48 | 22.81 |
| 干预 | Gemini 3 Pro · Time | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 58.09 | 24.19 | 31.76 | 22.14 |
| 干预 | Gemini 3 Pro · Semantic | [X-Stream Tab. 5](<https://arxiv.org/html/2606.02482v3#S5.T5>) | 55.50 | 26.89 | 41.25 | 31.06 |

表注　不同流数的题目构成也会变化，不能将跨列差值归因于增加摄像机。

<a id="t14d"></a>

#### Table 14d　附加音频与复用方式

原始出处　X-Stream v3 · Tab. 6

> ⚠️ **非原基准原协议说明**　音频输入与复用策略发生变化。两模型的音频增益方向都随复用方式改变。

| 组别 | 模型或配置 | 原文定位 | 有音频 | 无音频 |
| --- | --- | --- | ---: | ---: |
| 干预 | Qwen3-Omni-30B-A3B · 空分 | [X-Stream Tab. 6](<https://arxiv.org/html/2606.02482v3#S5.T7>) | 34.28 | 29.40 |
| 干预 | Qwen3-Omni-30B-A3B · 时分 | [X-Stream Tab. 6](<https://arxiv.org/html/2606.02482v3#S5.T7>) | 26.57 | 30.37 |
| 干预 | Gemini 3 Pro · 空分 | [X-Stream Tab. 6](<https://arxiv.org/html/2606.02482v3#S5.T7>) | 49.60 | 46.13 |
| 干预 | Gemini 3 Pro · 时分 | [X-Stream Tab. 6](<https://arxiv.org/html/2606.02482v3#S5.T7>) | 41.52 | 45.84 |

表注　空分时直接叠加音轨。保留同一模型、同一复用策略的两种音频配置。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b15"></a>

### 15　CVBench · 跨视角人物

**Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding**  
CVPR 2026 · CCF A · DOI `10.1109/cvpr54509.2026.00672`  
[项目](<https://gtc-gh.github.io/CVBench/>) · [仓库](<https://github.com/gtc-gh/CVBench>) · [数据](<https://huggingface.co/datasets/gtc-hf/CVBench>) · [会场 / 论文集](<https://cvpr.thecvf.com/virtual/2026/poster/40155>) · [空间标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_spatial.json>) · [时序标注](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/annotations/annotations_temporal.json>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。同一人物的四路同步画面，空间题用四张图，时序题用四段片段。任务含身份对齐、遮挡与部位接触。 |
| 输入、输出与几何 | views + question + answers → 五选一。标准题无显式相机外参或深度输入。原版和后续公开版分列。 |
| 实测 | ⚠️ 标注开源 · ❌ 无训练集。GitHub 公开两份 JSON，空间 1,508 题，时序 1,492 题。HF 媒体需同意条款，匿名图片请求 401。1,686 题用到 Ego-Exo4D，另需授权下载与抽帧。 |
| 发布快照 | GitHub `284b61719f28` · HF `8a65b24019b7` |
| 原表最优或参照 | 原表 Gemini-2.5-Pro 38.6% / 34.9% · 空间 / 时序 |
| 复现局限 | 12 月 18 日官网新增独立复测。因公开版调整了题目，不能用更新后的 38.5 与原卷 34.9 直接计算提升。 |
| 建议切入 | 固定公开版的题目哈希和解码方式。先分空间、时序跑通，再按遮挡与关联失败分桶。 |

**代码核查**　公开版 parse_letter 接收单个可选字母，或读取明确声明的最终选项。题面使用 answers 内的 A–E，gt_answer 仅用于核对。  
[公开版解析](<https://raw.githubusercontent.com/gtc-gh/CVBench/main/evaluation/common.py>)

**后续工作 0 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.1109/CVPR54509.2026.00672>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7241733042&per_page=150&select=id,title,doi,publication_date>) · [Semantic Scholar](<https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/cvpr54509.2026.00672?fields=title,citationCount,citations.title>)

未核到有可归属原文分数的外部复测。名称近似的 CV-Bench 是另一套常见单图评测。此处只采 Guo 等人的四路同步数据。官网更新计为一份榜单，不计论文。

**表格索引**　[15 论文版 · 空间](#t15)（同表） · [15b 论文版 · 时序](#t15b)（同表） · [15c 官网复测 · 空间](#t15c)（单列） · [15d 官网复测 · 时序](#t15d)（单列）

<a id="t15"></a>

#### Table 15　论文版 · 空间

原始出处　CVBench · Tab. 2 / 官网 Main Results

| 组别 | 模型或配置 | 原文定位 | All | 计数 | 身份 | 接触 | 遮挡 | 部位接触 | 动作计数 | 粗粒度 | 细粒度 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | Gemini-2.5-Flash | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 37.1 | 39.8 | 40.1 | <u>41.7</u> | 34.9 | 32.5 | 33.4 | 40.5 | 33.6 |
| 闭源零样本 | GPT-5 | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | <u>38.4</u> | <u>40.5</u> | <u>41.0</u> | **42.2** | <u>37.0</u> | **35.5** | <u>34.1</u> | **41.2** | <u>35.5</u> |
| 闭源零样本 | **Gemini-2.5-Pro** | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | **38.6** | **41.6** | 39.8 | 41.4 | **38.8** | <u>35.4</u> | **34.7** | <u>40.9</u> | **36.3** |
| 开放零样本 | DeepSeek-VL2-Small | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 27.6 | 28.5 | 33.8 | 28.7 | 26.6 | 23.0 | 25.1 | 30.3 | 24.9 |
| 开放零样本 | Qwen2.5-VL-7B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 27.2 | 28.4 | 33.1 | 28.3 | 25.1 | 23.4 | 24.8 | 29.9 | 24.4 |
| 开放零样本 | LLaVA-OneVision-7B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 27.4 | 29.8 | 34.0 | 28.1 | 24.2 | 22.9 | 25.3 | 30.6 | 24.1 |
| 开放零样本 | InternVL2.5-26B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 31.5 | 34.0 | 37.8 | 34.5 | 28.1 | 26.7 | 27.9 | 35.4 | 27.6 |
| 开放零样本 | Qwen2.5-VL-72B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 33.3 | 35.8 | 39.7 | 34.8 | 30.0 | 28.1 | 31.2 | 36.8 | 29.8 |
| 开放零样本 | LLaVA-OneVision-72B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 33.3 | 36.7 | 39.2 | 36.1 | 29.5 | 29.3 | 29.1 | 37.3 | 29.3 |
| 开放零样本 | InternVL3-78B | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 34.8 | 38.2 | **41.5** | 35.8 | 31.1 | 30.1 | 32.0 | 38.5 | 31.1 |
| 人类 | Human | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 94.4 | 96.3 | 98.1 | 95.7 | 92.4 | 90.5 | 93.3 | 96.7 | 92.1 |
| 参照 | Random | [CVBench Tab. 2](<https://gtc-gh.github.io/CVBench/#results>) | 20.0 | 20.2 | 19.9 | 20.1 | 19.7 | 20.3 | 19.8 | 20.1 | 19.9 |

表注　按原表 All 排序标记，粗、细两个子集不等大。官方结果页逐列转录。未将无图盲答放入视觉榜。

<a id="t15b"></a>

#### Table 15b　论文版 · 时序

原始出处　CVBench · Tab. 3 / 官网 Main Results

| 组别 | 模型或配置 | 原文定位 | All | 轨迹 | 重复 | 运动 | 局部重复 | 局部顺序 | 局部接触 | 粗粒度 | 细粒度 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | Gemini-2.5-Flash | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 33.2 | 28.4 | <u>36.3</u> | 38.5 | <u>32.8</u> | 29.1 | **34.2** | 34.4 | <u>32.0</u> |
| 闭源零样本 | GPT-5 | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | <u>33.7</u> | **31.1** | 35.9 | <u>39.8</u> | 30.9 | **32.6** | 32.0 | <u>35.6</u> | 31.8 |
| 闭源零样本 | **Gemini-2.5-Pro** | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | **34.9** | <u>30.9</u> | **37.4** | 39.1 | **35.7** | <u>31.9</u> | <u>34.0</u> | **35.8** | **33.9** |
| 开放零样本 | DeepSeek-VL2-Small | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 25.2 | 22.8 | 28.1 | 33.1 | 23.1 | 22.5 | 21.9 | 28.0 | 22.5 |
| 开放零样本 | Qwen2.5-VL-7B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 26.0 | 22.4 | 28.9 | 34.5 | 24.0 | 23.1 | 23.3 | 28.6 | 23.5 |
| 开放零样本 | LLaVA-OneVision-7B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 25.4 | 22.5 | 28.0 | 32.2 | 23.8 | 23.5 | 22.7 | 27.6 | 23.3 |
| 开放零样本 | InternVL2.5-26B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 29.7 | 27.9 | 32.4 | 37.1 | 27.7 | 26.9 | 26.1 | 32.5 | 26.9 |
| 开放零样本 | Qwen2.5-VL-72B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 32.5 | 30.4 | 34.0 | **40.9** | 30.0 | 30.5 | 29.1 | 35.1 | 29.9 |
| 开放零样本 | LLaVA-OneVision-72B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 32.0 | 29.5 | 35.8 | 38.8 | 31.3 | 28.9 | 27.9 | 34.7 | 29.4 |
| 开放零样本 | InternVL3-78B | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 32.8 | 30.8 | 35.3 | <u>39.8</u> | 32.2 | 29.8 | 28.9 | 35.3 | 30.3 |
| 人类 | Human | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 93.5 | 93.7 | 96.1 | 97.2 | 91.8 | 90.3 | 92.0 | 95.7 | 91.4 |
| 参照 | Random | [CVBench Tab. 3](<https://gtc-gh.github.io/CVBench/#results>) | 20.0 | 19.8 | 20.3 | 19.9 | 20.2 | 20.2 | 19.7 | 20.0 | 20.0 |

表注　按原表 All 排序标记，粗、细两个子集不等大。官方结果页逐列转录。未将无图盲答放入视觉榜。

<a id="t15c"></a>

#### Table 15c　官网复测 · 空间

原始出处　CVBench · 官网 Latest open-source models · 2026-12-18

> ⚠️ **非原基准原协议说明**　作者为发布与复现调整了部分内容，官网对公开版补测，模型和设置均有变。

| 组别 | 模型或配置 | 原文定位 | All | 计数 | 身份 | 接触 | 遮挡 | 部位接触 | 动作计数 | 粗粒度 | 细粒度 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 开放零样本 | Qwen3.5-9B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 37.0 | **33.7** | 31.4 | **47.1** | 29.0 | 39.6 | 41.3 | <u>37.4</u> | 36.7 |
| 开放零样本 | Qwen3.5-27B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 37.5 | 28.6 | <u>36.0</u> | 45.4 | 28.6 | 42.2 | <u>43.9</u> | 36.7 | 38.3 |
| 开放零样本 | Qwen3.5-35B-A3B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 37.3 | 28.6 | 34.5 | 44.2 | <u>33.3</u> | 43.0 | 40.4 | 35.7 | <u>38.9</u> |
| 开放零样本 | Qwen3.6-27B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | <u>37.8</u> | <u>31.7</u> | **37.5** | 45.8 | 27.8 | 41.9 | 42.2 | **38.4** | 37.3 |
| 开放零样本 | Qwen3.6-35B-A3B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 36.9 | 27.0 | 34.5 | 45.4 | 25.9 | <u>44.4</u> | <u>43.9</u> | 35.6 | 38.1 |
| 开放零样本 | Qwen3.8-27B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 36.6 | 28.6 | 34.5 | <u>46.7</u> | 31.4 | 42.6 | 36.1 | 36.6 | 36.7 |
| 开放零样本 | Qwen3.8-Flash-Next | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 37.1 | 28.6 | <u>36.0</u> | 45.0 | 31.4 | 39.3 | 42.6 | 36.5 | 37.7 |
| 开放零样本 | **Qwen4-35B-A3B** | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | **38.1** | 29.4 | 35.6 | 45.8 | **35.3** | **44.8** | 37.4 | 36.9 | **39.2** |
| 开放零样本 | LLaVA-OneVision-2-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 34.1 | 30.2 | 31.4 | 43.8 | 26.7 | 35.6 | 37.0 | 35.1 | 33.1 |
| 开放零样本 | LLaVA-OneVision-2.5-4B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 34.4 | 28.2 | 27.2 | 43.3 | 30.2 | 39.6 | 37.8 | 32.9 | 35.9 |
| 开放零样本 | LLaVA-OneVision-2.5-9B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 36.9 | 30.2 | 27.6 | **47.1** | 30.6 | 40.4 | **45.7** | 34.9 | <u>38.9</u> |
| 开放零样本 | Molmo2-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 32.3 | 26.2 | 29.9 | 33.3 | 28.6 | 36.7 | 39.1 | 29.8 | 34.8 |
| 开放零样本 | Molmo3-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 32.8 | 26.6 | 30.7 | 36.7 | 30.6 | 37.4 | 34.8 | 31.3 | 34.3 |

表注　按原表 All 排序标记，粗、细两个子集不等大。每段至多 8 帧，关闭思考，贪婪解码。Molmo3 对时序题采用单裁剪。

<a id="t15d"></a>

#### Table 15d　官网复测 · 时序

原始出处　CVBench · 官网 Latest open-source models · 2026-12-18

> ⚠️ **非原基准原协议说明**　作者为发布与复现调整了部分内容，官网对公开版补测，模型和设置均有变。

| 组别 | 模型或配置 | 原文定位 | All | 轨迹 | 重复 | 运动 | 局部重复 | 局部顺序 | 局部接触 | 粗粒度 | 细粒度 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 开放零样本 | Qwen3.5-9B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 35.5 | 39.6 | <u>29.6</u> | 35.0 | 32.1 | 39.2 | 37.6 | 34.7 | 36.3 |
| 开放零样本 | Qwen3.5-27B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 37.8 | 38.8 | 24.8 | 40.8 | **40.1** | 40.8 | <u>41.6</u> | 34.8 | **40.8** |
| 开放零样本 | Qwen3.5-35B-A3B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 36.6 | <u>41.2</u> | 22.4 | 40.0 | 29.8 | <u>43.2</u> | **42.7** | 34.5 | 38.6 |
| 开放零样本 | **Qwen3.6-27B** | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | **38.5** | 38.0 | **31.6** | 41.3 | <u>37.7</u> | 41.6 | 41.2 | <u>36.9</u> | <u>40.2</u> |
| 开放零样本 | Qwen3.6-35B-A3B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 35.7 | 40.8 | 23.2 | 38.8 | 32.1 | 41.6 | 37.6 | 34.3 | 37.1 |
| 开放零样本 | Qwen3.8-27B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 36.7 | **45.3** | 21.6 | <u>41.7</u> | 30.6 | 40.8 | 40.4 | 36.2 | 37.2 |
| 开放零样本 | Qwen3.8-Flash-Next | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 34.4 | <u>41.2</u> | 20.8 | 40.0 | 25.4 | 41.2 | 38.0 | 34.0 | 34.9 |
| 开放零样本 | Qwen4-35B-A3B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | <u>37.9</u> | 40.0 | 27.6 | **46.3** | 26.2 | **45.6** | <u>41.6</u> | **38.0** | 37.8 |
| 开放零样本 | LLaVA-OneVision-2-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 33.8 | 36.7 | 24.0 | 34.2 | 34.1 | 37.2 | 36.9 | 31.6 | 36.1 |
| 开放零样本 | LLaVA-OneVision-2.5-4B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 33.1 | 37.1 | 18.0 | 36.3 | 27.8 | 40.0 | 39.6 | 30.5 | 35.8 |
| 开放零样本 | LLaVA-OneVision-2.5-9B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 32.4 | 38.8 | 18.4 | 36.7 | 25.8 | 38.4 | 36.1 | 31.3 | 33.4 |
| 开放零样本 | Molmo2-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 32.8 | 38.8 | 25.6 | 38.3 | 30.2 | 34.4 | 29.8 | 34.2 | 31.5 |
| 开放零样本 | Molmo3-8B | [CVBench 官网 12.18](<https://gtc-gh.github.io/CVBench/#latest-models>) | 33.1 | 36.7 | 22.8 | 40.4 | 31.3 | 36.0 | 31.4 | 33.3 | 32.9 |

表注　按原表 All 排序标记，粗、细两个子集不等大。每段至多 8 帧，关闭思考，贪婪解码。Molmo3 对时序题采用单裁剪。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b16"></a>

### 16　EgoExoBench

**EgoExoBench: A Benchmark for First- and Third-person View Video Understanding in MLLMs**  
NeurIPS 2025 D&B · CCF A（按会议） · DOI `10.52202/085713-3891`  
[论文](<https://arxiv.org/abs/2507.18342>) · [仓库](<https://github.com/ayiyayi/EgoExoBench>) · [数据](<https://huggingface.co/datasets/Heleun/EgoExoBench_MCQ>) · [会场 / 论文集](<https://proceedings.neurips.cc/paper_files/paper/2025/hash/a974bceb4d1af7d46673d1876482bd4f-Abstract-Datasets_and_Benchmarks_Track.html>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。第一、第三人称配对视频，跨场景判断主体身份、方向与事件先后。加入的是跨视角对照，非纯动作问答。 |
| 输入、输出与几何 | 按任务提供第一人称视频、外部镜头和候选片段或选项 → A–D。按规则抽字母。部分源预先叠人物框，未提供统一深度。 |
| 实测 | ⚠️ 数据需授权 · ❌ 无公开训练划分。GitHub 有 VLMEvalKit 适配，HF 列出 TSV、3 个抽帧与 12 个视频分卷。匿名实测标注、视频与帧均为 401，须登录并接受数据条件。正文报 7,330 题。 |
| 发布快照 | GitHub `94fee9673942` · HF `d932b345db19` |
| 原表最优或参照 | Gemini 2.5 Pro 51.7% · 附录 Tab. 4 |
| 复现局限 | 正文段落写 Qwen2.5-VL-72B 47.0%，表 1 与附录表 4 均为 44.7%，据两表记录。 |
| 建议切入 | 先跑 EWI 穿戴者识别、DP 方向、AO 顺序。对照同一时段只看单路的错例。 |

**代码核查**　题面按 question、options 和 response_format 拼接。VLMEvalKit 默认 exact_matching，也支持切到模型裁判，复测应固定判分分支。  
[输入与评测](<https://raw.githubusercontent.com/ayiyayi/EgoExoBench/main/vlmeval/dataset/egoexobench.py>)

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2507.18342>) · [引用清单](<https://api.openalex.org/works?filter=cites:W4415234026&per_page=150&select=id,title,doi,publication_date>)

#### 2026-12-01　MEANDER / MapMaker　·　[Table 16c](#t16c)

**MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models**  
arXiv 2026 · 方法 · [arXiv 2612.02737](<https://arxiv.org/abs/2612.02737>) · [Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) · [会议 / 项目 / 模型](<https://raphoo.github.io/MEANDER/>) · GitHub 未核实

- **方法与底座**　为七种冻结视觉语言模型额外提供 MapMaker 地图，检查对不依赖相机运动的问题是否仍有效。
- **协议**　匹配与视点转换取 4,357 题，时间任务取 300 题。输入附图，表中只给原分和百分点变化。
- **读数**　Qwen3-8B 两组 36.5 / 33.0，加入地图分别变化 −2.0 / +0.3 个百分点。

**表格索引**　[16 跨第一及第三人称问答 · 11 项](#t16)（同表） · [16b 330 题 · 人类限时参照](#t16b)（单列） · [16c MapMaker · 对运动不敏感的子集](#t16c)（不合排）

<a id="t16"></a>

#### Table 16　跨第一及第三人称问答 · 11 项

原始出处　EgoExoBench · Tab. 1 + 附录 Tab. 4

| 组别 | 模型或配置 | 原文定位 | Avg. | TR | AR | OR | PR | EWI | DP | BPA | AP | AO | SA | SE |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | Claude-3.7-Sonnet | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 31.3 | 33.4 | 33.0 | 35.1 | 30.6 | 37.8 | 30.0 | 33.3 | 26.0 | 28.5 | 30.2 | 26.4 |
| 闭源零样本 | GPT-4o | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 38.5 | 52.9 | 44.6 | <u>57.4</u> | 48.0 | 41.6 | 24.1 | 37.1 | 27.7 | 26.1 | 37.4 | 26.3 |
| 闭源零样本 | GPT-o4-mini | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | <u>48.0</u> | **65.3** | <u>45.2</u> | 56.8 | <u>53.7</u> | <u>73.8</u> | 30.0 | 40.0 | 46.4 | **35.9** | **51.5** | <u>30.1</u> |
| 闭源零样本 | **Gemini 2.5 Pro** | [EgoExo Tab. 4](<https://arxiv.org/html/2507.18342v1#A2.T4>) | **51.7** | <u>63.1</u> | **52.1** | **67.3** | **56.8** | **76.0** | **38.0** | <u>47.7</u> | <u>50.8</u> | <u>33.9</u> | 49.3 | **33.4** |
| 开放零样本 | Qwen2.5-VL-7B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 32.8 | 40.2 | 34.4 | 45.5 | 36.0 | 26.4 | 30.7 | 34.5 | 19.2 | 31.0 | 37.1 | 26.1 |
| 开放零样本 | Qwen2.5-VL-32B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 39.7 | 43.3 | 40.1 | 50.4 | 42.3 | 41.7 | 34.0 | 42.4 | 38.6 | 31.1 | 45.8 | 27.5 |
| 开放零样本 | Qwen2.5-VL-72B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 44.7 | 51.0 | 43.5 | 56.6 | 49.7 | 56.7 | <u>37.0</u> | **48.1** | 39.9 | 33.6 | 46.1 | 29.9 |
| 开放零样本 | InternVL3-8B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 31.3 | 36.8 | 30.9 | 37.0 | 27.2 | 16.5 | 33.7 | 37.2 | 27.4 | 29.8 | 47.2 | 20.9 |
| 开放零样本 | InternVL3-14B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 35.1 | 38.8 | 31.9 | 43.5 | 31.8 | 30.5 | 29.0 | 41.1 | 33.9 | 32.9 | 48.1 | 24.2 |
| 开放零样本 | InternVL3-78B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 41.4 | 50.6 | 37.3 | 48.9 | 39.0 | 46.9 | 32.3 | 38.0 | **51.0** | 31.5 | <u>50.6</u> | 29.5 |
| 开放零样本 | LLaVA-OV-7B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 29.5 | 30.7 | 28.7 | 34.0 | 28.0 | 22.7 | 27.0 | 31.4 | 21.7 | 29.3 | 44.1 | 26.8 |
| 开放零样本 | LLaVA-Video-7B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 31.2 | 33.9 | 29.1 | 35.4 | 27.0 | 29.0 | 27.0 | 36.4 | 23.5 | 28.9 | 43.8 | 28.9 |
| 开放零样本 | NVILA-8B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 29.6 | 30.0 | 25.0 | 30.8 | 31.6 | 23.6 | 27.0 | 37.7 | 24.4 | 26.2 | 44.5 | 24.8 |
| 开放零样本 | EgoGPT-7B | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 29.6 | 29.8 | 29.5 | 35.6 | 30.4 | 22.3 | 26.3 | 32.1 | 22.3 | 29.4 | 40.1 | 27.6 |

表注　完整四选一。TR / AR / OR / PR 为任务、动作、对象、人物对应。EWI / DP / BPA 为穿戴者、方向、局部动作。AP / AO / SA / SE 为预测、排序、序列对齐、技能评估。仅用其整体与跨视角分项作参照。

<a id="t16b"></a>

#### Table 16b　330 题 · 人类限时参照

原始出处　EgoExoBench · Tab. 1 上

> ⚠️ **非原基准原协议说明**　样本量、作答时间均与全量模型实验不同。

| 组别 | 模型或配置 | 原文定位 | Avg. | TR | AR | OR | PR | EWI | DP | BPA | AP | AO | SA | SE |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | Claude-3.7-Sonnet | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 32.8 | 47.1 | <u>30.0</u> | 36.7 | <u>46.7</u> | <u>33.3</u> | <u>30.0</u> | 26.7 | 20.0 | 30.0 | <u>30.0</u> | **30.0** |
| 闭源零样本 | GPT-4o | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | <u>38.5</u> | <u>53.8</u> | <u>30.0</u> | <u>60.0</u> | **56.7** | <u>33.3</u> | 26.7 | <u>30.0</u> | <u>26.7</u> | <u>33.3</u> | **43.3** | **30.0** |
| 开放零样本 | **Qwen2.5-VL-72B** | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | **48.5** | **56.7** | **46.7** | **66.7** | **56.7** | **56.7** | **43.3** | **46.7** | **46.7** | **43.3** | **43.3** | <u>26.7</u> |
| 人类 | Human (1min) | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 64.6 | 72.2 | 58.9 | 62.2 | 70.0 | 91.1 | 78.9 | 53.3 | 68.9 | 61.1 | 60.0 | 34.4 |
| 人类 | Human (3min) | [EgoExo Tab. 1](<https://arxiv.org/html/2507.18342v1#S4.T1>) | 90.1 | 95.5 | 90.0 | 92.2 | 94.4 | 100.0 | 96.7 | 85.5 | 91.1 | 87.8 | 88.9 | 68.9 |

表注　每项随机抽 30 道。人类分 1 分钟与 3 分钟作答。

<a id="t16c"></a>

#### Table 16c　MapMaker · 对运动不敏感的子集

原始出处　MEANDER v2 · Tab. A5

> ⚠️ **非原基准原协议说明**　匹配与视点转换取 4,357 题，时间任务取 300 题。输入附图，表中只给原分和百分点变化。

| 组别 | 模型或配置 | 原文定位 | 匹配与转换 | Δ匹配(pp) | 时序 | Δ时序(pp) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 干预 | Qwen2.5-7B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 27.2 | -0.8 | 29.0 | -1.0 |
| 干预 | Qwen3-8B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 36.5 | -2.0 | 33.0 | +0.3 |
| 干预 | Qwen3-4B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 33.2 | -1.9 | 29.3 | +1.3 |
| 干预 | Gemma3-4B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 26.5 | +0.1 | 23.0 | +4.7 |
| 干预 | InternVL3-8B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 29.3 | -0.5 | 30.0 | -2.0 |
| 干预 | Gemma3-12B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 28.3 | -0.1 | 33.7 | -1.7 |
| 干预 | Gemma4-12B | [MEANDER Tab. A5](<https://arxiv.org/html/2612.02737v2#A6.T5>) | 31.5 | -0.4 | 32.0 | +1.0 |

表注　仅抄录原始准确率和变化量。原文用灰色表示退化预测，详见表 A5。不将增量误作准确率。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b17"></a>

### 17　CVSBench · 视点定位

**CVSBench: A Comprehensive Benchmark for Cross-view Spatial Reasoning and Dreaming**  
ECCV 2026 · CCF B · DOI `10.1007/978-3-032-37369-4_27`  
[论文](<https://arxiv.org/abs/2606.22476>) · [项目](<https://earth-insights.github.io/CVSBench/>) · [仓库](<https://github.com/earth-insights/CVSBench>) · [数据](<https://huggingface.co/datasets/zlyzlyzly/CVSBench>) · [会场 / 论文集](<https://eccv.ecva.net/virtual/2026/poster/3401>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。只取同时依赖卫星图与街景的 FOV 视向选择，而普通 G2S / S2G 只输入一张图。 |
| 输入、输出与几何 | 一张街景配卫星候选箭头，或带方向的卫星图与候选街景 → 选项。候选箭头是显式几何提示，无深度。 |
| 实测 | 🔓 完全开源 · 定位题 · ✅ 训练集开源。官方仓库含评分脚本，HF 图像可抽读。arrow_select 和 arrow_street 的 train / test 文件分别实读 1,441 / 1,102 与 963 / 673 行，行数不等于展开后的题量。 |
| 发布快照 | GitHub `091c6b274470` · HF `14d49d5429d4` |
| 原表最优或参照 | Qwen3-VL-8B 42.30% 选箭头 · GPT-5-chat 31.70% 选图 |
| 复现局限 | AirGroundBench 另报 CVS-Bench 单分，未说明是否仅测视向多选题。保留检索记录，不能视作这两个分项的提升。 |
| 建议切入 | 先测 View-Arrow，再反向选择街景。按方向扇区和视域跨度诊断错误，不与空地双图整卷混排。 |

**代码核查**　评测代码按任务拼入选项并调用 extract_choice 提取字母。视向选择题和定位、方位角数值题采用不同解析路径。  
[选项提取](<https://raw.githubusercontent.com/earth-insights/CVSBench/HEAD/evaluate/eval.py>)

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2606.22476>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7165644076&per_page=150&select=id,title,doi,publication_date>)

#### 2026-12-23　AirGroundBench v2　·　[Table 17b](#t17b)

**AirGroundBench: How Well Do Multimodal Large Language Models Perceive, Align, Reason, and Act in Air-Ground Embodied Environments?**  
arXiv 2026 · 迁移评测 · [arXiv 2606.28049](<https://arxiv.org/abs/2606.28049>) · [Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) · [GitHub](<https://github.com/Eighteen-S/AirGroundBench>)

- **方法与底座**　三组基础模型在空地对齐数据上适配，再测外部 CVSBench。
- **协议**　只给 CVS-Bench 单列，无法确认题目组成或权重，不能归为多视角定位的可比复测。
- **读数**　Qwen3.5-4B 50.52 → 56.70，2B 47.42 → 53.61，LLaVA 54.64 → 58.76。

**表格索引**　[17 FOV · 仅双向视点多选题](#t17)（同表） · [17b 外部迁移 · 覆盖范围待核](#t17b)（不合排）

<a id="t17"></a>

#### Table 17　FOV · 仅双向视点多选题

原始出处　CVSBench · Tab. 2

| 组别 | 模型或配置 | 原文定位 | View-Arrow | View-Image |
| --- | --- | --- | ---: | ---: |
| 闭源零样本 | gpt-5-chat | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 40.10 | **31.70** |
| 闭源零样本 | gpt-4o | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 30.00 | 26.60 |
| 开放零样本 | Deepseekv3.2 | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 26.13 | 23.92 |
| 开放零样本 | LLaVA-OV-1.5-4B-Instruct | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 27.95 | 24.22 |
| 开放零样本 | Gemma-3-4b-it | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 30.13 | <u>28.68</u> |
| 开放零样本 | InternVL3.5-4B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 39.30 | 25.70 |
| 开放零样本 | InternVL3.5-8B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 40.10 | 26.80 |
| 开放零样本 | Qwen3-VL-8B-Instruct | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | **42.30** | 27.50 |
| 开放零样本 | Qwen3-VL-4B-Instruct | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | <u>40.80</u> | 27.10 |
| 开放零样本 | Qwen2.5-VL-3B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 30.60 | 23.60 |
| 开放零样本 | Geochat-7B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 25.59 | <u>28.68</u> |
| Open-Source Zero-Shot · Spatial | SpaceQwen2.5VL-3B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 26.40 | 26.70 |
| Open-Source Zero-Shot · Spatial | SpaceThinker-Qwen2.5VL-3B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 32.40 | 23.40 |
| Open-Source Zero-Shot · Spatial | SpatialBot-3B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 26.50 | <u>28.68</u> |
| Open-Source Zero-Shot · Spatial | ViLaSR-7B | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 25.41 | 27.49 |
| 人类 | human | [CVSBench Tab. 2](<https://arxiv.org/html/2606.22476v1#S4.T2>) | 98.78 | 98.34 |

表注　原表分项准确率。原文 Overall 还混合单视角 G2S / S2G 题，另有定位 mIoU，均不纳入。选箭头和选图的输入相反，两列独立标最优。

<a id="t17b"></a>

#### Table 17b　外部迁移 · 覆盖范围待核

原始出处　AirGroundBench v2 · Tab. 5

> ⚠️ **非原基准原协议说明**　只给 CVS-Bench 单列，无法确认题目组成或权重，不能归为多视角定位的可比复测。

| 组别 | 模型或配置 | 原文定位 | Base | Adapted |
| --- | --- | --- | ---: | ---: |
| 协议待核 | Qwen3.5-4B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 50.52 | 56.70 |
| 协议待核 | Qwen3.5-2B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 47.42 | 53.61 |
| 协议待核 | LLaVA-OneVision-7B | [AirGround v2 Tab. 5](<https://arxiv.org/html/2606.28049v2#Sx4.T5>) | 54.64 | 58.76 |

表注　这是整项评测的检索记录，未与两个视点子项作大小比较。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="b18"></a>

### 18　CityCube

**CityCube: Benchmarking Cross-view Spatial Reasoning on Vision-Language Models in Urban Environments**  
ACL 2026 主会 · CCF A · DOI `10.18653/v1/2026.acl-long.416`  
[论文](<https://arxiv.org/abs/2601.14339>) · [项目](<https://xhtshr.github.io/CityCube-project/>) · [数据](<https://huggingface.co/datasets/BigBro23/CityCube-Bench>) · [论文集](<https://aclanthology.org/2026.acl-long.416/>)

| 核查项 | 结论 |
| --- | --- |
| 任务与通信 | VQA · 1 大脑集中。通过多帧模拟视角切换，覆盖城市行人、车辆、无人机和卫星素材。只作相机移动与方位变换标尺。 |
| 输入、输出与几何 | 有序多图 + 题干和选项 → 字母，可训练推理文本。发布的 messages 记录含答案与推理，测试必须删除 assistant 字段。 |
| 实测 | ⚠️ 图像与标注开源 · ✅ 训练集开源。官方 HF 的 SFT JSONL 实读 train 4,494、val 528，共 5,022。数据卡正文为空。项目匿名代码入口返回 401、目录返回 410，完整评分器未核到。 |
| 发布快照 | HF `e010b2b812a2` |
| 原表最优或参照 | 原卷 Doubao-seed1.6 54.1% · 测试子集 CityBot-8B 61.4% |
| 复现局限 | 论文把全卷通用模型与测试子集微调行放在同一张表中，本报告拆分。 |
| 建议切入 | 锁定原始 528 道验证题与训练数据。用镜像选项对照识别选项先验，带类别路由与无路由各列一表。 |

**后续工作 1 篇**　[OpenAlex 作品](<https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2601.14339>) · [引用清单](<https://api.openalex.org/works?filter=cites:W7166854388&per_page=150&select=id,title,doi,publication_date>)

#### 2026-09-28　SpatialSkill　·　[Table 18c](#t18c)

**SpatialSkill: Self-Evolving Skills for Cross-View Spatial Reasoning**  
arXiv 2026 · ICLR 2027 投稿 · 方法 · [arXiv 2609.34124](<https://arxiv.org/abs/2609.34124>) · [Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) · [GitHub](<https://github.com/vindahi/SpatialSkill>)

- **方法与底座**　对冻结 Qwen3.5、Gemma-3 和 GPT 执行器，从训练轨迹提炼文字技能，按预标注的推理类别选择提示。
- **协议**　沿用 4,494 / 528 划分。测试额外读取 CvSI 类别路由，按样本微平均，仅适合看同文配对。
- **读数**　Qwen3.5-9B 54.55 → 57.58，+3.03 个百分点。同文 Qwen3.5-27B 参照为 58.14。

**表格索引**　[18 城市跨视角 · 五类整体准确率](#t18)（同表） · [18b CityBot · 留出测试集](#t18b)（单列） · [18c SpatialSkill · 类别路由实验](#t18c)（不合排）

<a id="t18"></a>

#### Table 18　城市跨视角 · 五类整体准确率

原始出处　CityCube · Tab. 2 上

| 组别 | 模型或配置 | 原文定位 | Avg. | WK | PT | SR | MR | CR |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 闭源零样本 | GPT-5.1-251113 | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 53.4 | **58.3** | 46.9 | **51.6** | <u>53.7</u> | 57.8 |
| 闭源零样本 | Gemini-2.5-Pro | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | <u>53.8</u> | <u>57.9</u> | <u>50.9</u> | <u>50.9</u> | 52.0 | <u>59.3</u> |
| 闭源零样本 | Qwen-3-VL-Plus | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 45.2 | 40.8 | 44.6 | 46.5 | 37.1 | 56.7 |
| 闭源零样本 | Step-1o-turbo-vision | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 51.8 | 55.9 | 48.2 | 45.8 | 52.5 | **59.5** |
| 闭源零样本 | **Doubao-seed1.6-251015** | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | **54.1** | 57.7 | **56.3** | 46.9 | **54.8** | 58.8 |
| 闭源零样本 | Skywork-R1V4-Lite | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 40.1 | 38.6 | 35.8 | 34.6 | 42.9 | 51.0 |
| 开放零样本 | Qwen3-VL-8B-Instruct | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 43.1 | 36.1 | 37.6 | 45.8 | 44.2 | 49.6 |
| 开放零样本 | Qwen3-VL-8B-Thinking | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 39.7 | 41.8 | 36.3 | 39.0 | 39.0 | 42.9 |
| 开放零样本 | GLM-4.1V-9B-Base | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 42.6 | 39.7 | 36.2 | 43.0 | 42.4 | 51.3 |
| 开放零样本 | GLM-4.1V-9B-Thinking | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 44.9 | 45.8 | 42.8 | 44.8 | 40.2 | 51.5 |
| 开放零样本 | Kimi-VL-A3B-Instruct | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 39.7 | 36.1 | 33.9 | 36.4 | 43.8 | 49.3 |
| 开放零样本 | Kimi-VL-A3B-Thinking | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 36.0 | 32.6 | 31.6 | 34.6 | 39.0 | 42.1 |
| 开放零样本 | MiMo-VL-7B-SFT | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 40.2 | 36.9 | 39.8 | 38.1 | 38.9 | 48.4 |
| 开放零样本 | MiMo-VL-7B-RL | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 40.9 | 38.2 | 39.9 | 38.4 | 41.2 | 48.2 |
| 开放零样本 | MiniCPM-V-4.5 | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 43.9 | 37.1 | 44.3 | 42.6 | 43.5 | 52.5 |
| 开放零样本 | Ovis2.5-9B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 42.7 | 40.7 | 41.1 | 39.3 | 40.9 | 53.2 |
| 开放零样本 | LLaVA-NeXT-Video-7B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 28.3 | 32.6 | 21.5 | 25.9 | 26.3 | 36.6 |
| 开放零样本 | LLaVA-Onevision-7B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 42.3 | 37.4 | 34.8 | 43.2 | 45.6 | 49.6 |
| 开放零样本 | InternVL2.5-8B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 38.7 | 36.1 | 31.7 | 37.2 | 40.4 | 48.2 |
| 开放零样本 | Skywork-VL-Reward-7B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 33.2 | 36.8 | 34.9 | 22.8 | 32.7 | 44.6 |
| 开放零样本 | Molmo-7B-D-0924 | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 38.7 | 33.3 | 33.5 | 36.8 | 41.8 | 48.2 |
| 开放零样本 | Phi-4-multimodal-instruct | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 32.0 | 31.8 | 29.0 | 27.3 | 32.0 | 42.0 |
| Open-Source Zero-Shot · Spatial | Spatial-SSRL-4B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 39.8 | 39.2 | 31.2 | 41.6 | 37.8 | 48.0 |
| Open-Source Zero-Shot · Spatial | SpaceOm-4B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 38.9 | 38.6 | 34.3 | 37.1 | 37.9 | 47.2 |
| Open-Source Zero-Shot · Spatial | SpaceThinker-3B | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 38.7 | 35.8 | 34.2 | 35.6 | 40.5 | 48.5 |
| 人类 | Human Level | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 88.3 | 78.6 | 87.4 | 90.2 | 92.4 | 93.1 |
| 参照 | Random | [CityCube Tab. 2 上](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 22.8 | 19.2 | 20.5 | 25.5 | 22.0 | 25.2 |

表注　只取 Avg. 与各组 Overall Acc.。WK 世界知识、PT 视角切换、SR 空间关系、MR 心理重建、CR 综合推理。未将源表各组三个示例任务误作完整平均。

<a id="t18b"></a>

#### Table 18b　CityBot · 留出测试集

原始出处　CityCube · Tab. 2 下

> ⚠️ **非原基准原协议说明**　仅测试约一成留出题。论文称 test，HF 文件名用 val，未核到逐题哈希。

| 组别 | 模型或配置 | 原文定位 | Avg. | WK | PT | SR | MR | CR |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | Qwen3-VL-2B (before) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 30.4 | 26.4 | 23.4 | 37.1 | 25.4 | 36.7 |
| 专用 / 适配 | CityBot-2B (CoT) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 60.2 | 61.5 | **62.8** | **60.1** | 50.9 | <u>67.4</u> |
| 专用 / 适配 | CityBot-2B (w/o CoT) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 55.8 | 58.2 | 50.0 | 57.3 | 46.1 | <u>67.4</u> |
| 专用 / 适配 | Qwen3-VL-4B (before) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 36.6 | 38.5 | 27.7 | 37.8 | 39.2 | 38.8 |
| 专用 / 适配 | CityBot-4B (CoT) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | <u>61.0</u> | **67.0** | <u>59.6</u> | <u>58.1</u> | <u>54.9</u> | <u>67.4</u> |
| 专用 / 适配 | CityBot-4B (w/o CoT) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 60.4 | 62.6 | 53.2 | 58.0 | **59.8** | **69.4** |
| 专用 / 适配 | Qwen3-VL-8B (before) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 37.1 | 40.7 | 26.6 | 42.0 | 38.2 | 35.7 |
| 专用 / 适配 | **CityBot-8B (CoT)** | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | **61.4** | <u>64.8</u> | **62.8** | 58.0 | 52.9 | 64.8 |
| 专用 / 适配 | CityBot-8B (w/o CoT) | [CityCube Tab. 2 下](<https://arxiv.org/html/2601.14339v1#S5.T2>) | 57.8 | 58.2 | 54.3 | 57.3 | 53.9 | 65.3 |

表注　训练前基座按同一子集重测。部署时不能把公开文件中的答案或思维链直接作为上下文传给模型。

<a id="t18c"></a>

#### Table 18c　SpatialSkill · 类别路由实验

原始出处　SpatialSkill · Tab. 1

> ⚠️ **非原基准原协议说明**　沿用 4,494 / 528 划分。测试额外读取 CvSI 类别路由，按样本微平均，仅适合看同文配对。

| 组别 | 模型或配置 | 原文定位 | Overall | WK | PT | SR | MR | CR | Δ(pp) | 选项极差↓ |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 专用 / 适配 | Qwen3.5-4B | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 47.16 | 52.34 | 39.87 | 45.53 | 53.66 | 51.35 | — | 27.28 |
| 专用 / 适配 | Qwen3.5-4B + SpatialSkill | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 52.08 | 64.06 | 41.77 | 56.10 | 51.22 | 43.24 | +4.92 | 23.52 |
| 专用 / 适配 | Qwen3.5-9B | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 54.55 | 62.50 | 47.47 | 47.97 | 64.63 | 56.76 | — | 39.21 |
| 专用 / 适配 | Qwen3.5-9B + SpatialSkill | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 57.58 | 62.50 | 51.90 | 52.85 | 67.07 | 59.46 | +3.03 | 23.10 |
| 专用 / 适配 | Gemma-3-4B | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 49.24 | 53.12 | 37.97 | 52.03 | 59.76 | 51.35 | — | 72.12 |
| 专用 / 适配 | Gemma-3-4B + SpatialSkill | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 51.89 | 58.59 | 41.77 | 52.03 | 60.98 | 51.35 | +2.65 | 47.94 |
| 专用 / 适配 | GPT-5.6-luna | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 53.79 | 61.72 | 42.41 | 59.35 | 57.32 | 48.65 | — | 30.43 |
| 专用 / 适配 | GPT-5.6-luna + SpatialSkill | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 56.82 | 65.62 | 45.57 | 56.91 | 62.20 | 62.16 | +3.03 | 19.37 |
| 参照 | Qwen3.5-27B | [SpatialSkill Tab. 1](<https://arxiv.org/html/2609.34124v1#S4.T1>) | 58.14 | 73.44 | 45.57 | 56.10 | 64.63 | 51.35 | — | 17.36 |

表注　选项极差以百分点计。仅列四个成对执行器及一行同文强参照。按列名对齐原表中顺序不同的五个大类。

[返回筛选表](#screen)　·　[返回时间线](#chron)

<a id="exp"></a>

## 7　复现与实验优先级

1. **先锁定试卷和成本**　对每个数据版本保存题号、场景、媒体路径、选项顺序及校验值。先跑作者原样例和一小批验证题，统计读取失败、答案解析失败、空响应。若相同场景跨集合出现，另建场景隔离子表。

2. **把多脑增益与更多输入分开**　优先用 CoopSR 的 Habitat 测试。固定骨干、总帧数与预算，比单视角、集中多视角、各自投票、结构化报告四组。禁止代理读取对方图像，记录各代理的可见证据、消息与最终引用。

3. **EQA 同时给准确率和代价**　CommCP 在相同 NTC 点比较 SR。公开 300 题版另存题号。PMAS 固定 20 题、上传者数和信道种子，联合报告答对数、总速率与调用开销，注明信道回放。

4. **给提升附上不确定性**　在相同题号上做成对比较，按场景或视频组作 bootstrap，另报 95% 区间。把外参、深度、跨机真值对应、提示替换、额外检索和额外推理预算的结果放进单独的实验表。

### 运行记录建议字段

`benchmark_version / item_id / scene_or_video_id / split / agent_id / view_ids / timestamps / pose_depth / prompt_version / model_commit / decoding / token_budget / message_bytes / latency / raw_output / choice / gold / parse_ok / judge_version / seed`

本记录未发起模型训练或复测，预留实验行不包含预测成绩。

### 交付校验记录

核查日 2026-12-25。静态脚本比对 Markdown 和 HTML 的 84 张表、686 行来源数据及 65 项协议警示。HTML 的每张表另含一行待测占位。两份文件共核查 274 个不同的外部地址，含分节定位共 306 个链接目标。网页可访问不保证受限数据可直接下载。

Chromium 从本地文件离线打开，首屏只请求报告自身。测试组合筛选、论文检索、跨组跳转、子表展开与收起、打印及移动端滚动。核对 320、360、390、430、768、820、1024、1200、1366、1600 像素宽度下的表头与数据列，未检出错位、无效锚点或脚本异常。
