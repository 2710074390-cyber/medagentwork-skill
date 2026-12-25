---
name: medagentwork
description: 医学题库生产管线（五阶段 Agent 工作流：出题→质检→修复→成册），带确定性门禁校验、Bloom 认知分层配额、金标准比对与回归教训库。Invoke when 用户要从教材/笔记批量生成医学题库或复习资料、提到 MedAgentWork、题库生产、出题质检、押题卷、复习手册生成，或需要对已有题库做质量门禁校验。
category: ai
risk: critical
source: community
date_added: "2026-09-21"
author: 2710074390-cyber
license: MIT
tags: [medical-education, question-generation, quality-gate, llm-pipeline, agent-workflow]
tools: [claude, cursor, gemini, codex, opencode, kiro, trae, workbuddy, dsh]
---

# MedAgentWork — 医学题库生产管线

把教材/笔记变成高质量题库与复习手册的完整工作流。五个角色接力（MedMaster 编排 → MedGen 出题 → MedQC 质检 → MedFix 修复 → MedReview 成册），每个阶段转换由**确定性 Python 门禁**强制校验——门禁不通过，管线停止（Orchestrator-as-Enforcer，HC-12）。

本 skill 由 MedAgentWork 原项目转化而来，核心管线**零第三方依赖**（纯 Python 标准库），开箱即用。

> ⚠️ **前置条件：数据需自备**
> 本 skill 只含**机制**不含**数据** —— 没有真题、教材。金标准（`GoldenSet/`）由你手动维护；无金标准时管线会走「降级模式」（见 §6）。

## When to Use This Skill（定位与适用边界，先判断要不要用）

**定位**：一条**医学题库生产的工业流水线**（不是问答工具）——用 CI/CD 工程范式（Pipeline as Code + Quality Gate）治理 LLM 出题的不确定性。核心主张：**LLM 自检不可信，一切质量判定交给确定性脚本**。

**何时触发本技能**：用户要从教材/笔记**批量**生成医学题库或复习资料、提到 MedAgentWork / 题库生产 / 出题质检 / 押题卷 / 复习手册，或需要对已有题库做**质量门禁校验**时。

| ✅ 适用 | ❌ 不适用 |
|---|---|
| 教材/笔记 → 系统化复习资料 + 配套题库 | 单题问答、临时查资料（流水线开销远大于收益） |
| 教研团队批量题库建设（需可追溯/可复现/可审计） | 需要医疗诊断建议（见 `Boundaries`） |
| 作为「LLM + 确定性门禁」工程范式的参考实现 | 无自有素材/金标准（本 skill 不含真题、教材） |
| 有自备真题/权威题库（`GoldenSet/`）的用户 | 需要单题即时作答（流水线开销远大于收益） |

**三条最容易被高估的局限**（完整清单见随仓库分发的 `README.md`「局限性」一节；只安装 `skills/medagentwork/` 时见本文件 §7.1）：

1. **门禁只保证形式质量，不保证临床正确性** —— 过了门禁 ≠ 题目正确（详见 §7.1）。
2. **只有 Bloom 一维做了独立重算** —— `D20` 等仍读 LLM 自述，门禁只保证「字段存在且非 0」。
3. **金标准是硬门槛** —— `HC-18` 要求每批 15%–20% 为金标准引用题；无金标准只能走降级，**该批次无兜底**。

## Security & Safety Notes（安全与权限说明）

本技能 `risk: critical` —— 它会**执行本地 Python 脚本并写入文件系统**。使用前请确认以下边界：

| 项 | 说明 |
|---|---|
| **运行环境** | 纯本地、**无网络请求**（核心管线零第三方依赖，不调用任何外部 API） |
| **写入范围** | **仅当前工作区目录**：`输入素材/`、`中间产物/`、`质检报告/`、`最终产物/`、`复习资料/`、`reports/`、`workflow_state.json` |
| **不触碰** | 工作区之外的任何路径；不修改系统配置；不安装系统级软件 |
| **脚本执行前提** | **所有脚本必须在工作区目录下运行**（脚本按 `cwd` 定位产物目录）。在错误目录执行会把产物写到意外位置 |
| **需要确认的动作** | 覆盖已有产物、清理 `reports/`、删除任何文件 —— 执行前须向用户确认 |
| **依赖安装** | 可选依赖（PyYAML / jsonschema / jieba）由用户自行决定是否安装；**不安装也能完整跑通** |
| **内容责任** | 不提供医疗诊断建议；**答案正确性由人工签收负责**（见 §7.1 边界声明） |

> 建议首次使用先在**独立空目录**中试跑，确认产物落点符合预期后再用于正式批次。

## 1. 运行模型（先读）

两个目录，职责分离：

| 目录 | 位置 | 内容 |
|---|---|---|
| **本 skill 目录**（下文 `{SKILL}`） | 安装位置，只读 | 门禁脚本 `scripts/`、角色手册 `references/`、产物契约 `schemas/`、交付模板 `assets/`、管线配置 `pipeline.yaml` |
| **你的工作区** | 你自己的项目目录 | 素材输入、全部产物、状态文件（由本管线写入） |

