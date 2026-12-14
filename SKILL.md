---
name: ai-review-revision-loop
description: 用真实证据驱动医学论文审稿、定向修复、全量回归与投稿包审计。适用于投稿前自查、Major Revision、多份 AI 审稿意见综合、统计结果复核，以及图表编号、引用、DOCX/PDF 和交付文件的一致性检查。
---

# AI Review–Revision Loop

把“AI 审稿”变成可核查的修订闭环：**读证据 → 分级问题 → 真实修复 → 全量回归 → 异视角复核 → 范围限定交付**。

本 Skill 不把“审稿清单通过”当作“稿件没有问题”，也不替代作者、统计师或期刊编辑的最终判断。

## 何时使用

- 投稿前模拟统计、临床和编辑视角审查。
- 将一份或多份审稿意见转成逐条修复计划。
- 新增分析、重排章节或增删图表后做跨文档回归。
- 核对主稿、补充材料、图表、参考文献和投稿包。
- 对 DOCX、PDF、图件做程序化或渲染级 QA。

普通润色不必启动完整流程；只加载与任务相关的参考文件。

## 输入与范围

先记录：

1. 当前稿件、补充材料和目标期刊；明确哪个文件是当前权威版本。
2. 审稿意见、原始数据、分析脚本和结果对象的位置。
3. 用户要求的交付格式与允许修改的范围。
4. 本次无法访问或无法验证的证据。

**保护原件。** 对已有交付件只做范围明确的定点修改；除非用户要求，不重跑整个构建管线、不覆盖作者手改、不整理或删除无关文件。

## 核心门禁

### 1. 证据门禁

- 数值回到原始数据、实际分析脚本和结果对象，不让摘要、表格和旧稿彼此“互证”。
- 变量定义回到官方问卷、编码手册或数据字典；统计实现读取实际被调用的函数。
- 文献、项目名和新近事实回到一手来源；查不到就不作为事实引用。
- AI 或审阅者报告的问题同样是待核查主张，先排除假阳性，再修改。

### 2. 修复门禁

按影响排序，而不是按修改难度排序：

- **P0｜数据与结论**：不可能值、样本或模型错配、核心结果不可复现。
- **P1｜方法与表述**：设计、统计、因果措辞、验证边界、重要局限。
- **P2｜结构与规范**：引用、图表首现顺序、声明、期刊格式、投稿文件。
- **P3｜语言与呈现**：冗余、风格、排版和不影响结论的清晰性问题。

新增数值必须实际计算并保留来源。重定位或重跑主分析后，同步重建所有依赖结果，包括摘要、表格、图、图注、Cover letter 和清单；不只替换局部数字。

### 3. 回归门禁

同时从两侧构建清单：

- **改动面**：本轮新增、删除、移动或重算影响了什么。
- **规范面**：该文体、研究设计和目标期刊本来就必须满足什么。

插入、删除、重排章节或增删图表属于结构性改动，必须重跑全量一致性检查，而非只验改动点。用户反复追问“确定吗”时，补充未覆盖视角，不复述旧结论。

### 4. 独立复核门禁

收工前至少加入一个不同视角：

- **复算视角**：从源数据重新计算关键数字，检查模型定义、尺度和舍入。
- **临床／领域视角**：检查解释、创新性、外推与机制过度声称。
- **生产编辑视角**：检查首现顺序、文件完整性、字体、图件和投稿规范。

可使用独立审阅者；不可用时就以全新检查表和一手证据重新审查。审阅者结论仍需主流程核验。

### 5. 交付门禁

只报告实际执行过的检查及其范围：

> 已检查 A、B、C，结果为……；未检查 D、E，原因是……；仍需作者／编辑确认……。

不要说“遗留问题 0”“绝对没有错误”或“保证可以投稿”。阴性结果只适用于指定文件、指定版本和指定检查项。

## 标准流程

### Step 1｜建立问题账本

