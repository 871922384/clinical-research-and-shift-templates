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

CSV 日期使用 `YYYY-MM-DD`。在正式工作表中填写责任人、截止日和可核对的完成凭据。科研模板只记录项目一层的信息，请将患者姓名、住院号、病例或随访明细留在机构批准的系统内。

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

### JiYan Research English Global Tools & Guides (`global.jikeyan.cn`)

- [PRISMA 2020 Flow Diagram Generator](https://global.jikeyan.cn/en/tools/prisma-2020-flow-diagram/) — Free Online PRISMA 2020 Flow Diagram Generator (SVG & 2x PNG).
- [Clinical Study Sample Size Calculator](https://global.jikeyan.cn/en/tools/sample-size-calculator/) — Free Clinical Study Sample Size Calculator.
- [DOI & PMID Citation Generator](https://global.jikeyan.cn/en/tools/doi-citation-generator/) — Free DOI & PMID Citation Generator.
- [Open Access Paper Finder](https://global.jikeyan.cn/en/tools/open-access-paper-finder/) — Legal Open Access Paper Finder.
- [English Clinical Research & Literature Guides](https://global.jikeyan.cn/en/guides/) — 16 English Clinical Research & Literature Guides.
- [Biostatistics Method Selection & Reporting Guides (`/en/stats/`)](https://global.jikeyan.cn/en/stats/) — 36 English biostatistics method selection and EQUATOR reporting guides (CONSORT, STROBE, PRISMA 2020, TRIPOD, STARD, CARE, SPIRIT, GRADE).

### 极排班 / Tembri 免费工具与中英模板（`jipaiban.junshian.cn`）

- [倒班周期日历 `.ics` 生成器](https://jipaiban.junshian.cn/tools/shift-cycle-generator/) — 在线倒班周期日历 `.ics` 生成器。
- [倒班工时与夜班天数统计器](https://jipaiban.junshian.cn/tools/shift-hours-calculator/) — 倒班工时与夜班天数统计器。
- [夜班作息恢复计划器](https://jipaiban.junshian.cn/tools/night-shift-sleep-planner/) — 夜班作息恢复计划器。
- [调班换班沟通卡片生成器](https://jipaiban.junshian.cn/tools/shift-swap-card/) — 调班换班沟通卡片生成器。
- [中文倒班模板库](https://jipaiban.junshian.cn/templates/) — 16 套中文倒班模板。
- [中文岗位排班专题库（`/rosters/`）](https://jipaiban.junshian.cn/rosters/) — 覆盖临床医护、公安消防、制造运维、交通服务等多岗位倒班场景专题。
- [English Shift Rotation Templates](https://jipaiban.junshian.cn/en/templates/) — 15 English Shift Rotation Templates (Panama 2-2-3, DuPont, Pitman, 12h ICU, etc.).
- [English Job-Specific Shift Roster Guides (`/en/rosters/`)](https://jipaiban.junshian.cn/en/rosters/) — Shift roster guides tailored by clinical and frontline roles (NICU, PICU, ICU, ER, firefighter, EMS, factory, etc.).
- [English Shift Planning Guides (`/en/guides/`)](https://jipaiban.junshian.cn/en/guides/) — Practical English guides on 3×12, Panama vs. DuPont, Pitman, night-shift recovery, and local-first shift calendars.

## 官方产品 · Official products

- [极科研 · Jikeyan](https://jikeyan.cn/) 管理临床科研项目、里程碑、等待事项和投稿进度。极科研不是患者级 CRF，不收集患者隐私数据，也没有官方付费聊天或订阅。 Jikeyan tracks project milestones, pending items, and submissions. It has no patient-level CRF, does not collect private patient data, and offers no official paid chat or subscription.
- [极排班 · Tembri](https://jipaiban.junshian.cn/) 用于个人倒班日历，可按周期记录班次，也可以拍摄班表、逐日核对后再导入。 Tembri keeps a personal shift calendar and lets you review a photographed roster before importing it.
- [极阅 · Jiyue](https://jikeyan.cn/jiyue/) 是本地优先的 iPhone 文献阅读器，支持导入已有 PDF、做批注和寻找合法开放获取版本。 Jiyue is a local-first iPhone reader for importing and annotating PDFs and finding lawful open-access copies.
- [极研期刊助手 · JiYan Journal Companion](https://jikeyan.cn/jiyan-journal-companion/) 是浏览器扩展，可在支持的学术检索页面查看带可追溯来源的期刊信息。 The browser extension displays journal information with traceable sources on supported research sites.

模板中的日期、人员角色和编号都是虚构示例。模板按 [MIT 许可证](LICENSE) 发布。
The example dates, roles, and identifiers are fictional. Templates are published under the [MIT License](LICENSE).