**铁律：所有脚本必须在工作区目录下运行**（脚本按当前目录定位 `中间产物/`、`workflow_state.json` 等）：

```bash
cd <你的工作区>
python {SKILL}/scripts/validate_options.py --batch batch001
```

依赖：核心管线（validate/gate/state/qbank/fact_check/bloom/kaoyan/render）**零依赖**；可选增强为 PyYAML / jsonschema / jieba（完整清单见随仓库分发的 `requirements-optional.txt`），**全部缺失也能完整跑通**。

**阈值调参**：所有可调阈值（选项长度上限、Bloom 偏差上限、R8 豁免词表等）集中在 `pipeline.yaml` 的 `thresholds:` 段，由 `scripts/pipeline_config.py` 在运行时读取（缺失回退内置默认）。改配置即全局生效，**不需要改 Python 代码**。

## 2. 工作区初始化（首次使用）

推荐先用初始化脚本创建独立工作区：

```bash
python {SKILL}/scripts/init_workspace.py <工作区> --subject <科目>
```

想先用内置 3 题示例跑通校验/导出（不调用 LLM）：

```bash
python {SKILL}/scripts/init_workspace.py <工作区> --subject <科目> --example
python {SKILL}/scripts/doctor.py --workspace <工作区>
```

`init_workspace.py` 只创建工作区目录、`workflow_state.json` 和输入素材说明，不会修改 skill 包本身。`--example` 额外把 `assets/example_workspace/` 复制到 `输入素材/<科目>/`（未给 `--subject` 时用 `示例科目`），登记 `batch001` 并生成 `示例运行说明.md`。

**输入素材命名约定**：

| 文件 | 建议命名 | 说明 |
|---|---|---|
| 教师重点 | `输入素材/<科目>/<科目>_教师重点_<学校或日期>.md` | 覆盖门禁按实际文件名读取，脚本不会展开 `*` 通配符 |
| 教材/笔记 | `输入素材/<科目>/教材摘录_<章节>.md` | 任意文件名均可 |
| 课程安排 | `输入素材/<科目>/课程安排.md` | 可选 |

把**你自己学校的考试重点**放入 `输入素材/<科目>/`；更换学校时只需更换输入重点，题库和资料生成管线不需要改动。

用户首次使用时，工作区目录包括：

```
输入素材/{科目}/      # 用户放入教材/笔记/重点（唯一人工输入）
中间产物/{batchID}/   # MedGen 题库 JSON + 备考资料
质检报告/{batchID}/   # MedQC 质检报告
最终产物/{batchID}/   # MedFix 修复版 + 追溯日志
复习资料/{科目}教学计划版/  # MedReview 主复习资料
GoldenSet/           # 金标准（仅用户手动维护，Agent 禁写）
archive/             # 签收归档
```

初始化状态由 `init_workspace.py` 自动完成；需要复核时运行 `python {SKILL}/scripts/doctor.py --workspace <工作区>`。

## 2.1 首次使用：Agent 必须执行的 5 步

当用户第一次在本工作区使用本技能，或用户表达“下载/装好后怎么开始”时，Agent 必须按顺序执行，**不得直接进入 MedGen**：

1. **环境自检**：运行 `python {SKILL}/scripts/doctor.py --workspace <工作区>`。有 `[ERROR]` 先解决；`[WARN]` 向用户说明（尤其是“无金标准”）。
2. **确认输入**：询问科目、教师重点文件、教材/笔记、目标题数。用户没有资料时，先问“是否用内置示例跑通流程”；不要替用户编造资料。
3. **初始化**：`python {SKILL}/scripts/init_workspace.py <工作区> --subject <科目>`；要示例加 `--example`。已初始化的工作区不要重复覆盖，先跑 doctor。
4. **确认金标准模式**：`GoldenSet/structured/` 有 JSON → 正常配额；没有 → 明确告知用户本批次将使用 `--golden-absent` 降级，**没有金标准兜底**，答案正确性依赖 MedQC + 人工签收。
5. **回显并登记批次**：回显科目/目标题数/模块划分/Bloom 目标与金标准模式，用户确认后按 §4 登记批次；未确认前不生成题目。

> 只安装 `skills/medagentwork/` 时，仓库根目录的 `README.md` / `requirements-optional.txt` 可能不在安装目录；本文件 §2、§2.1、§5 已包含首次使用所需的全部命令。

## 3. 管线总览

```
启动(登记批次) → MedGen 出题 → GATE-A2 → MedQC 质检 → GATE-A3
→ MedFix 修复 → GATE-A4 → MedReview 成册 → GATE-A5
→ 终审门禁 → 用户签收(APPROVED) → 归档
```