每份意见记录：`ID｜来源｜原文位置｜严重度｜主张｜所需证据｜处置｜验证状态`。

多份意见分为：

- 共识问题：优先核查，通常优先修复。
- 单方问题：验证后再采纳。
- 冲突意见：列出证据、代价和推荐方案；涉及研究定位时交作者决定。

### Step 2｜定向修复

- 先修 P0，再修方法、规范和语言。
- 保留“意见 → 修改位置 → 证据 → 验证”的映射。
- 发现旧结论被新证据削弱时，如实撤回或降级，不为维持叙事而隐藏。
- 不做用户未授权的额外章节重写或研究设计变更。

### Step 3｜编号与引用回归

Table、Table S、Figure、Figure S 分别检查：

- 编号存在、连续且标题与实体对应。
- 正文首次提及顺序符合目标规范。
- 重编号同步正文、标题、物理排列、文件名和跨文档声明。
- 参考文献按目标格式重排后，正文引用也同步重映射，无悬空、无孤儿。

```bash
python scripts/check_figure_table_order.py <主线稿> [<补充材料>] [--figures Figures]
python scripts/assert_numbering_order.py <Manuscript.docx> <Supplementary.docx>
python scripts/renumber_figure_table_refs.py --main X --supp Y  # 先 dry-run
```

脚本只覆盖其实际实现的项目；先看 `--help` 和输出范围，不把单一脚本当作全文合规证明。

### Step 4｜渲染与投稿包检查

- DOCX 修改后重新打开，并在需要 PDF 时重新渲染；不能沿用旧 PDF。
- 检查图表清晰度、裁切、重叠、字体、表格结构和图注内容。
- 核对声明中的词数、图表数、参考文献数和实际文件。
- 投稿夹只放目标期刊要求及用户确认的文件；未知作者信息保留明确占位，不编造。
- 对最终版本重新跑关键断言，而不是沿用上一版结果。

按需使用：

```bash
python scripts/pre_submission_compliance_check.py --help
python scripts/verify_deliverable.py --help
python scripts/rendered_page_qa.py --help
```

### Step 5｜交付回执

包含：

1. 当前版本与修改范围。
2. 主要问题及处置对照。
3. 实际运行的验证、结果和日志位置。
4. 未覆盖项目、外部依赖和人工步骤。
5. 交付文件清单；明确哪个是最终阅读或上传版本。

## 按需加载参考文件

| 任务 | 参考文件 |
|---|---|
| 多份 AI 意见综合 | `references/multi-ai-review-synthesis.md` |
| 异视角对抗复核 | `references/multi-lens-adversarial-review.md` |
| 外部 AI 主张核查 | `references/verifying-external-ai-review-claims.md` |
| 投稿前完整 QA | `references/submission-readiness-adversarial-qa.md` |
| 图表重编号与首现顺序 | `references/figure-table-renumbering-and-order-compliance.md` |
| 投稿包一致性 | `references/submission-package-consistency-audit.md` |
| 审稿要求重算 | `references/review-demanded-recomputes-and-validation.md` |
| DOCX 定点修改 | `references/docx-surgical-editing.md`、`references/docx-programmatic-edit-safety.md` |
| 图件与渲染 QA | `references/docx-and-figure-programmatic-qa.md`、`references/render-level-qa-and-regression-traps.md` |
| 期刊与交付要求 | `references/journal-submission-compliance.md`、`references/delivery-conventions.md` |
| 历史事故与逐轮记录 | `references/version-round-logs.md`、`references/common-pitfalls.md` |

历史记录用于回溯，不要每次全部读入。新增经验优先写入专题参考文件，主文件只保留稳定流程和导航。

## 最小完成标准

- 每条已处理意见能定位到修改和证据。
- 关键数字已从一手结果复核，或明确标为未复核。
- 结构性改动后已做全量回归。
- 至少一个不同视角参与最终复核。
- 最终交付件已重新打开或渲染检查。
- 回执清楚区分“已验证”“未验证”“需人工决定”。
