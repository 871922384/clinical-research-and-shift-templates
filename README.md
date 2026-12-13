# 临床科研与医护倒班模板 · Clinical Research & Shift Templates

免费下载、编辑和复用的临床科研项目管理模板、SCI 投稿返修追踪表和医护倒班周期 CSV。挑一份模板，保存本地副本，再用你的课题节点或已经确认的班次替换示例。

Free, editable templates for managing clinical research projects, tracking journal submissions and revisions, and recording healthcare shift rotations. Download an individual file or [download all templates as a ZIP](https://github.com/871922384/clinical-research-and-shift-templates/archive/refs/heads/main.zip). No account is required to download.

## 临床科研 · Clinical research

| 模板 · Template | 适用场景 · Use |
| --- | --- |
| [SCI 投稿与返修追踪表 · Submission and revision tracker](research-templates/sci-submission-revision-tracker.csv) | 每行记录一次投稿或返修事件，保留编辑截止日、责任人和版本。 Track each submission or revision event, its owner, deadline, and files. |
| [临床回顾性研究里程碑 · Retrospective study checklist](research-templates/retrospective-study-milestones.md) | 从研究问题和审批安排跟到数据质检、分析冻结、投稿与归档。 Follow a study from question and approvals to analysis freeze and submission. |
| [Meta 分析全流程 · Systematic review and meta-analysis checklist](research-templates/meta-analysis-workflow.md) | 保留检索、筛选、提取、偏倚评价、综合与报告的项目级记录。 Track decisions and handoffs for each review stage. |
| [基金申报截止日 · Grant deadline checklist](research-templates/grant-application-deadlines.csv) | 分开记录院内交件与资助方正式截止，跟踪依赖、送审和回执。 Track internal and sponsor deadlines, dependencies, sign-off, and receipt. |
| [科室质控 QI 进度表 · Departmental QI tracker](research-templates/department-qi-tracker.csv) | 从指标口径和基线到改进周期、复测与维持。 Track measures, baseline, improvement cycles, and follow-up. |
| [多课题周报 · Multi-project weekly update](research-templates/multi-project-weekly-report.md) | 一页记录每项课题的进展、阻塞、决定与下一步。 Summarize progress, blockers, decisions, and next actions across projects. |

CSV 日期使用 `YYYY-MM-DD`。在正式工作表中填写责任人、截止日和可核对的完成凭据。科研模板只记录项目一层的信息，请将可识别患者身份的信息、病例或随访明细留在机构批准的系统内。

Dates use `YYYY-MM-DD`. Assign an owner and a due date to each actionable row, and keep a receipt or decision reference when you close it. Keep patient identifiers and case-level data in institution-approved systems.

更多实例可查阅 [极科研免费工具](https://jikeyan.cn/tools/) 和 [极科研工作指南](https://jikeyan.cn/guides/)。
For DOI/PMID lookup, open-access search, and milestone planning, see the [research tools](https://jikeyan.cn/tools/) and [workflow guides](https://jikeyan.cn/guides/).

## 医护倒班 · Healthcare shift rotations

| UTF-8 BOM CSV | 示例周期 · Sample cycle | 适用方式 · Use |
| --- | --- | --- |
| [护士四班三倒](shift-templates/nurse-four-teams-three-shifts.csv) | 4 天 · 4 days | 四组轮转，白班、中班、夜班、休息。 |
| [ICU 两班倒](shift-templates/icu-two-shift.csv) | 4 天 · 4 days | 四组 12 小时白夜班，交班时间可改。 |
| [急诊科三班倒](shift-templates/emergency-three-shift.csv) | 4 天 · 4 days | 三段 8 小时示例，实际高峰增援另行记录。 |
| [住院医值班表](shift-templates/resident-on-call.csv) | 4 天 · 4 days | 示例包含白班、夜间值班、值班后休息和机动休息。 |
| [Panama 2-2-3, 12-hour](shift-templates/panama-2-2-3-12h.csv) | 28 days | Four teams. The 14-day work/rest pattern repeats with day and night shifts exchanged. |
| [DuPont, 12-hour](shift-templates/dupont-12h.csv) | 28 days | Four teams staggered by seven days. Each team has seven day shifts and seven night shifts. |

每行代表一组在一个周期日的安排。把周期第 1 天映射到已确认的起始日期，筛选组别以查看个人周期，再按本地规则核对班次、交接、休息间隔和覆盖。结束日偏移 `1` 表示次日；休息行的时间留空。CSV 可用 Excel、Numbers 或 LibreOffice 打开。Excel 若需要手动导入，请选择 UTF-8、逗号分隔，将日期和时刻列按文本导入以保留原格式。

Each row records one team on one cycle day. Set a date for cycle day 1, filter to your team, and check the actual start and end times, handovers, coverage, and rest periods against your workplace rules. An `end_day_offset` of `1` ends the next day. Off rows have blank times. Open in Excel, Numbers, or LibreOffice, or import as UTF-8 comma-separated text to preserve the original time format.

可用 [极排班倒班工具](https://jipaiban.junshian.cn/tools/) 预览周期，或从 [极排班模板中心](https://jipaiban.junshian.cn/templates/) 查找更多场景。
See the [shift tools](https://jipaiban.junshian.cn/tools/), the [shift template library](https://jipaiban.junshian.cn/templates/), and the [English Tembri: Shift Planner site](https://jipaiban.junshian.cn/en/).

## 免费在线工具与双语指南直链 / Free Online Tools & Bilingual Guides

### 极研中文免费工具（`jikeyan.cn`）

- [PRISMA 2020 矢量流程图生成器](https://jikeyan.cn/tools/prisma-flow-builder/) — Meta 分析 PRISMA 2020 矢量流程图生成器，支持 SVG / 2x PNG 导出。
- [临床研究样本量快速估算器](https://jikeyan.cn/tools/sample-size-estimator/) — 临床研究样本量快速估算器。
- [DOI / PMID 题录与引用格式化器](https://jikeyan.cn/tools/doi-pmid-lookup/) — DOI/PMID 题录与引用格式化器。
- [合法开放获取 OA 文献检索导航](https://jikeyan.cn/tools/oa-finder/) — 合法开放获取 OA 文献检索导航。
- [SCI 投稿与课题里程碑倒推器](https://jikeyan.cn/tools/submission-timeline/) — SCI 投稿与课题里程碑倒推器。
- [极科研指南库](https://jikeyan.cn/guides/) — 32 篇临床科研与文献指南模板。
- [生物统计方法选型与报告规范库（`/stats/`）](https://jikeyan.cn/stats/) — 36 篇中文生物统计方法选型与 EQUATOR 报告规范指南。
- [效应量与 P 值换算器](https://jikeyan.cn/tools/effect-size-converter/) — OR / RR / NNT 与 Hedges' *g* 互换，附 p 值与 z 值核对。
- [双样本孟德尔随机化工作台](https://jikeyan.cn/tools/mendelian-randomization/) — 浏览器内 IVW、MR-Egger 多效性截距、加权中位数与 Cochran's *Q*，数据不出本地，结果仅用于教学与分析规划。
- [贝叶斯层次 Meta 分析工作台](https://jikeyan.cn/tools/bayesian-meta-analysis/) — 浏览器内精确数值积分的贝叶斯随机效应 Meta（Turner / 半正态 / 半柯西先验、精确后验区间、Savage–Dickey 贝叶斯因子与收缩），数据不出本地。
- [因果中介与敏感性分析工作台](https://jikeyan.cn/tools/mediation-analysis/) — 浏览器内 ACME / ADE 中介分解、Sobel / Aroian / Goodman 检验与 Imai–Keele–Yamamoto 敏感性分析，数据不出本地。
- [纵向混合效应模型工作台](https://jikeyan.cn/tools/mixed-effects-lmm/) — 浏览器内 REML / ML 随机截距或斜率线性混合模型、方差分量、ICC、边际与条件 R²、组 × 时间交互，导出矢量 SVG 与 600 DPI PNG，数据不出本地。
- [网状 Meta 联赛表与 SUCRA 工作台](https://jikeyan.cn/tools/nma-league-table/) — 浏览器内频率学派网状 Meta（Moore–Penrose Laplacian、REML / DerSimonian–Laird 异质性、联赛表、P 分数与 SUCRA、Q 分解与连通性检查），导出 SVG / PNG / CSV / JSON，数据不出本地。
- [试验序贯分析与 α 消耗绘图器](https://jikeyan.cn/tools/trial-sequential-analysis/) — 浏览器内所需信息量（RIS）、`D²` 信息量膨胀、Lan–DeMets O'Brien–Fleming / Pocock / Haybittle–Peto / Kim–DeMets α 消耗、β 消耗无效楔形与累积固定 / 随机效应 Z 曲线，导出 600 DPI 期刊图、CSV 与 JSON，数据不出本地。
- [诊断试验准确性（DTA）双变量 SROC 工作台](https://jikeyan.cn/tools/diagnostic-dta-sroc/) — 浏览器内 Reitsma 双变量随机效应模型、合并敏感度与特异度、PLR / NLR / DOR、SROC 曲线与 AUC / pAUC、置信与预测区、Deeks 漏斗图不对称检验，导出 600 DPI 期刊图、CSV 与 JSON，数据不出本地。

### JiYan Research English Global Tools & Guides (`global.jikeyan.cn`)

- [PRISMA 2020 Flow Diagram Generator](https://global.jikeyan.cn/en/tools/prisma-2020-flow-diagram/) — Free Online PRISMA 2020 Flow Diagram Generator (SVG & 2x PNG).
- [Clinical Study Sample Size Calculator](https://global.jikeyan.cn/en/tools/sample-size-calculator/) — Free Clinical Study Sample Size Calculator.
- [DOI & PMID Citation Generator](https://global.jikeyan.cn/en/tools/doi-citation-generator/) — Free DOI & PMID Citation Generator.
- [Open Access Paper Finder](https://global.jikeyan.cn/en/tools/open-access-paper-finder/) — Legal Open Access Paper Finder.
- [English Clinical Research & Literature Guides](https://global.jikeyan.cn/en/guides/) — 16 English Clinical Research & Literature Guides.
- [Biostatistics Method Selection & Reporting Guides (`/en/stats/`)](https://global.jikeyan.cn/en/stats/) — 36 English biostatistics method selection and EQUATOR reporting guides (CONSORT, STROBE, PRISMA 2020, TRIPOD, STARD, CARE, SPIRIT, GRADE).
- [Kaplan–Meier Curve Digitizer](https://global.jikeyan.cn/en/tools/km-curve-digitizer/) — Digitise a published KM curve and reconstruct Guyot individual patient data in the browser.
- [PICO Extraction Matrix](https://global.jikeyan.cn/en/tools/pico-extraction-matrix/) — PICO data-extraction matrix with dual-reviewer reconciliation; data stays local.
- [RCS Dose–Response Plotter](https://global.jikeyan.cn/en/tools/rcs-dose-response/) — Restricted cubic spline and dose–response curve plotter rendered in the browser.
- [Randomization Generator](https://global.jikeyan.cn/en/tools/randomization-generator/) — Clinical-trial randomization list and block-allocation generator with a downloadable list.
- [Effect-Size & P-Value Converter Suite](https://global.jikeyan.cn/en/tools/effect-size-converter/) — Browser-local OR / RR / NNT ↔ Hedges' *g* conversion with p-value and z-score cross-checks.
- [Two-Sample Mendelian Randomization Workbench](https://global.jikeyan.cn/en/tools/mendelian-randomization/) — Run IVW, MR-Egger intercept pleiotropy, weighted median and Cochran's *Q* on GWAS summary statistics in the browser; tables stay on the device.
- [Bayesian Hierarchical Meta-Analysis Workbench](https://global.jikeyan.cn/en/tools/bayesian-meta-analysis/) — Browser-local Bayesian random-effects meta-analysis with Turner / Half-Normal / Half-Cauchy priors, exact posterior intervals, a Savage–Dickey Bayes factor and shrinkage; tables stay on the device.
- [Causal Mediation & Sensitivity Analysis Workbench](https://global.jikeyan.cn/en/tools/mediation-analysis/) — Browser-local ACME / ADE mediation decomposition with Sobel / Aroian / Goodman tests and Imai–Keele–Yamamoto sensitivity analysis; tables stay on the device.
- [Longitudinal Mixed-Effects (LMM) Workbench](https://global.jikeyan.cn/en/tools/mixed-effects-lmm/) — Browser-local REML / ML random-intercept or random-slope linear mixed models with variance components, ICC, marginal and conditional R², group × time interaction and journal-ready trajectories; exports vector SVG and 600 DPI PNG.
- [Network Meta-Analysis League Table & SUCRA Workbench](https://global.jikeyan.cn/en/tools/nma-league-table/) — Browser-local frequentist network meta-analysis with Moore–Penrose Laplacian estimation, REML / DerSimonian–Laird heterogeneity, a complete league table, P-scores and SUCRA, `Q` total / within / between decomposition and a connectivity check; exports SVG, PNG, CSV and JSON.
- [Propensity Score & IPTW Love-Plot Workbench](https://global.jikeyan.cn/en/tools/propensity-score-iptw/) — Browser-local propensity-score estimation with ATE / ATT / overlap weights and stabilized, trimmed IPTW, Kish effective sample size, pre/post SMD and variance ratios, a weighted treatment effect with robust SEs, and Love-plot plus propensity-mirror SVGs at 600 DPI; tables stay on the device.
- [Multiple Imputation & Rubin's Rules Pooler](https://global.jikeyan.cn/en/tools/rubin-rules-mice/) — Browser-local Rubin's Rules pooling for `M ≥ 2` imputations with within / between variance, Barnard–Rubin degrees of freedom, FMI, RVI, relative efficiency, pooled 95% CI on difference or log-ratio scales, and forest plus variance-decomposition SVGs; tables stay on the device.

### 极排班 / Tembri 免费工具与中英模板（`jipaiban.junshian.cn`）

- [倒班周期日历 `.ics` 生成器](https://jipaiban.junshian.cn/tools/shift-cycle-generator/) — 在线倒班周期日历 `.ics` 生成器。
- [倒班工时与夜班天数统计器](https://jipaiban.junshian.cn/tools/shift-hours-calculator/) — 倒班工时与夜班天数统计器。
- [夜班作息恢复计划器](https://jipaiban.junshian.cn/tools/night-shift-sleep-planner/) — 夜班作息恢复计划器。
- [调班换班沟通卡片生成器](https://jipaiban.junshian.cn/tools/shift-swap-card/) — 调班换班沟通卡片生成器。
- [错峰休息排班器](https://jipaiban.junshian.cn/tools/shift-break-planner/) — 8 / 10 / 12 小时班的错峰休息与用餐覆盖规划，显示各时段最低在岗，不算薪、不做科室自动排班。
- [倒班生物钟光照锚点规划器](https://jipaiban.junshian.cn/tools/circadian-shift-planner/) — 2026–2027 围绕自身班制的作息与光照锚点规划，仅作睡眠与光照提示，非医疗建议。
- [请假衔接优化器](https://jipaiban.junshian.cn/tools/pto-bridge-optimizer/) — 用最少请假天数跨周末与节假日衔接最长连休，仅作规划、不算薪。
- [团队公平抽签器](https://jipaiban.junshian.cn/tools/team-fair-draw/) — 节假日值班、调休顺序与奖品档位的可复核团队抽签，记录抽签结果，不做科室自动排班、不算薪。
- [倒班疲劳评分器](https://jipaiban.junshian.cn/tools/shift-fatigue-score/) — 对 28 / 56 天与 2026–2027 排班做疲劳负荷与恢复风险评分（连续班次与夜班、`<11h` 快速返岗、`12h+` 长班、周超 48 小时、夜班恢复），导出 CSV / `.ics` 标记与 SVG 曲线，仅作规划、不构成医学评估。
- [值班轮转公平分配器](https://jipaiban.junshian.cn/tools/oncall-rotation-fairness/) — 输入日期区间、2–20 人与上季结转，跨 7 国节假日平衡总量 / 周末 / 节假日值班、避免连续值班，附 Gini 与最大最小公平图，导出 Slack / 企业微信、CSV 与逐人 `.ics`，不算薪、不做科室自动排班。
- [24/7 排班人力测算器](https://jipaiban.junshian.cn/tools/shift-staffing-calculator/) — 计算班次轮转系数（SRF）、每 FTE 年净生产工时、最低所需 FTE 与取整班组人数，覆盖 8 小时 3/4/5 班组、12 小时 Pitman / DuPont / Panama 与 24/48 班制，并计入年假 / 节假日 / 培训折损，输出人力分解 SVG、情景对比表、CSV 与规划摘要；仅作人力测算，不算薪、不做 HR 自动排班。
- [2026–2030 多年倒班 `.ics` 生成器](https://jipaiban.junshian.cn/tools/long-horizon-ics/) — 生成 1–5 年（2026–2030）RFC 5545 `.ics` 倒班日历，75 字节折行、CRLF 行尾、确定性 UID，兼容 Apple / Google / Outlook，支持 8+ 国际轮转班制或自定义 `D/E/N/24/O` 序列，可选排除休息日、`VALARM` 提醒、年度分块汇总、时间线 SVG 与 CSV 导出；仅作排班规划，不算薪、不做科室自动排班。
- [通勤与睡眠窗口测算器](https://jipaiban.junshian.cn/tools/commute-sleep-window/) — 输入班制、单程通勤与入睡准备时间，逐对班次算出剩余睡眠机会，净睡眠 <7 小时与总休息 <11 小时预警，覆盖 Pitman / DuPont / Panama / 3×12 / 两班倒与自定义班制，导出睡眠预算 SVG、CSV 与 `.ics` 入睡提醒；仅作个人时间规划，非医疗建议。
- [班组技能组合与后备矩阵](https://jipaiban.junshian.cn/tools/skill-mix-matrix/) — 把 4–16 名成员排入 2–6 个轮转班组（Pitman 2-2-3、DuPont 12h、Panama、24/48 或自定义周期），逐日逐班核对 Charge / Senior / Specialist 覆盖，列出缺口与休班后备，导出角色矩阵 SVG、CSV、RFC 5545 `.ics` 或 Slack / 企业微信摘要；仅作覆盖规划，不算薪、不做科室自动排班。
- [中文倒班模板库](https://jipaiban.junshian.cn/templates/) — 16 套中文倒班模板。
- [中文岗位排班专题库（`/rosters/`）](https://jipaiban.junshian.cn/rosters/) — 覆盖临床医护、公安消防、制造运维、交通服务等多岗位倒班场景专题。
- [English Shift Rotation Templates](https://jipaiban.junshian.cn/en/templates/) — 15 English Shift Rotation Templates (Panama 2-2-3, DuPont, Pitman, 12h ICU, etc.).
- [English Job-Specific Shift Roster Guides (`/en/rosters/`)](https://jipaiban.junshian.cn/en/rosters/) — Shift roster guides tailored by clinical and frontline roles (NICU, PICU, ICU, ER, firefighter, EMS, factory, etc.).
- [English Shift Planning Guides (`/en/guides/`)](https://jipaiban.junshian.cn/en/guides/) — Practical English guides on 3×12, Panama vs. DuPont, Pitman, night-shift recovery, and local-first shift calendars.
- [Shift Swap Fairness](https://jipaiban.junshian.cn/en/tools/shift-swap-fairness/) — Swap fairness balance and `<11h` minimum rest-window check; audits a swap, does not roster a department or compute wages.
- [Night-Shift Quota Tracker](https://jipaiban.junshian.cn/en/tools/night-shift-quota/) — Annual night-shift and weekend count tracker against a team quota; no wage or allowance calculation.
- [Handover Board](https://jipaiban.junshian.cn/en/tools/handover-board/) — Multi-timezone crew and on-call handover board for passing context across shifts; no payroll and no auto-rostering.
- [Shift Pattern Library](https://jipaiban.junshian.cn/en/tools/shift-pattern-library/) — Global shift-pattern library with `.ics` deep links for each pattern; reference and export only.
- [Shift Break Planner](https://jipaiban.junshian.cn/en/tools/shift-break-planner/) — Staggered-break and meal-coverage planner for 8 / 10 / 12-hour shifts; shows minimum on-duty cover per window, no wage or roster automation.
- [Circadian Shift Planner](https://jipaiban.junshian.cn/en/tools/circadian-shift-planner/) — Circadian light-anchor routine planner for 2026–2027 built around your own rotation; sleep and light cues only, not medical advice.
- [PTO Bridge Optimizer](https://jipaiban.junshian.cn/en/tools/pto-bridge-optimizer/) — Turns the fewest leave days into the longest continuous break by bridging leave across weekends and holidays; planning only, no payroll.
- [Team Fair Draw](https://jipaiban.junshian.cn/en/tools/team-fair-draw/) — Auditable team draw for holiday duty, PTO order and prize tiers with weighted fair tickets; records a draw, does not roster a department or compute wages.
- [Shift Fatigue Score Checker](https://jipaiban.junshian.cn/en/tools/shift-fatigue-score/) — Scores a 28-day / 56-day / 2026–2027 roster for fatigue load and recovery risk — consecutive shifts and nights, `<11h` quick returns, `12h+` blocks, weeks above 48 hours and short night-block recovery — with CSV / `.ics` flags and an SVG curve; planning aid only, not a medical assessment.
- [On-Call & Weekend Call Fairness Allocator](https://jipaiban.junshian.cn/en/tools/oncall-rotation-fairness/) — Turns a date window, 2–20 people and carry-over into a balanced on-call draft across US / UK / CA / AU / DE / JP / CN calendars, avoids back-to-back calls, shows a Gini and max-min fairness chart and exports Slack / WeCom, CSV and per-person `.ics`; no payroll and no departmental auto-rostering.

- [24/7 Shift Staffing & FTE Calculator](https://jipaiban.junshian.cn/en/tools/shift-staffing-calculator/) — Estimates the shift relief factor, net productive hours per FTE per year, minimum required FTEs and rounded rotating-crew headcount for 24/7 or custom coverage with PTO / holiday / training shrinkage across 8-hour 3/4/5-crew, 12-hour Pitman / DuPont / Panama and 24/48 schedules, with a capacity SVG, scenario table, CSV and planning summary; capacity estimation only, no payroll or HR automation.
- [2026–2030 Long-Horizon Shift `.ics` Generator](https://jipaiban.junshian.cn/en/tools/long-horizon-ics/) — Generates 1–5 year (2026–2030) RFC 5545 `.ics` shift calendars with 75-octet folding, CRLF endings, deterministic UIDs and Apple / Google / Outlook compatibility across 8+ rotating patterns or a custom `D/E/N/24/O` sequence, with optional rest-day exclusion, `VALARM` reminders, yearly chunk summaries, a timeline SVG and CSV export; schedule planning only, no wage or roster automation.
- [Commute & Sleep Window Calculator](https://jipaiban.junshian.cn/en/tools/commute-sleep-window/) — Subtracts one-way commute and wind-down time from the gap between every pair of shifts to show the sleep opportunity left, flags a sleep pinch under 7 hours of net sleep and a quick return under 11 hours of gross rest across Pitman / DuPont / Panama / 3x12 / two-shift / custom patterns, and exports a sleep-budget SVG, CSV and `.ics` wind-down reminders; a personal time-budgeting aid, not medical advice.
- [Shift-Team Skill-Mix & Backup Matrix](https://jipaiban.junshian.cn/en/tools/skill-mix-matrix/) — Maps 4–16 team members across 2–6 rotating crews on Pitman 2-2-3, DuPont 12h, Panama, 24/48 or a custom cycle, checks every day and night block for a required Charge / Senior / Specialist, lists coverage gaps with off-duty backups, and exports a role-matrix SVG, CSV, RFC 5545 `.ics` or a Slack / WeCom summary; coverage planning only, no payroll and no departmental auto-rostering.

All live tools carry a floating Feedback entry wired to a live SMTP notification pipeline. / 所有线上工具均带浮动反馈入口，接入实时 SMTP 通知管道。

## 2026 年 12 月最新汇总 · Latest free tools, journals, guides and 2027 calendars

模板解决"结构"，下面这份清单解决"数据与参考页"。以下全部免费、免登录，并在每个入口标注来源与适用范围；两份配套 Awesome 仓库保留了完整目录与选取标准。截至 2026-12-13，四个站点合计 **24,697,728 条线上可索引 URL**（唯一规范 URL 12,658,347，较冷启动 776 URL 扩容 31,827 倍），覆盖 8 种语言；其中倒班站 **618,956 页**（609,758 条 Go SSR 排班 URL + 9,198 条静态页），覆盖 40 国、21 套班制与 2026–2029。

Templates give you the structure; the list below gives you the reference data behind it. Everything here is free and requires no account, and each entry states its source and its scope boundary. The two companion Awesome repositories keep the full annotated directory. As of 2026-12-13 the four sites publish **24,697,728 live indexable URLs** across 4 domains and 8 languages (12,658,347 unique canonical URLs, 31,827× the 776-URL cold start); the shift site alone is **618,956 pages** (609,758 SSR shift URLs + 9,198 static pages) across 40 countries, 21 shift cycles and 2026–2029.

### 免费工具与参考库 · Free tools and reference libraries

| 资源 · Resource | 规模 · Size | 入口 · Entry |
| --- | --- | --- |
| 临床报告核对单（CONSORT / STROBE / PRISMA / TRIPOD / CARE / STARD，8 语种） · Clinical reporting checklists | 8 languages | [jikeyan.cn/checklists/](https://jikeyan.cn/checklists/) |
| 12 类出版级医学论文图表模板 · 12 publication-grade clinical figure templates | 12 类 × 3 实现 · 12 types × 3 implementations | [clinical-research-figure-templates](https://github.com/871922384/clinical-research-figure-templates) |
| 15 个临床样本量与效能公式 · 15 clinical sample-size and power formulas | 零依赖 Python 包 + CLI + R 对照 · zero-dep Python package + CLI + R reference | [medical-sample-size-calculator](https://github.com/871922384/medical-sample-size-calculator) |
| AS241 样本量计算器 · AS241 sample-size calculators | 8 languages | [jikeyan.cn/calculators/](https://jikeyan.cn/calculators/) |
| SCI 句型库 · SCI academic phrasebank | 8 languages | [jikeyan.cn/phrases/](https://jikeyan.cn/phrases/) |
| 生物统计 R / Python / SPSS 实操决策指南 · Clinical biostatistics decision guides | 400 页 · 50 guides × 8 languages | [jikeyan.cn/biostatistics/](https://jikeyan.cn/biostatistics/) · [English](https://jikeyan.cn/en/biostatistics/) |
| DOAJ + OpenAlex 开源医学期刊库 · Open-access medical journals directory | 7,500 本 + 41 学科聚合 · 7,500 journals + 41 subject aggregates | [jikeyan.cn/journals/](https://jikeyan.cn/journals/) · [English](https://global.jikeyan.cn/en/journals/) |
| 120 术语八语种生物统计术语库 · 120-term 8-language biostatistics glossary | 968 页 · 120 terms × 8 languages + 8 index pages | [jikeyan.cn/glossary/](https://jikeyan.cn/glossary/) · [English](https://global.jikeyan.cn/en/glossary/) |
| 2027 十二国 × 21 班制 × 8 语种节假日重叠 `.ics` 矩阵 · 2027 12-country × 21-pattern × 8-language holiday-overlap matrix | 2,016 页 · 12 countries × 21 patterns × 8 languages | [jipaiban.junshian.cn/calendars-2027/](https://jipaiban.junshian.cn/calendars-2027/) · [/en/](https://jipaiban.junshian.cn/calendars-2027/en/) |
| 2027 逐月可打印排班日历 · 2027 monthly printable shift calendars | 2,016 页 · 12 months × 21 patterns × 8 languages | [jipaiban.junshian.cn/calendars-2027/month/2027-01/](https://jipaiban.junshian.cn/calendars-2027/month/2027-01/) |
| 国家索引页 · Country index pages | 96 页 · 12 countries × 8 languages | [jipaiban.junshian.cn/calendars-2027/country/china/](https://jipaiban.junshian.cn/calendars-2027/country/china/) 等 · and the other 11 countries |
| 24 类全球倒班职业指南 · 24 global shift-work careers | 256 页 · 192 guides + 8 index + 56 category pages | [jipaiban.junshian.cn/careers/](https://jipaiban.junshian.cn/careers/) · [English](https://jipaiban.junshian.cn/en/careers/) |
| 班制两两对比矩阵 · Pairwise shift-pattern comparisons | 1,688 页 · 210 pairs × 8 languages + 8 index pages | [jipaiban.junshian.cn/compare/](https://jipaiban.junshian.cn/compare/) · [/en/compare/](https://jipaiban.junshian.cn/en/compare/) |
| 2027 单节假日值班矩阵 · 2027 single-holiday duty matrix | 1,128 页 · 141 holidays × 8 languages | [jipaiban.junshian.cn/calendars-2027/country/china/](https://jipaiban.junshian.cn/calendars-2027/country/china/) · [shift hub](https://jipaiban.junshian.cn/en/shift-hub/) |
| 职业 × 班制适配页 · Career × pattern fit pages | 1,536 页 · 24 careers × 8 patterns × 8 languages | [jipaiban.junshian.cn/careers/icu-nurse/two-shift-12h-2on2off/](https://jipaiban.junshian.cn/careers/icu-nurse/two-shift-12h-2on2off/) · [/en/careers/](https://jipaiban.junshian.cn/en/careers/) |
| 倒班站总页数 · Total jipaiban pages | **618,956**（609,758 条 Go SSR 排班 URL + 2,016 年度矩阵 + 2,016 逐月页 + 1,680 班制对比页 + 1,128 单节假日值班矩阵页 + 1,536 职业 × 班制适配页 + 96 国家索引 + 192 职业指南 + 8 职业索引 + 56 职业分类 + 366 保留旧工具页 + 96 月度对比索引 + 8 对比索引页） · 618,956 pages | Wave-23/24 后实测 · measured after Wave-23/24 |
| NLM MeSH 检索词库 · NLM MeSH vocabulary | **30,956** 条 · terms | [jikeyan.cn/mesh/](https://jikeyan.cn/mesh/) · [English](https://global.jikeyan.cn/en/mesh/) |
| DOAJ + OpenAlex OA 期刊目录 · OA journal directory | **27,063** 本 · titles | [jikeyan.cn/oa-directory/](https://jikeyan.cn/oa-directory/) · [English](https://global.jikeyan.cn/en/oa-directory/) |
| 开放获取文献库 · Open-access paper library | **1,000,000** 篇 × 8 语种 · papers × 8 languages | [jikeyan.cn/oa-papers/](https://jikeyan.cn/oa-papers/) · [English](https://global.jikeyan.cn/en/oa-papers/) |
| 动态 `.ics` 引擎入口 · Dynamic `.ics` engine | 609,758 条排班 URL · shift URLs | [jipaiban.junshian.cn/en/shift-hub/](https://jipaiban.junshian.cn/en/shift-hub/) |
| 官方 PyPI 包 · Official PyPI packages | 4 个 · `pip install` | `medical-sample-size-calculator` · `pubmed-doi-open-access-cli` · `clinical-figures` · `meta-analysis-calculator-cli` |
| 在线科研工作台 · Global Research Workbench | 本地优先 · local-first | [global.jikeyan.cn/en/workbench/](https://global.jikeyan.cn/en/workbench/) · 学术 / LLM 双 BYOK |
| 免费浏览器工具 · Free browser tools | 55 个 · no login | [文献筛选](https://global.jikeyan.cn/en/tools/screening-workbench/) · [CONSORT / STROBE 流程图](https://global.jikeyan.cn/en/tools/consort-flow-builder/) · [Table 1](https://global.jikeyan.cn/en/tools/table1-generator/) · [RoB 2 红绿灯](https://global.jikeyan.cn/en/tools/rob2-traffic-light/) · [剂量反应 / IC50](https://global.jikeyan.cn/en/tools/dose-response-ic50/) · [Bland–Altman](https://global.jikeyan.cn/en/tools/bland-altman-agreement/) · [亚组森林图](https://global.jikeyan.cn/en/tools/subgroup-forest-plot/) · [竞争风险 CIF](https://global.jikeyan.cn/en/tools/competing-risks-cif/) · [Landmark 生存](https://global.jikeyan.cn/en/tools/landmark-survival/) · [核对单工作台](https://global.jikeyan.cn/en/tools/reporting-checklist-studio/) · [GRADE SoF](https://global.jikeyan.cn/en/tools/grade-sof-builder/) · [E-value / 脆弱度](https://global.jikeyan.cn/en/tools/evalue-fragility/) · [BibTeX 清洗](https://global.jikeyan.cn/en/tools/bibtex-cleaner/) · [阅读队列](https://global.jikeyan.cn/en/tools/reading-queue/) · [审稿回复矩阵](https://global.jikeyan.cn/en/tools/rebuttal-matrix/) · [班次重叠查找](https://jipaiban.junshian.cn/en/tools/shift-overlap-finder/) · [班组排班海报](https://jipaiban.junshian.cn/en/tools/crew-roster-poster/) · [贝叶斯 Meta](https://global.jikeyan.cn/en/tools/bayesian-meta-analysis/) · [因果中介](https://global.jikeyan.cn/en/tools/mediation-analysis/) · [错峰休息](https://jipaiban.junshian.cn/en/tools/shift-break-planner/) · [生物钟光照](https://jipaiban.junshian.cn/en/tools/circadian-shift-planner/) · [请假衔接](https://jipaiban.junshian.cn/en/tools/pto-bridge-optimizer/) · [团队公平抽签](https://jipaiban.junshian.cn/en/tools/team-fair-draw/) · [纵向混合效应 LMM](https://global.jikeyan.cn/en/tools/mixed-effects-lmm/) · [网状 Meta 联赛表](https://global.jikeyan.cn/en/tools/nma-league-table/) · [倒班疲劳评分](https://jipaiban.junshian.cn/en/tools/shift-fatigue-score/) · [值班公平分配](https://jipaiban.junshian.cn/en/tools/oncall-rotation-fairness/) · [倾向性评分 IPTW](https://global.jikeyan.cn/en/tools/propensity-score-iptw/) · [Rubin 规则插补](https://global.jikeyan.cn/en/tools/rubin-rules-mice/) · [排班人力测算](https://jipaiban.junshian.cn/en/tools/shift-staffing-calculator/) · [多年倒班 ICS](https://jipaiban.junshian.cn/en/tools/long-horizon-ics/) · [试验序贯分析](https://jikeyan.cn/tools/trial-sequential-analysis/) · [DTA SROC](https://jikeyan.cn/tools/diagnostic-dta-sroc/) · [通勤睡眠窗口](https://jipaiban.junshian.cn/tools/commute-sleep-window/) · [班组技能组合](https://jipaiban.junshian.cn/tools/skill-mix-matrix/) · [轮转排班公平审计](https://jipaiban.junshian.cn/en/tools/roster-equity-audit/) · [多时区交接规划](https://jipaiban.junshian.cn/en/tools/timezone-handover-planner/) · [NNT / NNH](https://jikeyan.cn/tools/nnt-calculator/) · [Bland–Altman CCC](https://jikeyan.cn/tools/bland-altman-ccc/) · [KM / RMST](https://jikeyan.cn/tools/kaplan-meier-rmst/) · [Kappa / ICC](https://jikeyan.cn/tools/icc-kappa-reliability/) · [班制对比](https://jipaiban.junshian.cn/tools/shift-pattern-comparator/) · [入职 90 天包](https://jipaiban.junshian.cn/tools/shift-onboarding-packet/) · [SBAR 交接](https://jipaiban.junshian.cn/tools/shift-handover-sbar/) · [覆盖缺口矩阵](https://jipaiban.junshian.cn/tools/leave-coverage-matrix/) · [元回归气泡图](https://jikeyan.cn/tools/meta-regression-bubble/) · [ITS / DiD](https://jikeyan.cn/tools/its-did-workbench/) · [浮动人力池](https://jipaiban.junshian.cn/tools/float-pool-allocator/) · [值班升级树](https://jipaiban.junshian.cn/tools/standby-escalation-tree/) |
| 休假与值班公平抽签 · Fair leave and duty draw | 公开可复核 · auditable | [年假抽签](https://jipaiban.junshian.cn/tools/annual-leave-lottery/) · [通用抽签](https://jipaiban.junshian.cn/tools/lucky-draw/) · [公平值班抽签](https://jipaiban.junshian.cn/tools/fair-duty-draw/)（不算薪、不做科室自动排班 · no payroll, no auto-rostering） |

- 期刊库只给可核验的开放获取信息（ISSN、出版方、许可路径、学科分类与 DOAJ / OpenAlex 来源记录），**不给影响因子、分区或其他指标数值**。 The journals directory gives verifiable open-access facts — ISSN, publisher, licence route, subject, source record — and **does not publish impact-factor, quartile or other citation-metric values**.
- 生物统计指南给前提条件、代码与结果句，不给诊断结论；所有数字须用自己的数据重跑。 The biostatistics guides give assumptions, code and reporting sentences, not diagnostic conclusions; every number must be re-run on your own data.
- 2027 倒班日历只用于排班与调休规划，**不提供算薪、工资或加班费计算**，也不是科室自动排班系统。 The 2027 shift calendars are for scheduling and rest-day planning only; they **provide no payroll, wage or overtime calculation** and are not departmental auto-rostering.

### Agent 可读接口与开源仓库 · Agent surfaces and open-source repositories

| 接口 · Surface | 地址 · URL |
| --- | --- |
| 科研站 LLM 全量语料 · Research site LLM corpus | [jikeyan.cn/llms-full.txt](https://jikeyan.cn/llms-full.txt) |
| 科研站 Agent 清单 · Research agent manifest | [jikeyan.cn/.well-known/agent.json](https://jikeyan.cn/.well-known/agent.json) |
| 科研站 MCP 描述 · MCP descriptor | [jikeyan.cn/.well-known/mcp.json](https://jikeyan.cn/.well-known/mcp.json) |
| 科研站 OpenAPI · OpenAPI description | [jikeyan.cn/.well-known/openapi.json](https://jikeyan.cn/.well-known/openapi.json) · [global.jikeyan.cn/api/v1/openapi.json](https://global.jikeyan.cn/api/v1/openapi.json) |
| MeSH / OA 目录 / 文献库入口 · MeSH, OA directory and paper library | [jikeyan.cn/mesh/](https://jikeyan.cn/mesh/) · [jikeyan.cn/oa-directory/](https://jikeyan.cn/oa-directory/) · [jikeyan.cn/oa-papers/](https://jikeyan.cn/oa-papers/) |
| 动态 `.ics` 排班引擎 · Dynamic `.ics` shift engine | [jipaiban.junshian.cn/en/shift-hub/](https://jipaiban.junshian.cn/en/shift-hub/) |
| 目录 JSON（核对单 / 统计 / 句型 / OA 期刊） · Catalog JSON | [/api/catalog/checklists.json](https://jikeyan.cn/api/catalog/checklists.json) · [/biostatistics.json](https://jikeyan.cn/api/catalog/biostatistics.json) · [/phrasebank.json](https://jikeyan.cn/api/catalog/phrasebank.json) · [/oa-journals.json](https://jikeyan.cn/api/catalog/oa-journals.json) |
| 倒班站 LLM 全量语料 · Shift site LLM corpus | [jipaiban.junshian.cn/llms-full.txt](https://jipaiban.junshian.cn/llms-full.txt) |
| 倒班站 Agent 清单 · Shift agent manifest | [jipaiban.junshian.cn/.well-known/agent.json](https://jipaiban.junshian.cn/.well-known/agent.json) |
| 倒班模板目录 · Shift template catalog | [jipaiban.junshian.cn/catalog/shift-templates.json](https://jipaiban.junshian.cn/catalog/shift-templates.json) |

**开源 MCP Server v2.3.0（MIT，免鉴权，44 个工具 + 8 份数据集，249/249 测试；可选 Academic BYOK）· Open-source MCP server v2.3.0 (MIT, no auth, 44 tools + 8 datasets, 249/249 tests; optional Academic BYOK)**

```bash
npx -y github:871922384/jikeyan-research-mcp
```

仓库 · Repository: [github.com/871922384/jikeyan-research-mcp](https://github.com/871922384/jikeyan-research-mcp)

| 工具 · Tool | 用途 · Purpose |
| --- | --- |
| `recommend_clinical_stat` | 按研究设计推荐统计方法 · Suggest statistical methods for a design |
| `calculate_sample_size` | 样本量与功效计算 · Sample size and power |
| `search_sci_phrasebank` | 学术句型检索 · Academic phrasing lookup |
| `reporting_checklist` | 报告规范条目 · Reporting-guideline items |
| `lookup_doi_pmid` | 题录修复 · Bibliographic metadata repair |
| `search_open_access` | 合法 OA 全文定位 · Lawful open-access locations (no paywall bypass) |
| `generate_submission_timeline` | 投稿节点倒推 · Backward submission timeline |
| `generate_shift_cycle` | 生成 RFC 5545 倒班 `.ics` · Generate an RFC 5545 shift calendar |
| `search_oa_medical_journals` | 离线检索 7,500 本 OA 生物医学期刊 · Offline search over 7,500 OA biomedical journals |
| `get_2027_holiday_shift_calendar` | 12 国 2027 节假日倒班日历 · 12-country 2027 holiday shift calendars |
| `lookup_clinical_glossary` | 8 语种 120 条临床研究术语 · 120 clinical-research terms in 8 languages |
| `design_clinical_study_protocol` | 8 类临床研究方案蓝图 · Eight clinical study-protocol blueprints |
| `generate_clinical_table1` | 出版级 Table 1 基线表（SMD、缺失、Markdown/LaTeX） · Publication-ready Table 1 with SMD and export |
| `evaluate_covariate_balance_psm` | PSM 协变量平衡诊断（SMD、方差比、Kish ESS） · Propensity-score balance diagnostics |
| `run_clinical_regression` | Table 2 回归（OLS+VIF / Logistic / Zou 2004 Modified Poisson HC0/HC1，森林图） · Table 2 regression with forest plot |
| `run_meta_analysis` | OR / RR / RD / MD / SMD / HR 合并，固定效应 / MH / DL 随机效应、Q / I² / τ² 与森林图数据 · Effect-size pooling with heterogeneity |
| `evaluate_diagnostic_accuracy` | 2×2 准确性、Clopper-Pearson / Wilson 区间、DeLong 配对 ROC、DCA 与 Brier 校准 · Accuracy, DeLong ROC, DCA and calibration |
| `generate_rct_randomization` | 简单 / 变长区组 / 分层 / Pocock–Simon 最小化随机 + SHA-256 审计清单 · Randomization with SHA-256 audit manifests |
| `calculate_survival_km_logrank` | Kaplan-Meier（Greenwood log-log 区间）、log-rank 家族、Cox C-index 与 RMST / ΔRMST · Survival analysis |
| `evaluate_agreement_reliability` | κ / Gwet AC1 / 6 型 ICC / Lin's CCC / Bland–Altman / Cronbach α · Agreement and reliability statistics |
| `grade_evidence_sof` | GRADE 证据确定性 + Summary of Findings（OR/RR/HR → 每千人绝对风险、Altman NNT、OIS、5 降级 + 3 升级） · GRADE certainty and Summary of Findings |
| `pool_multiple_imputation_rubin` | 缺失数据审计 + Rubin's Rules（Barnard–Rubin 自由度、FMI）+ 临界点敏感性热图 · Missing-data audit, Rubin pooling and tipping-point analysis |
| `adjust_multiple_testing_fdr` | 7 种 FWER/FDR 校正 + Storey q-value + Lan-DeMets OF/Pocock/HSD 期中分析边界 · Multiple-testing and group-sequential boundaries |
| `analyze_competing_risks_cif` | Aalen-Johansen 累积发生率 + Aalen 影响函数 SE + log-log CI + Gray (1988) 检验 + 朴素 1−KM 高估 · Aalen-Johansen CIF, Gray test and naive 1−KM over-estimate |
| `run_network_meta_analysis` | Rücker (2012) 图论网状 Meta：伪逆降权、多臂试验、League Table、P-score 与节点拆分 · Rücker graph-theoretical NMA with league table, P-scores and node-splitting |
| `build_pubmed_clinical_query` | 10 种设计的 PubMed / Europe PMC / OpenAlex 平衡检索式，broad/narrow、PICO 组合与 PRISMA-S 记录 · Balanced clinical search builder |
| `generate_prisma_2020_flow` | PRISMA 2020 流程图（四项守恒恒等式）、SVG 输出与 27 项双语核对单 · PRISMA 2020 flow with conservation checks |
| `evaluate_model_calibration` | 预测模型校准：校准截距/斜率、Brier、ICI / E50 / E90、Hosmer-Lemeshow、DeLong AUC、DCA 与 NRI / IDI · Prediction-model calibration |
| `calculate_cluster_rct_icc` | 整群随机试验 ICC、设计效应与群校正的效能 / 样本量 · Cluster-RCT ICC and design effect |
| `run_interrupted_time_series` | 分段 ITS（Durbin-Watson / Ljung-Box 诊断、Newey-West HAC、AR(1) GLS）与 CITS · Interrupted time series |
| `run_nonparametric_clinical_test` | Mann-Whitney、符号秩、Kruskal-Wallis、Friedman 与精确分类检验，含 Hodges-Lehmann 区间 · Nonparametric and exact tests |
| `search_multi_source_literature` | 一次查询五个公开文献源，按源计数并去重 · One query across five public registries with dedup |
| `read_oa_paper_fulltext_slice` | 合法 OA 全文的分页 / 分章切片，标注来源与许可 · Lawful OA full-text slices with source and licence |
| `explore_citation_graph` | 基于 OpenAlex 引文图的前向 / 后向引用 · Forward and backward citation neighbourhoods |
| `verify_and_auto_cite` | 逐条核验参考文献并按指定格式生成引用 · Verify references and return formatted citations |
| `search_clinical_trials_gov` | ClinicalTrials.gov v2 按病种 / 干预 / 分期 / 状态检索 · ClinicalTrials.gov v2 study search |
| `get_academic_byok_status` | 检查本地是否配置可选 Academic BYOK 及各来源吞吐说明 · Report optional Academic BYOK status |

**8 份 CC-BY-4.0 数据集（可脱离 MCP 单独下载复用）· 8 CC-BY-4.0 datasets (usable without the server)**

| 数据集 · Dataset | 条目 · Items | 内容 · Content |
| --- | --- | --- |
| `sci-medical-phrasebank-bilingual` | 128 | 双语 SCI 学术句型 · Bilingual academic phrasing |
| `clinical-biostatistics-decision-tree` | 49 | 统计方法决策规则 · Method-selection decision rules |
| `clinical-reporting-checklists` | 204 | 6 项报告规范的核对项 · Items across 6 reporting guidelines |
| `shift-work-cycle-templates` | 21 | 轮班周期模板 · Shift-cycle templates |
| `oa-medical-journals-7500` | 7,500 | 41 学科 OA 生物医学期刊索引 · 41-subject OA journal index |
| `public-holidays-2027-12countries` | 141 | 12 国 2027 法定节假日 · 2027 public holidays for 12 countries |
| `clinical-research-glossary-120` | 120 | 8 语种临床研究术语 · 8-language clinical-research glossary |
| `study-protocol-blueprints` | 8 | 临床研究方案蓝图 · Clinical study-protocol blueprints |

### 配套 Awesome 目录仓库 · Companion Awesome repositories

- [awesome-free-clinical-research-tools](https://github.com/871922384/awesome-free-clinical-research-tools) — 免费临床科研工具、7,500 本 OA 期刊库、968 页 8 语种术语库、400 篇生物统计指南、核对单与 MCP 接口的完整注解目录。 Annotated directory of free clinical research tools, the 7,500-journal OA library, the 968-page 8-language glossary, 400 biostatistics guides, reporting checklists and the MCP surface.
- [awesome-shift-work-schedules-and-ics-templates](https://github.com/871922384/awesome-shift-work-schedules-and-ics-templates) — 8 套全球倒班 `.csv` / `.ics` 模板、2,016 页 2027 节假日重叠矩阵、2,016 页逐月班制页、1,680 页 210 对班制两两对比、1,128 页单节假日值班矩阵、1,536 页 24 职业 × 8 班制适配页、96 个国家索引页、24 类职业指南与 `generate_shift_cycle` 工具说明。 Eight global shift `.csv` / `.ics` templates, the 2,016-page 2027 holiday-overlap matrix, 2,016 monthly pages, 1,680 pairwise comparison pages, 1,128 single-holiday duty-matrix pages, 1,536 career × pattern pages, 96 country indexes, 24 career guides and the `generate_shift_cycle` tool.

以上两份仓库与本仓库互为反向链接：本仓库提供可下载模板文件，两份 Awesome 仓库提供目录、选取标准与在线入口。 The three repositories link back to each other: this one holds the downloadable template files, the two Awesome repositories hold the directory, selection criteria and online entry points.

### 开源生态仓库 · Open-source ecosystem repositories

63 个公开生态仓全部免账号使用，并各自写明适用范围。四个线上站点合计 **24,697,728 条 4 域名 8 语种可索引 URL**（唯一规范 URL 12,658,347）。

All 63 public ecosystem repositories are free to use without an account, and each states its own scope. The four live sites publish **24,697,728 indexable URLs across 4 domains and 8 languages** (12,658,347 unique canonical URLs).

| 仓库 · Repository | 版本 · Version | 交付物 · What it provides |
| --- | --- | --- |
| [`jikeyan-research-mcp`](https://github.com/871922384/jikeyan-research-mcp) | `v2.3.0` | 44 个免鉴权 MCP 工具 + 8 份 CC-BY-4.0 数据集，含多源文献检索、OA 全文切片与引文核验，可选 Academic BYOK，249/249 测试 · 44 no-auth MCP tools + 8 CC-BY-4.0 datasets, 249/249 tests |
| [`jikeyan-agent-skills`](https://github.com/871922384/jikeyan-agent-skills) | `v1.7.0` | 26 个跨平台 Agent 技能，33/33 + 1 live 测试、75 个端点 HTTP 200 · 26 cross-platform agent skills, 33/33 + 1 live tests |
| [`open-biomedical-oa-journals`](https://github.com/871922384/open-biomedical-oa-journals) | `v1.0.0` | 7,500 本 DOAJ + OpenAlex 生物医学 OA 期刊，41 学科 · 7,500 OA journals across 41 subjects |
| [`clinical-research-figure-templates`](https://github.com/871922384/clinical-research-figure-templates) | `v1.0.0` | 12 类出版级图表：零依赖 Python SVG CLI + 12 份 R + 12 份 Python 模板 · 12 figure types with three implementations |
| [`medical-sample-size-calculator`](https://github.com/871922384/medical-sample-size-calculator) | `v1.0.0` | 15 个临床样本量与效能公式，零依赖 Python 包 + CLI + R 对照 · 15 formulas, zero-dep Python package + CLI + R reference |
| [`clinical-biostatistics-and-reporting-checklists`](https://github.com/871922384/clinical-biostatistics-and-reporting-checklists) | `v1.0.0` | 6 套规范 204 条双语清单 + 49 统计规则 + 120 术语 + 128 SCI 句型 + 8 方案蓝图 · 204 bilingual checklist items plus rules, terms, phrases and blueprints |
| [`pubmed-doi-open-access-cli`](https://github.com/871922384/pubmed-doi-open-access-cli) | `v1.0.0` | 零依赖 DOI / PMID / PMCID 互查 + BibTeX/RIS + 合法 OA 检索 · zero-dep DOI/PMID/PMCID lookup, BibTeX/RIS and lawful OA search |
| [`global-shift-calendars-2027-ics`](https://github.com/871922384/global-shift-calendars-2027-ics) | `v1.0.0` | 273 份 RFC 5545 2027 倒班 `.ics` + 24 职业 + Python CLI · 273 RFC 5545 2027 calendars, 24 careers and a Python CLI |
| [`shift-work-ics-mcp`](https://github.com/871922384/shift-work-ics-mcp) | `v1.0.0` | 10 个免鉴权倒班 MCP 工具：13 种班制、逐日排班、RFC 5545 `.ics`、2026–2027 九国节假日冲突、夜班睡眠方案、Dinic 年假分配与 SHA-256 值班抽签，147/147 测试 · 10 zero-auth shift MCP tools with ICS export and auditable draws |
| [`meta-analysis-calculator-cli`](https://github.com/871922384/meta-analysis-calculator-cli) | `v1.0.0` | `meta-calc`：效应量合并、异质性、Egger、森林图与漏斗图 · pooled effects, heterogeneity, Egger and SVG plots |
| [`diagnostic-test-accuracy-cli`](https://github.com/871922384/diagnostic-test-accuracy-cli) | `v1.0.0` | `dta-calc`：2×2 准确性、DeLong ROC、决策曲线与校准 · accuracy, DeLong ROC, DCA and calibration |
| [`survival-analysis-km-logrank-cli`](https://github.com/871922384/survival-analysis-km-logrank-cli) | `v1.0.0` | `surv-calc`：KM、log-rank、Cox、C-index 与 RMST · Kaplan-Meier, log-rank, Cox, C-index and RMST |
| [`propensity-score-matching-cli`](https://github.com/871922384/propensity-score-matching-cli) | `v1.0.0` | `psm-calc`：倾向性评分匹配、IPTW、SMD/方差比平衡与 Love 图 · propensity-score matching, IPTW, balance diagnostics and Love plots |
| [`clinical-propensity-score-matching-cli`](https://github.com/871922384/clinical-propensity-score-matching-cli) | `v1.0.0` | `clinical-psm`：倾向性评分匹配（含卡钳与替换）、IPTW / ATT / 稳定化 / 重叠权重、SMD 与方差比、Love 图与 PS 镜像图、匹配后效应估计，R 4.6.1 `glm` 对账 ≤ 1e-8，399/399 测试 · Propensity-score matching, weighting and balance with R parity within 1e-8 |
| [`clinical-table1-baseline-cli`](https://github.com/871922384/clinical-table1-baseline-cli) | `v1.0.0` | `table1-calc`：Table 1 基线表、SMD 与 6 种出版级导出 · Table 1 baselines, SMD and six publication-grade exports |
| [`clinical-regression-models-cli`](https://github.com/871922384/clinical-regression-models-cli) | `v1.0.0` | `reg-table2`：Table 2 回归（OLS+VIF / Logistic / Modified Poisson）与森林图，277 项 R 对账 · Table 2 regression with forest plot, 277-item R reconciliation |
| [`clinical-trial-randomization-cli`](https://github.com/871922384/clinical-trial-randomization-cli) | `v1.0.0` | `rct-rand`：简单 / 区组 / 分层 / 最小化随机 + SHA-256 防篡改 · Randomization with SHA-256 audit manifests |
| [`clinical-agreement-reliability-cli`](https://github.com/871922384/clinical-agreement-reliability-cli) | `v1.0.0` | `agree-calc`：κ / Gwet AC1 / 6 型 ICC / Lin's CCC / Bland–Altman / Cronbach α，115 项 R 对账 · Agreement and reliability, 115-item R reconciliation |
| [`clinical-evidence-grading-grade-cli`](https://github.com/871922384/clinical-evidence-grading-grade-cli) | `v1.0.0` | `grade-sof`：GRADE 确定性 + SoF 表（绝对风险 / Altman NNT / OIS / 5 降级 + 3 升级），34/34 测试，R 4.6.1 Δ=0.0 · GRADE certainty and Summary of Findings |
| [`missing-data-rubins-rules-cli`](https://github.com/871922384/missing-data-rubins-rules-cli) | `v1.0.0` | 缺失审计 + Rubin's Rules（Barnard–Rubin df / FMI）+ 临界点二维热图，40/40 测试 · Missing-data audit, Rubin pooling and tipping points |
| [`clinical-multiple-testing-fdr-cli`](https://github.com/871922384/clinical-multiple-testing-fdr-cli) | `v1.0.0` | 7 法 FWER/FDR + Storey q-value + Lan-DeMets OF/Pocock/HSD 边界，59/59 测试 · Multiple-testing and group-sequential boundaries |
| [`clinical-missing-data-imputation-cli`](https://github.com/871922384/clinical-missing-data-imputation-cli) | `v1.0.0` | `clinical-mice`：MICE / PMM 多重插补（链式方程、供体选择、缺失诊断）+ Rubin's Rules（Barnard–Rubin df），77 项 R 4.6.1 `mice` 对账，最大相对差 1.20e-14，447/447 测试 · MICE / PMM multiple imputation, diagnostics and Rubin's Rules pooling |
| [`clinical-competing-risks-cif-cli`](https://github.com/871922384/clinical-competing-risks-cif-cli) | `v1.0.0` | `cif-calc`：Aalen-Johansen CIF（Aalen 影响函数 SE 与 log-log CI）、Gray (1988) 检验、病因特异性 Cox、Fine-Gray IPCW sHR 与 number-at-risk SVG，R 4.6.1 对账，488/488 测试 · Competing-risks CIF, Gray test and Fine-Gray sHR |
| [`clinical-competing-risks-cli`](https://github.com/871922384/clinical-competing-risks-cli) | `v1.0.0` | `clinical-competing-risks`：Aalen–Johansen 累积发生率（Aalen delta 方差与 log-log / 线性 CI）、Gray 1988 K 样本检验、Fine–Gray 亚分布风险回归与 naive `1−KM` 对照，自包含 SVG 报告；NumPy 轻依赖，R 4.6.1 `cmprsk 2.2-12` 对账 < 1e-15，400 项测试（358 纯 Python + 42 R 对账）· Aalen–Johansen CIF, Gray test and Fine–Gray subdistribution model |
| [`clinical-landmark-immortal-cli`](https://github.com/871922384/clinical-landmark-immortal-cli) | `v1.0.0` | 不朽时间与 landmark 生存分析：朴素 KM / Cox 对比 landmark 分析、Simon–Makuch 与 Mantel–Byar 校正生存、计数过程时依 Cox 与不朽人时账本，R 4.6.1 `survival 3.8.6` 对账 < 1e-11，497 项测试（424 纯 Python + 73 R 对账）· Landmark and immortal-time survival analysis with R parity under 1e-11 |
| [`clinical-bland-altman-ccc-cli`](https://github.com/871922384/clinical-bland-altman-ccc-cli) | `v1.0.0` | 方法比较：Bland–Altman 偏倚与 95% LoA 置信区间、比例偏倚、Lin's CCC（ρc、r、Cb）与 Passing–Bablok / Deming 回归，R 4.6.1 对账 ≤ 1e-15，597 项测试（515 纯 Python + 82 R 对账）· Bland–Altman, Lin's CCC and Passing–Bablok / Deming method comparison |
| [`clinical-roc-dca-auc-cli`](https://github.com/871922384/clinical-roc-dca-auc-cli) | `v1.0.0` | 经验 ROC 与梯形 AUC、精确 DeLong 方差与置信区间、配对 / 非配对 DeLong 检验、Youden / Closest-TopLeft / 代价加权切点、连续与分类 NRI / IDI，以及净收益 / 净减少决策曲线分析；614 项 pytest 检查（355 纯 Python + 259 项 R 4.6.1 `pROC` / `dcurves` / `Hmisc::improveProb` 对账，最大绝对差 3.3e-13）· Empirical ROC, DeLong tests, NRI / IDI and decision curve analysis |
| [`clinical-network-meta-analysis-cli`](https://github.com/871922384/clinical-network-meta-analysis-cli) | `v1.0.0` | Rücker (2012) 图论 NMA：伪逆降权、League Table、P-score、节点拆分，R `netmeta 3.9.0` 最大绝对差 1.07e-14，413/413 测试 · Graph-theoretical NMA |
| [`clinical-meta-regression-cli`](https://github.com/871922384/clinical-meta-regression-cli) | `v1.0.0` | `clinical-metareg`：研究级元回归（连续 / 分类调节变量）、FE / DerSimonian–Laird / REML、Knapp–Hartung 系数与综合检验、残差 `Q_E` / `I²_res`、`R²` 与 `Q_M`、确定性置换检验、影响诊断与气泡图 SVG、PRISMA 方法段；R 4.6.1 `metafor 5.2.1` 126 项对账最大绝对差 1.26e-10，343/343 测试 · Meta-regression with metafor parity |
| [`clinical-diagnostic-meta-cli`](https://github.com/871922384/clinical-diagnostic-meta-cli) | `v1.0.0` | `clinical-dta`：诊断试验准确性（DTA）双变量 Meta 分析，Reitsma (2005) 随机效应模型（ML / REML）、双变量预测区、SROC / AUC 与 Deeks 漏斗图不对称检验；R 4.6.1 `metafor::rma.mv(..., struct = "UN")` 至少八位小数吻合，462/462 测试 · Diagnostic test accuracy bivariate meta-analysis |
| [`clinical-trial-sequential-analysis-cli`](https://github.com/871922384/clinical-trial-sequential-analysis-cli) | `v1.0.0` | `clinical-tsa`：试验序贯分析（TSA），含 `D²` 信息量膨胀的所需信息量（RIS）、Lan–DeMets O'Brien–Fleming / Pocock / Kim–DeMets α 消耗与无效边界、累积 Z 曲线 SVG；base-R 4.6.1 交叉核验边界最大绝对差 ≤ 3e-9，390/390 测试 · Trial Sequential Analysis with alpha-spending boundaries |
| [`clinical-mendelian-randomization-cli`](https://github.com/871922384/clinical-mendelian-randomization-cli) | `v1.0.0` | `clinical-mr`：双样本孟德尔随机化（等位基因协调与链翻转、IVW 固定/随机效应、MR-Egger 多效性截距与 `I²_GX`、加权/简单中位数、加权众数、Cochran's Q、留一法、单 SNP 与 MR-Steiger 方向性、scatter / forest / funnel SVG），独立 R 4.6.1 实现对账最大绝对差 7.1e-15，358/358 测试 · Two-sample Mendelian randomization toolkit |
| [`clinical-bayesian-meta-cli`](https://github.com/871922384/clinical-bayesian-meta-cli) | `v1.0.0` | `clinical-bayes-meta`：贝叶斯层次随机效应 Meta 分析（精确二维 Gauss–Legendre 积分、Turner / 半正态 / 半柯西先验、精确后验混合区间、Savage–Dickey `BF10` 异质性检验、研究级收缩），独立 R 4.6.1 对账 329 项至约 1e-12，822 项 pytest 检查 · Bayesian hierarchical meta-analysis toolkit |
| [`clinical-causal-mediation-cli`](https://github.com/871922384/clinical-causal-mediation-cli) | `v1.0.0` | `clinical-mediation`：因果中介分析与 Imai 敏感性分析（自然间接 ACME 与直接 ADE 效应、Sobel / delta / Monte-Carlo / bootstrap 推断、残差相关敏感性曲线与精确零点 `rho*`），17 项 base-R 4.6.1 对账至 1.1e-14，489 项 pytest 检查 · Causal mediation and Imai sensitivity analysis |
| [`clinical-ipd-reconstruction-cli`](https://github.com/871922384/clinical-ipd-reconstruction-cli) | `v1.0.0` | `clinical-ipd`：从数字化 Kaplan–Meier 曲线做 Guyot (2012) 个体患者数据重建（风险人数区间、可选总事件数约束），下游 KM 重估、Cox 风险比与 95% CI、log-rank / Wilcoxon / Tarone–Ware 检验、RMST 差值及叠加 / 风险表 SVG；R 4.6.1 `survival 3.8.6` 对账 7.3e-14，278 项 pytest 检查 · Guyot IPD reconstruction with survival validation |
| [`clinical-calibration-nomogram-cli`](https://github.com/871922384/clinical-calibration-nomogram-cli) | `v1.0.0` | `clinical-calibration`：预测模型校准与临床效用，含 CITL 与校准斜率、O/E、Brier 与缩放 Brier / IPA、LOESS ICI / E50 / E90、Hosmer–Lemeshow、DeLong AUC、Harrell C-index 与 0.01–0.99 阈值决策曲线分析，附校准曲线与 DCA SVG；base-R 4.6.1 `glm` / `pchisq` 对账 8.5e-12，361 项 pytest 检查 · Prediction-model calibration and decision curve analysis |
| [`jikeyan-open-api-sdk`](https://github.com/871922384/jikeyan-open-api-sdk) | `v1.4.0` | 零依赖 Python + Node SDK/CLI，10 个公开 REST 端点、10 设计 × 8 语种 MeSH 链接与托管稿件审阅工具，132 Python + 78 Node 测试 · Python and Node SDK for the public REST API |
| [`clinical-study-protocol-generator-cli`](https://github.com/871922384/clinical-study-protocol-generator-cli) | `v1.1.0` | `clinical-protocol`：10 种设计的中英 Markdown / JSON / LaTeX 方案脚手架，60/60 测试 · Protocol scaffolding for 10 designs |
| [`pubmed-mesh-clinical-queries-cli`](https://github.com/871922384/pubmed-mesh-clinical-queries-cli) | `v1.0.0` | `pubmed-query`：10 种设计的 PubMed / Europe PMC / OpenAlex 检索式与 PRISMA-S，103/103 测试 · Balanced clinical query builder |
| [`medical-systematic-review-prisma-cli`](https://github.com/871922384/medical-systematic-review-prisma-cli) | `v1.0.0` | `prisma-review`：PRISMA 2020 SVG 流程图、三级去重、RoB 2 图与 27 项核对单，141/141 测试 · PRISMA 2020 toolkit |
| [`clinical-biostatistics-r-templates`](https://github.com/871922384/clinical-biostatistics-r-templates) | `v1.0.0` | 16 套 R 生物统计脚本 + 合成数据 + base-R 验证套件，71/71 测试 · 16 R biostatistics scripts |
| [`clinical-research-latex-templates`](https://github.com/871922384/clinical-research-latex-templates) | `v1.0.0` | 8 套期刊中立 LaTeX 模板，全部 `pdflatex` 编译，43/43 测试 · Eight journal-neutral LaTeX templates |
| [`clinical-epidemiology-calculators-cli`](https://github.com/871922384/clinical-epidemiology-calculators-cli) | `v1.0.0` | `clinical-epi`：MH OR/RR、CMH、ASR / SMR、发病密度、PAF、McNemar 与 R0，136/136 测试 · Epidemiology engines |
| [`clinical-pharmacokinetics-nca-cli`](https://github.com/871922384/clinical-pharmacokinetics-nca-cli) | `v1.0.0` | `clinical-pk`：非房室分析、生物等效性 TOST、单房室模型与 SVG 药时曲线，189/189 测试 · Pharmacokinetics NCA |
| [`clinical-prediction-model-calibration-cli`](https://github.com/871922384/clinical-prediction-model-calibration-cli) | `v1.0.0` | `clinical-predcal`：校准、Brier、ICI / E50 / E90、Hosmer-Lemeshow、DeLong AUC、DCA 与 NRI / IDI，313/313 测试 · Prediction-model calibration |
| [`clinical-longitudinal-lmm-cli`](https://github.com/871922384/clinical-longitudinal-lmm-cli) | `v1.0.0` | `clinical-lmm`：REML/ML 线性混合模型、ICC、重复测量 ANOVA 与整群试验效能，295/295 测试 · Longitudinal LMM |
| [`clinical-dose-response-curves-cli`](https://github.com/871922384/clinical-dose-response-curves-cli) | `v1.0.0` | `clinical-dr`：4PL/5PL Hill 曲线、ED50、Michaelis-Menten 与 Bliss/HSA/Loewe 协同，251/251 测试 · Dose-response fitting |
| [`clinical-parametric-survival-aft-cli`](https://github.com/871922384/clinical-parametric-survival-aft-cli) | `v1.0.0` | `clinical-aft`：Weibull / exponential / log-normal / log-logistic / Gompertz MLE、AFT 与 RMST，409/409 测试 · Parametric survival / AFT |
| [`clinical-quasi-experimental-its-did-cli`](https://github.com/871922384/clinical-quasi-experimental-its-did-cli) | `v1.0.0` | `clinical-its-did`：分段 ITS、Newey-West HAC、AR(1) GLS、CITS 与 TWFE DiD，312/312 测试 · ITS and difference-in-differences |
| [`clinical-nonparametric-exact-tests-cli`](https://github.com/871922384/clinical-nonparametric-exact-tests-cli) | `v1.0.0` | `clinical-nonparam`：Mann-Whitney、符号秩、Kruskal-Wallis、Friedman、精确检验与 Hodges-Lehmann 区间，361/361 测试 · Nonparametric and exact tests |
| [`clinical-bayesian-trial-design-cli`](https://github.com/871922384/clinical-bayesian-trial-design-cli) | `v1.0.0` | `clinical-bayes-trial`：Beta-Binomial 后验、PPoS、Simon 两阶段、BOIN 与 O'Hagan assurance，297/297 测试 · Bayesian trial design |
| [`clinical-subgroup-interaction-forest-cli`](https://github.com/871922384/clinical-subgroup-interaction-forest-cli) | `v1.0.0` | `clinical-subgroup`：2×2 亚组效应、Cochran Q / Breslow-Day / Gail-Simon 交互检验、多重校正 p 值、臂 × 亚组回归与森林图 SVG，619/619 测试 · Subgroup interaction and forest plots |
| [`clinical-causal-mediation-analysis-cli`](https://github.com/871922384/clinical-causal-mediation-analysis-cli) | `v1.0.0` | `clinical-mediation`：Imai–Keele–Tingley ACME/ADE 分解、Sobel / Aroian / Goodman 检验、中介-暴露交互、蒙特卡洛推断、IKY 敏感性分析与 SVG，352/352 测试 · Causal mediation analysis |
| [`jikeyan-scholar-workbench`](https://github.com/871922384/jikeyan-scholar-workbench) | `v1.0.0` | 本地优先免鉴权科研工作台：多源检索、合法 OA 全文阅读、引文图、题录核验与本地 SQLite 项目库，295/295 测试 · Local-first research workbench |
| [`dsh-jikeyan-scholar`](https://github.com/871922384/dsh-jikeyan-scholar) | `v1.0.0` | DeepSeek Harness 原生 Cordis 插件包：12 个免鉴权工具，零运行时依赖，79/79 测试 · DeepSeek Harness plugin with 12 tools |
| [`jikeyan-plugin-codex`](https://github.com/871922384/jikeyan-plugin-codex) | `v1.0.0` | Codex / Claude Code / OpenClaw / Cursor / Windsurf / VS Code / A2A 多 harness 插件：8 个工作流技能，13/13 测试 · Multi-harness agent plugin |
| [`dify-plugin-jikeyan-scholar`](https://github.com/871922384/dify-plugin-jikeyan-scholar) | `v1.0.0` | Dify / Coze 插件 `.difypkg` + OpenAPI 3.1，8 个研究工具，181/181 测试 · Dify and Coze plugin |
| [`jikeyan-ide-extensions`](https://github.com/871922384/jikeyan-ide-extensions) | `v1.0.0` | VS Code / Open VSX / Trae / WorkBuddy·CodeBuddy / Coder / Cursor / Windsurf / Cline / Roo / Kiro / Zed 扩展与安装器，23/23 测试；Release 另附 `jikeyan-scholar-1.0.0.vsix` · Universal IDE extension pack with a VSIX asset |
| [`jikeyan-scholar-extension`](https://github.com/871922384/jikeyan-scholar-extension) | `v1.0.0` | Manifest V3 浏览器扩展（Chrome / Edge / Brave / Arc / Firefox）：一键抓取 DOI 元数据、查找合法 OA 全文、复制规范引用，仅 `activeTab` + `storage` 权限，46/46 测试 · MV3 browser companion with minimal permissions |
| [`awesome-free-clinical-research-tools`](https://github.com/871922384/awesome-free-clinical-research-tools) | — | 免费临床科研工具、OA 期刊、术语、指南与核对单注解目录 · annotated free-tool directory |
| [`awesome-shift-work-schedules-and-ics-templates`](https://github.com/871922384/awesome-shift-work-schedules-and-ics-templates) | — | 倒班模板、618,956 页倒班日历站、国家索引与职业指南 · shift templates and the 618,956-page calendar site |
| [`clinical-research-and-shift-templates`](https://github.com/871922384/clinical-research-and-shift-templates) | — | 本仓库：可下载科研与倒班模板 · this repository: downloadable research and shift templates |
| [`871922384`](https://github.com/871922384/871922384) | — | GitHub Profile 总控页：63 个公开仓、一键安装、四个线上站点与合规边界 · GitHub Profile hub for all 63 public repositories |

## 官方产品 · Official products

- [极科研 · Jikeyan](https://jikeyan.cn/) 管理临床科研项目、里程碑、等待事项和投稿进度。极科研不是患者级 CRF，不收集患者隐私数据，也没有官方付费聊天或订阅。 Jikeyan tracks project milestones, pending items, and submissions. It has no patient-level CRF, does not collect private patient data, and offers no official paid chat or subscription.
- [极排班 · Tembri](https://jipaiban.junshian.cn/) 用于个人倒班日历，可按周期记录班次，也可以拍摄班表、逐日核对后再导入。 Tembri keeps a personal shift calendar and lets you review a photographed roster before importing it.
- [极阅 · Jiyue](https://jikeyan.cn/jiyue/) 是本地优先的 iPhone 文献阅读器，支持导入已有 PDF、做批注和寻找合法开放获取版本。 Jiyue is a local-first iPhone reader for importing and annotating PDFs and finding lawful open-access copies.
- [极研期刊助手 · JiYan Journal Companion](https://jikeyan.cn/jiyan-journal-companion/) 是浏览器扩展，可在支持的学术检索页面查看带可追溯来源的期刊信息。 The browser extension displays journal information with traceable sources on supported research sites.

模板中的日期、人员角色和编号都是虚构示例。模板按 [MIT 许可证](LICENSE) 发布。
The example dates, roles, and identifiers are fictional. Templates are published under the [MIT License](LICENSE).