- 门禁 BLOCKED → **halt** → 回退对应角色修复 → 重跑门禁（不可跳过）
- 每个阶段的完整角色手册在 `references/`，**进入该阶段前必读对应手册**：
  - `references/runbook.md` — 批次生命周期/门禁命令/目录规范/故障处置（编排必读）
  - `references/medmaster.md` — 编排规则与调用指令模板
  - `references/medgen.md` / `medqc.md` / `medfix.md` / `medreview.md` — 各角色执行规则
  - `references/hard-constraints.md` — HC/D/R 硬约束全集（出题质检的规则底座）
  - `references/quality-gate.md` — **HC-25 全流程质量基准与 R0–R4 阶段门禁**（profile/阈值/豁免规则）
  - `references/review-detail.md` — **HC-26 复习资料详细度契约**（九槽位/八块/阈值/门禁）
  - `references/review-visual-spec.md` — **复习资料视觉/可读性规范（TKC 可读性增强版，2026-12-24 定版）**（Obsidian 白底单栏、固定语义色、正文粗体预算、一句话结论、段落拆分、表格/Callout、打印、V1–V14 + V19）
  - `references/concept-layer.md` — **HC-27 概念标注与概念层**（节点/三类边/C1–C8/概念卡）
  - `references/prompts/` — 五个角色的完整提示词（出题/质检的深度规范）

## 3.1 门禁不可跳过：回执链 + 单一执行入口（v2.5.0 起 · 任何宿主通用）

> 触发问题：「换一个 agent 软件 / 模型，它不按 SKILL 里写的命令跑，直接写交付物怎么办？」
> 结论：**提示词不是约束**。所以 v2.5.0 把「门禁执行」做成了交付物自己的属性：

| 层 | 机制 | 落点 |
|---|---|---|
| ① 单一执行入口 | `a2/a3/a4/lv/a5` 只通过 `gate_run.py` 跑；它先验上游回执、再跑门禁、PASS 才写回执 | `scripts/gate_run.py` |
| ② 回执链 | 「产物字节 sha256 + 门禁执行摘要」按 `chain_prev` 链式绑定；删/改/插一条都会断链 | `最终产物/{batch}/_gate_ledger.json` |
| ③ 交付口硬闸 | `qbank.py export-md` 往 `最终产物/{batch}/` 写交付 MD 前，验 A2/A3/A4（schema 2.0+ 批次含 lv）回执与阶段顺序；缺回执 / 字节不符 → exit 1 | `scripts/qbank.py` |
| ④ 交付 MD 字节绑定 | 导出成功后追加 `export` 回执，绑定 MD 字节；导出后手改 MD → 审计 FAIL | `scripts/qbank.py` + `gate_ledger.py` |
| ⑤ 事后审计 | 扫 `最终产物/` 下全部批次：产物在回执不在 / 断链 / 产物被改 / 签收缺阶段 → FAIL | `scripts/gate_audit.py` |

```bash
cd <工作区>
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage a2      # GATE-A2（出题后）
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage a3      # GATE-A3（质检后）
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage a4      # GATE-A4（修复后）
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage lv      # HC-24（schema 2.0+ 批次）
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage a5      # GATE-A5（纯复习资料批次 a2–a4 自动跳过）
python {SKILL}/scripts/gate_audit.py --all                           # 审计全工作区
```

- **`gate_run.py` 是唯一执行面**；`runbook.md` 第 3 节列出的 `validate_options/gate_check/check_*` 命令是它的内部实现（仅人工排障时直接跑，直接跑**不写回执**、交付口会拒收）。
- **终审 `final` 不在回执链内**：`gate_check.py --stage final` 读的是 `workflow_state` 自述字段（`final_review.json_valid` 等），本 skill 流程不机械产生这些字段；把它做成回执前置会让诚实用户死锁。它仍是可手动跑的质量汇总门禁。
- **阶段适用性由产物机械判定**（与 `gate_check.infer_product_types` 同源）：纯题库批次跳过 `a5`；纯复习资料批次跳过 `a2/a3/a4/lv`；`lv` 仅 schema 2.0+ 生效；无教师重点输入的子门禁记 `SKIPPED`（审计记 WARN）。
- `--dry-run` / `--no-stamp` 只跑门禁不写回执，用于调试；这种产物**无法交付**（交付口会拒绝）。注意：`gate_run` 会按磁盘产物同步 `workflow_state` 的步骤簿记（`gate_check` 的 A3/A4 依赖 `steps.AGENT3/AGENT4`），dry-run 也会做这步簿记，但**不写回执、不改门禁结论**。
- **边界（诚实声明）**：本地无法 100% 阻止伪造/绕开（有 shell 的 agent 能自己 append 回执、也能绕开 `export-md` 直接写文件）。这套机制保证的是**跳过必留痕（缺回执/断链/字节不符）+ 走 `export-md` 的交付必拒收 + 审计可复核**；直接写文件只能被 `gate_audit` 事后发现。且**不依赖宿主 hook**——换 Claude Code / Codex / Cursor / WorkBuddy / Trae 都成立，因为闸门在 Python 脚本里，不在提示词里。

## 4. 批次生命周期（编排流程）

1. **启动**：用户说「开始新批次：{科目}+{章节}」→ 回显意图（科目/目标题数/模块划分/Bloom 目标）→ 用户确认 → 在 `workflow_state.json` 登记批次（批次号 `batch{NNN}`；`s, _ = ws.load_state(); b, _ = ws.ensure_batch(s, 'batch001'); b.update(subject=...); ws.save_state(s)`）
2. **MedGen**（读 `references/medgen.md` + `references/prompts/MedGen_current_prompt.md`）：读 `输入素材/{科目}/`，生成题库 JSON 写入 `中间产物/{batchID}/ALL_questions.json`（纯 JSON 数组），生成中每 50 题跑 Bloom 采样（HC-15）
3. **GATE-A2**（不可跳过）：`gate_run.py --stage a2`（内部跑 `validate_options`，FAIL==0 才放行并写回执）；FAIL>0 → 打回 MedGen 修正
4. **MedQC**（读 `references/medqc.md` + 对应 prompt）：按 D1-D21 维度质检，报告写入 `质检报告/{batchID}/A3_质检报告.json`
5. **GATE-A3**：`gate_run.py --stage a3`（D20≠0 且 Bloom 偏差≤15%；PASS 写回执）
6. **MedFix**（读 `references/medfix.md`）：按质检报告逐项修复，输出到 `最终产物/{batchID}/`（含追溯日志 `source_file_synced: true`）
7. **GATE-A4 + MD 导出**：先 `gate_run.py --stage a4`（复检 FAIL==0 并写回执；schema 2.0+ 批次再跑 `--stage lv`），再运行 `qbank.py export-md` 生成 `ALL_questions_FIXED.md`（最终交付格式）——**交付口会验 A4 回执，无回执/产物被改过直接拒绝**
8. **MedReview**（读 `references/medreview.md`；**有教师重点时先读 `references/tkc-v1.md`**；所有主复习资料按 `references/review-visual-spec.md` 的 **TKC 可读性增强版（2026-12-24 定版）**）：生成复习资料。**有教师重点/复习大纲输入 → TKC v1.0 可读性增强版强制**：教材浓缩型结构 + 一句话结论 + 逐条原文锚点 + 正文语义粗体/固定语义色 + 长段拆分/列表化 + 主动回忆，输出到 `Obsidian产物/教师重点浓缩版/{科目}_教师重点浓缩版_主复习资料.md`（工程副本到 `复习资料/{科目}教师重点版/`）；无教师重点 → 教材浓缩型分层复习手册到 `复习资料/{科目}教学计划版/`，同样执行可读性增强呈现标准。两种情况都要在交付前产出 `中间产物/{batchID}/{科目}_教师重点覆盖矩阵.md`（未覆盖/部分覆盖行数=0）并自跑 `check_keypoint_coverage.py`；**再自跑 `check_review_detail.py`（有教师重点时 `--mode condensed --profile release_teacher_keypoint_condensed`，不查九槽位）**——卡片达标率、模块八件套、模板复读比例任一 FAIL 即返工；**并自跑 `check_review_visual.py`（视觉/排版门禁）**——三色覆盖、Callout 密度、视觉呼吸、展开区、表格、导出兼容任一 FAIL 即返工；再按 `review-visual-spec.md` §6.2 做 V19 可读性抽检（一句话结论 100%、无文字墙、长段拆分、语义色正确）；交付物必须是**合并后的单一 MD**（分片只留 `中间产物/`）；**最后用 `gate_run.py --batch {batchID} --stage a5 --subject {科目}` 跑门禁并写 a5 回执**（唯一执行面；`a5` 会复跑上述复习资料门禁并把 MD 字节绑进回执）
9. **终审**：`gate_check.py --batch {batchID} --stage final`（质量汇总门禁，**不在回执链内**：其检查读 `workflow_state` 自述字段，本 skill 流程不机械产生，故不作交付前置；可手动跑并按其提示补状态）→ **有教师重点输入时加跑 `check_keypoint_coverage.py`（HC-20，已并入 `--stage a5`）** → **题库/押题卷批次加跑 `check_source_concepts.py`（HC-27 概念标注，schema 2.1）**；有 KC 注册表时加跑 `check_concept_graph.py`（概念图 C1–C8）→ 用户审查 → 签收置 APPROVED → 用户手动把金标准题移入 `GoldenSet/`（仅用户操作）

### 4.1 阶段门禁与质量基准（HC-25）

新批次/新版本按 **R0 需求评审 → R1 开发实现 → R2 测试验证 → R3 发布上线 → R4 运行复盘** 推进，每阶段必须有显式结论（PASS / WARN / BLOCKED / SKIPPED，**SKIPPED ≠ PASS**），报告落 `reports/gate/`。阈值唯一来源 `{SKILL}/scripts/quality_policy.json`；完整规范见 `references/quality-gate.md`。

| 阶段 | 本 skill 可跑的门禁 |
|---|---|
| R1 | `contract_check.py`、`ingest.py`（契约可解析） |
| R2 | `validate_options.py`、`gate_check.py`、`bloom_sampler.py`、`check_learning_value.py`、`check_source_concepts.py`、`check_concept_graph.py`、`check_review_detail.py`、`check_review_visual.py`、`spaced_schedule.py` |
| R3 | `verify_produce_rules.py`、`check_keypoint_coverage.py`、`check_review_detail.py --profile release_*`、`check_review_visual.py --profile release_*` |
| R4 | 学习结果回收与复盘记录（人工） |

只允许 WARN 豁免；同一问题连续两版 WARN 自动升级 BLOCKED；R3 `enforce` BLOCKED 禁止交付。

## 5. 门禁命令速查

```bash
cd <工作区>

# ── 阶段门禁：唯一执行入口（v2.5.0 防跳过；先验上游回执、PASS 写回执）──
python {SKILL}/scripts/gate_run.py --batch {batchID} --stage <a2|a3|a4|lv|a5>
python {SKILL}/scripts/gate_audit.py --all                     # 全工作区回执审计
python {SKILL}/scripts/gate_ledger.py show --batch {batchID}   # 查看该批次回执链
# 终审（质量汇总，不写回执；不作为交付前置）：python {SKILL}/scripts/gate_check.py --batch {batchID} --stage final

# 首次使用/环境自检（Python 版本、工作区、输入素材、GoldenSet、可选依赖）
python {SKILL}/scripts/doctor.py --workspace <工作区>

# 以下为 gate_run 的内部实现（人工排障时才直接跑；直跑不写回执，交付口会拒收）
# 产出门禁（每个题库文件，MedGen 交付前自检 + GATE-A2）
python {SKILL}/scripts/validate_options.py --batch {batchID} --mode full   # FAIL==0 才放行；仅 WARN 退出 0（不阻断）；文件/数据错误退出 2

# 阶段门禁（分发版 R0–R4；报告写入当前工作区 reports/gate/）
python {SKILL}/scripts/quality_gate.py --stage r0 --batch {batchID} --profile pilot --mode advisory
python {SKILL}/scripts/quality_gate.py --stage r2 --batch {batchID} --profile pilot --mode advisory
python {SKILL}/scripts/quality_gate.py --stage r3 --batch {batchID} --profile release_teacher_keypoint --mode enforce
python {SKILL}/scripts/quality_gate.py --stage r4 --batch {batchID} --profile release_teacher_keypoint --mode advisory

# 旧版批次门禁（题库阶段转换）
python {SKILL}/scripts/gate_check.py --batch {batchID} --stage agent3_done   # GATE-A3
python {SKILL}/scripts/gate_check.py --batch {batchID} --stage agent4_done   # GATE-A4
python {SKILL}/scripts/gate_check.py --batch {batchID} --stage final         # 终审
python {SKILL}/scripts/gate_check.py --batch {batchID} --stage auto          # 自动检测当前阶段
python {SKILL}/scripts/gate_check.py --batch {batchID} --clear-halt          # 修复后清除 HALT

# Bloom 认知分层采样（目标 记忆30/理解40/应用25/分析5，偏差>15% 阻断）
python {SKILL}/scripts/bloom_sampler.py --batch {batchID} --threshold 15

# 事实校验（GATE-A2 前执行）
python {SKILL}/scripts/fact_check.py golden --file 中间产物/{batchID}/ALL_questions.json   # 金标准冲突检测
python {SKILL}/scripts/fact_check.py pages --file 中间产物/{batchID}/ALL_questions.json --subject {code}  # 页码锚点（无索引自动跳过）

# 金标准配额（真题占比，HC-18）
python {SKILL}/scripts/kaoyan_picker.py pick --subject {科目} --keywords "..." --target {题数×0.2} --out 中间产物/{batchID}/kaoyan_candidates.json
python {SKILL}/scripts/kaoyan_picker.py check --file 最终产物/{batchID}/ALL_questions_FIXED.json   # 占比≥15% 通过
# 确无金标准时（降级模式，会在报告中留痕 degraded=true）：
python {SKILL}/scripts/kaoyan_picker.py check --file 最终产物/{batchID}/ALL_questions_FIXED.json --golden-absent

# 教师重点原文锚定（HC-20 / D0 · 有教师重点或复习大纲输入的批次，门禁A5 与终审前各跑一次）
# --keypoints 按实际文件名传入，脚本不展开 * 通配符
python {SKILL}/scripts/check_keypoint_coverage.py --keypoints "输入素材/{科目}/{科目}_教师重点_<学校或日期>.md" --md "复习资料/{科目}教学计划版/{科目}_主复习资料.md"   # 数值/时间窗类硬事实缺失或重点条目缺落点 → exit 1（返工）；无教师重点输入 → SKIPPED（退出码 2，不视为通过）

# 复习资料详细度（HC-26 · 正式交付必须 PASS；模块版用 --mode module，课程安排版用 --mode course_schedule）
python {SKILL}/scripts/check_review_detail.py --md 复习资料/{科目}教师重点版/{科目}教师重点版_主复习资料.md --mode auto --profile release_teacher_keypoint --json-out reports/validate/review_detail_{科目}.json --md-out reports/validate/review_detail_{科目}.md

# 复习资料视觉/排版（视觉规范见 references/review-visual-spec.md；正式交付必须 PASS）
python {SKILL}/scripts/check_review_visual.py --md 复习资料/{科目}教师重点版/{科目}教师重点版_主复习资料.md --profile release_teacher_keypoint --json-out reports/validate/review_visual_{科目}.json --md-out reports/validate/review_visual_{科目}.md

# 题目学习价值层（HC-24 · schema_version=2.0 批次）
python {SKILL}/scripts/check_learning_value.py --file 最终产物/{batchID}/ALL_questions_FIXED.json   # FAIL>0 不得交付

# 生成期概念标注（HC-27 · schema_version=2.1 批次；旧批次返回 SKIP）
python {SKILL}/scripts/check_source_concepts.py --file 最终产物/{batchID}/ALL_questions_FIXED.json --batch {batchID}

# 概念层（需 KC 注册表；建图 → 标注 → 门禁 → 概念卡）
python {SKILL}/scripts/build_concept_graph.py --out question_bank/concept_graph.json
python {SKILL}/scripts/label_concepts.py --subject {科目}
python {SKILL}/scripts/check_concept_graph.py --subject {科目}          # C1–C8；--strict 让 WARN 也非零退出
python {SKILL}/scripts/build_concept_cards.py --subject {学科全称}

# 质量基准（HC-25 阈值单一事实来源）
python {SKILL}/scripts/quality_policy.py --show release_teacher_keypoint
python {SKILL}/scripts/quality_policy.py --validate

# MD 导出（最终交付格式）
python {SKILL}/scripts/qbank.py export-md --file 最终产物/{batchID}/ALL_questions_FIXED.json --out 最终产物/{batchID}/ALL_questions_FIXED.md --title "{科目}·{模块}（{batchID}）"

# HTML 渲染（可选交付）
python {SKILL}/scripts/render_qbank_html.py --input 题库.json --output 题库.html --title "..."
# 复习资料不再产出 HTML（TKC v1.0 可读性增强版 / 2026-12-24 起只交付 MD）

# 状态与契约
python {SKILL}/scripts/workflow_state.py --show {batchID}
python {SKILL}/scripts/contract_check.py --batch {batchID}   # 产物 vs schemas 契约
```

门禁报告输出在 `reports/validate/` 与 `reports/gate/`。

> **GATE-A3 的两条 Bloom 检查**：① 自述偏差 ≤ `bloom_deviation_max`（默认 15%）；
> ② **独立重算交叉验证** —— 门禁会用题库 JSON 重算 Bloom 分布，与质检报告自述值比对，
> 偏差 > `bloom_recompute_tolerance`（默认 5%）即 BLOCKED（评审 §七.14 加固）。
> 子门禁 ID 为 `GATE-A3-BLOOM` 与 `GATE-A3-BLOOM-RECOMPUTE`。

## 6. 交付格式契约（HC-18）

| 产物 | 交付格式 | 说明 |
|---|---|---|
| 题库 | **JSON（机器可读源）+ MD（用户可读交付）** | MD 由 `qbank.py export-md` 生成，✅ 答案标记/解析/页码 |
| 复习资料 | **仅 MD**（有教师重点时走 TKC v1.0 可读性增强版：`Obsidian产物/教师重点浓缩版/`） | HTML 交付已下线；Obsidian 白底单栏原生 Markdown 子集，禁 Mermaid（用 ASCII 图）；PDF 人工导出 |
| 押题卷 | **MD**（`押题卷_{科目}_{N}题.md`；题型归一为 单选题/多选题/判断题） | HTML 交付已下线（`assets/quiz_template.html` 仅历史遗留）；PDF 一律人工上传 |

- 交付前必须过 `verify_produce_rules.py`（FAIL==0）；PDF 一律人工上传，管线/脚本禁止生成
- 押题卷 MD 题目标题只允许 `### N. [单选题｜多选题｜判断题｜Bloom] qid` 形态，且必须含 `**答案：X**` 行

- 复习资料 MD 附录必含：教材页码索引（真实页码禁占位）、术语同意异名对照表
- 复习资料 MD 仅用：h1-h6/表格/粗斜体/代码块/Obsidian Callout/`#### 🔬 展开`/列表/hr；加粗用 `<b>`（可带语义类 `term` / `num` / `lbl`）；**禁用 `<details>/<summary>`**；每个考点开头一句话结论，正文按可读性增强版标粗/标色、拆长段、圆圈序号列表化
- 视觉/可读性口径（Obsidian 白底单栏、固定语义色、粗体预算、字体、表格/Callout、打印、V19）以 `references/review-visual-spec.md`（TKC 可读性增强版，2026-12-24）为准

### 6.1 金标准（GoldenSet）冷启动与降级模式

HC-18 要求每批**至少 15%–20% 为金标准引用题**（`kaoyan_picker.py check` 判定），而 `GoldenSet/` 只允许用户手动维护。**没有自备真题的用户会卡在第一条 HC-18 门禁上**——这是本 skill 已知的最高门槛，因此显式定义降级路径：

| 情形 | 处理 |
|---|---|
| **有金标准**（推荐） | 把真题/权威题库放入 `GoldenSet/`；`kaoyan_picker.py pick` 按 20% 配额选题，`fact_check.py golden` 100% 比对答案 |
| **无金标准 · 首批** | 走**降级模式**：跳过 `kaoyan_picker pick`，并在 `kaoyan_picker check` 时**显式加 `--golden-absent`**。该模式会在报告里留痕 `degraded: true` + `golden_status: "absent(降级)"`，并打印醒目警告。**不加该参数时默认仍 fail-closed（占比不足即 FAIL）** —— 降级必须由操作者主动声明，不会悄悄放行。降级批次**没有金标准兜底**，答案正确性完全依赖 MedQC + 人工签收 |
| **无金标准 · 后续批次** | 建议先把已签收的高质量题（或公开指南衍生的自测题）**人工**移入 `GoldenSet/`，再开启金标准机制。可从 `assets/golden_set_template.json` 起步 |

**最小可用金标准模板**：见 `assets/golden_set_template.json`（10–20 题即可生效）。字段与 `kaoyan_picker.py --upper/--lower` 期望的输入一致：`gs_id` / `year` / `question_no` / `type` / `stem` / `options` / `answer` / `explanation` / `subject` / `source_file`。默认路径约定为 `GoldenSet/structured/GS_上册_*.json`（题干）+ `GoldenSet/structured/GS_下册_*.json`（答案解析）。

> 降级模式是**有意识的取舍**，不是"门禁失效"：它明确告诉你"这批没有金标准兜底"，而不是悄悄放行。

## 7. 关键设计（为什么这样做）

- **门禁即防线**：LLM 自检不可信，一切质量判定交给确定性脚本（5 起管线绕过教训的结论）
- **教训入库**：`regression_db.json`（回归漏洞库）+ `references/hard-constraints.md`（HC-0~HC-27 硬约束）——每次事故都沉淀为可机械执行的规则
- **原文锚定优于概括（HC-20）**：教师重点/复习大纲原文是权威范围契约（优先级高于上游备考资料），条目数值/时间窗/界值/并列与禁止结构须以原文字面落在 `📌 重点原文（第X条）：` 落点行内，并由 `check_keypoint_coverage.py` 机械化核验——堵住"概括那一步丢信息"这一根因
- **详细度不是字数（HC-26）**：单靠"写长"会得到又长又空的资料。把"读者能否独立完成临床推理"拆成九个固定槽位 + 模块八块，用 `check_review_detail.py` 量化"槽位完整 / 信息单元密度 / 自测可检索"，从根上替换"字数=质量"的直觉
- **多标签必须是生成期属性（HC-27）**：事后从解析文本推断第二概念，在"一题一锚点"题库上封顶约 5%——要提升只能改出题契约（`concepts[]`），不能事后造边。概念层每条边都要带 evidence，**宁可图稀疏，不可图失信**
- **Bloom 配额**：认知分层目标 30/40/25/5，实时采样防「记忆层超标」
- **结构模板优于字数约束**：选项长度靠「每题选项共享相同语法结构」而非 min/max 字数（3 次振荡教训）
- **NBME 反套路**：R10 词重复线索 / R11 收敛策略 / R2 长度比等机械化检测，防 LLM 出题的隐性泄题
- **补丁溯源**：修复聚合文件必须同步源文件（HC-13），追溯日志 `source_file_synced` 强制
- **配置即事实来源**：所有阈值集中在 `pipeline.yaml` 的 `thresholds:` 段，由 `scripts/pipeline_config.py` 运行时读取（零依赖，缺失回退默认）——改配置即全局生效，不再有"声明与实现双轨"
- **Bloom 独立重算**：门禁不采信质检报告的 LLM 自述分布，而是从题库 JSON 重算并交叉验证（偏差 > 5% 即 BLOCKED）——把 Bloom 门禁从"读 LLM 自述"升级为"确定性重算"
- **规则命中有测试**：冒烟测试不仅验"脚本可执行"，还断言 R1–R13/JS1 每条规则**真的被触发**（防止 R1 那类死代码再次溜过）
- **门禁不可跳过（v2.5.0）**：门禁统一走 `gate_run.py`，PASS 写「产物字节 + 门禁执行」回执链；交付口验 A2/A3/A4 回执、导出后把交付 MD 字节也追加进回执，`gate_audit.py` 事后审计。闸门在 Python 脚本里而不是提示词里（终审 `final` 读自述状态，不纳入回执链）；换宿主软件也绕不过 `export-md` 这条交付口（详见 §3.1）

## 7.1 门禁保证什么、不保证什么（边界声明，必读）

**这是本 skill 最容易被高估的一处**：过了门禁 ≠ 题目在临床上正确。请严格区分两层质量。

| | 门禁（确定性脚本） | MedQC（LLM）+ 人工签收 |
|---|---|---|
| **保证** | ✅ 形式合规：长度/单位/重复词/分布/JSON 结构/文件存在性/契约字段 | ✅ 语义质量：答案在临床上对不对、解析是否自洽 |
| **不保证** | ❌ 不判断临床正确性、不判断解析是否成立、不判断题目是否有教学价值 | ❌ 不保证机械规则全过（仍需跑门禁） |
| **证据来源** | 脚本重算题库数据（**确定性**） | 质检报告中的 LLM 自评（**自述数据**） |

具体说明：

- 门禁判定的是**形式质量**。R1–R13 检查的是选项长度、单位缺失、重复词、认知层级分布等**可机械判定**的特征，它无法判断"这道题选 A 对不对"。
- `GATE-A3` 的 **D20 分数**读自 `A3_质检报告.json`，仍属 LLM 自述；门禁只保证「字段存在且非 0」（fail-closed），不保证分数真实。
- `GATE-A3` 的 **Bloom 分布**已做加固（v2.1）：门禁会用题库 JSON **独立重算** Bloom 分布，与质检报告自述值交叉验证，偏差 > `bloom_recompute_tolerance`（默认 5%）即 BLOCKED。这条堵住了"LLM 填一个漂亮的分数"，但**只有 Bloom 这一维**做了重算。
- **答案正确性的最终责任人是你（人工签收）**。金标准比对（`fact_check.py golden`）只能覆盖有真题的那 20% 配额。

一句话：**门禁是"防呆"，不是"防错"。它挡得住格式崩坏与自述造假，挡不住内容本身是错的。**

## 7.2 跨宿主编排：交接包与能力等级（v2.6.0 起）

五个角色**不靠宿主的子代理能力接力**。阶段派活由 `scripts/host_handoff.py` 生成一份
`中间产物/{batch}/_handoff/{stage}.json`：包里只写「读什么 / 写什么 / 先验哪条回执 / 过哪道门禁 /
怎么算完成」，**不含任何宿主工具名**。哈希复用 `gate_ledger.file_sha256`，与回执链同源。

| 档 | 宿主 | 消费方式 |
|---|---|---|
| L2 | 可派生隔离子代理（DSH / WorkBuddy / Claude Code 等） | 读包 → 派子任务；`parallel_safe=true` 的阶段可并行 |
| L1 | 单会话 IDE Agent（Trae / Cursor 等） | 同会话按包顺序执行，每阶段重读 `_ctx.md`，按 `inputs[].read` 限定读入范围 |
| L0 | 无 Agent / 人工接力 | `host_handoff.py brief` 打印人读交接单 |

```bash
python {SKILL}/scripts/host_handoff.py build --batch batchNNN --stage a3
python {SKILL}/scripts/host_handoff.py brief --batch batchNNN --stage a3
```

三条纪律：① 包里不写工具名；② `write_scope=question_bank`（`parallel_safe=false`）**任何宿主都不许并发写**；
③ `inputs_fingerprint` 与当前产物不符即包过期，重跑 `build` 再用。完整规范见
`references/host-portability.md`。

## 8. 与原版的差异（缩减说明）

| 原版特性 | skill 版处理 |
|---|---|
| RAG 知识库检索（向量+重排序） | 缩减：直接读 `输入素材/` 文件；如需检索增强由宿主 agent 自行接入 |
| 考研真题库内容 | 机制保留（`kaoyan_picker.py`，支持 `--upper/--lower` 自定义金标准），真题数据用户自备（版权） |
| Cloudflare 站点部署 / 访问计数 | 不含（线上站与本地管线无关） |
| MedKit 桌面生成器 | 不含（独立仓库） |
| 原版 DSH subagent 编排 | **v2.6.0 已宿主无关**：由 `host_handoff.py` 的交接包驱动，L2 派生子任务 / L1 单会话顺序 / L0 人工接力，三档消费同一份包（见 §7.2） |
| 跨工作区运维（maintenance/healthcheck） | 不含（原项目专属运维） |
| 组卷器（paper_builder.py）与难度校准数据 | 不含（依赖用户自备真题；`pipeline.yaml` 中仅留设计说明） |
| `pipeline.yaml` 中的 RAG / 运维脚本声明 | 已清理（v2.1）：移除未分发的 `chunk_size/top_n/hybrid_search` 与 `runbook.patterns` 脚本引用，改为只声明真实存在的能力 |
| 站点发布与最新性校验（HC-21） | **不含**：无部署脚本、无 `check_site_freshness.py`。规则以"三道闸 + 文案与数据同源"形式写在 `references/hard-constraints.md`，供自建发布通道时执行 |
| 真题语料工程与双族配额（HC-22 / HC-23） | **规则保留，工具与语料不含**：`real_question_cli.py` 与 OCR/解析流水线依赖用户自备真题扫描册；无真题时走 HC-18 降级（`--golden-absent`）并在报告留痕 |
| R0–R4 编排器 `quality_gate.py` | 分发版已包含，按 `references/quality-gate.md` 运行；仅检查 skill 包实际提供的门禁，不依赖原项目的站点、插图和研究脚本 |

## Boundaries

- ❌ 不提供医疗诊断 — 仅基于已发表文献出题/质检
- ❌ 不编造研究结果 — 没有就说"未检索到"
- ❌ 不修改 GoldenSet — 金标准由用户手动维护
- ❌ 不跳过门禁 — 阶段转换（a2/a3/a4/lv/a5）必须走 `gate_run.py` 并留下回执；无回执/回执失效的产物经 `export-md` 交付会被拒收
- ❌ 不手改 workflow_state.json — 走 `workflow_state.py`（HC-17）
- ✅ 可以：出题、质检、修复、追溯、成册、统计
