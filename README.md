# MedAgentWork Skill — 医学题库生产管线

把教材/笔记变成高质量题库与复习手册的 **AI Agent 技能**：五角色工作流（编排 → 出题 → 质检 → 修复 → 成册），每个阶段转换由确定性 Python 门禁强制校验，并按 HC-25 的 R0–R4 阶段质量基准推进；配 Bloom 认知分层配额、金标准比对、NBME 反套路检测与回归教训库。

**核心管线零第三方依赖（纯 Python 标准库），装好即用。**

由 [MedAgentWork](https://med-review-site.pages.dev) 项目转化而来，保留了原版全部方法论资产：HC-0~HC-27 硬约束（每条背后是一次真实事故）、D1-D21 质检维度、R1–R13 + B1/JS1/S3 校验引擎与 R14–R19 学习价值检查、五个角色的完整提示词。

> **需要插图阶段（图谱复用 / AI 底图 / 程序化中文标注 / WebP 压缩）？**
> 插图管线自 **v2.2 起整体移除**。如需完整插图能力（三通道路由、`annotate_image` 标注、
> `check_inline_images` 门禁），请改用 [v2.1](https://github.com/2710074390-cyber/medagentwork-skill/releases/tag/v2.1)
> —— 插图功能的**最终维护版本**；无需插图则直接使用本版（更精简）。

## 这是什么（定位）

**一句话定位**：这不是一个"医学问答工具"，而是一条**医学题库生产的工业流水线**——用 CI/CD 的工程范式（Pipeline as Code + Quality Gate）治理 LLM 出题的不确定性。

```
教材/笔记 → 登记批次 → MedGen 出题 → [GATE-A2] → MedQC 质检 → [GATE-A3]
        → MedFix 修复 → [GATE-A4] → MedReview 成册 → [GATE-A5]
        → 终审门禁 → 用户签收 → 归档
```

阶段推进同时遵循 HC-25 的 **R0 需求评审 → R1 开发实现 → R2 测试验证 → R3 发布上线 → R4 运行复盘** 质量基准。

**核心主张：LLM 自检不可信，一切质量判定交给确定性脚本。** 五个角色接力，每次阶段转换必须通过 Python 门禁；门禁 `BLOCKED` 即 halt 并回退对应角色，不可跳过（Orchestrator-as-Enforcer，HC-12）。

**它是什么**

- 一条**带质量闸门的批量内容生产线**：输入教材/笔记，输出可交付的题库（JSON + MD）与分层复习手册
- 一套**可审计的工程范式**：约束可追溯（每条硬约束绑定一次真实事故批次）、产物有 JSON Schema 契约、状态单一入口原子写
- 一份**"LLM + 确定性门禁"的参考实现**——这部分价值可能高于其医学用途本身

**它不是什么**

- ❌ 不是单题问答 / 临时查资料工具（流水线开销远大于收益）
- ❌ 不提供医疗诊断建议
- ❌ 不含任何真题、教材等版权数据（由你自备）
- ❌ **不保证题目在临床上正确**（详见下文「局限性」与「门禁保证什么、不保证什么」）

## 适用场景

### 适配良好

| 场景 | 为什么适合 |
|---|---|
| 医学生 / 规培生的**系统化复习资料生产** | 教材 → 分层手册 + 配套题库，一条链路走完 |
| 教研团队的**批量题库建设** | 需要"可追溯、可复现、可审计"时，门禁 + 追溯日志正好对上 |
| 作为**"LLM + 确定性门禁"工程范式的参考实现** | 约束来源可追溯、fail-closed 设计、教训入库机制，可直接借鉴到其他领域 |
| **有自备真题 / 权威题库（GoldenSet）**的用户 | 金标准机制（目标 20%、合格带 15%–25% 的配额 + 引用题答案 100% 比对）才能真正发挥价值 |

### 不适配

| 场景 | 原因 |
|---|---|
| 单题问答、临时查资料 | 流水线开销远大于收益 |
| 需要医疗诊断建议 | `SKILL.md` 的 Boundaries 明确拒绝 |
| **无自有素材 / 金标准** | 本 skill 不含任何真题、教材；金标准只能走降级模式，**该批次无兜底** |

## 局限性（请先读）

按严重度排列。每条都对应代码或文档中的具体位置，不是泛泛而谈。

### 1. 门禁只保证形式质量，不保证临床正确性 ★ 最容易被高估

确定性门禁判定的是**形式质量**（长度、单位、重复词、认知分布、JSON 结构、文件存在性）；**语义质量**（答案在临床上对不对、解析是否自洽）依然依赖 MedQC 这个 LLM + 人工签收。

> **过了门禁 ≠ 题目正确。门禁是"防呆"，不是"防错"。**
> 它挡得住格式崩坏与自述造假，挡不住内容本身是错的。

### 2. GATE-A3 只有 Bloom 一维做了独立重算

`GATE-A3` 的 **D20 分数**读自 `A3_质检报告.json`，仍属 **LLM 自述** —— 门禁只保证「字段存在且非 0」（fail-closed），不保证分数真实。

自 v2.1 起已对 **Bloom 分布**加固（用题库 JSON 机械重算并与自述值交叉验证，偏差 > 5% 即 BLOCKED），但 GATE-A3 的其余维度仍未做独立重算，仍是"读 LLM 自述"。

### 3. 金标准是硬门槛；无金标准时该机制价值归零

`HC-18` 要求每批 **15%–25%（目标 20%）** 为金标准引用题，而 `GoldenSet/` 只允许用户手动维护。没有自备真题的用户只能走 `--golden-absent` 降级 —— **该批次失去金标准兜底，答案正确性完全依赖 MedQC + 人工签收**。

### 4. 不含任何版权数据

无真题、无教材。`kaoyan_picker`（金标准配额）**只有机制没有数据**。

### 5. 不提供 RAG 检索

原项目的知识库检索（向量 + 重排序）已剥离，改为直接读 `输入素材/` 文件。需要检索增强请由宿主 agent 自行接入。

### 6. 已知工程债

| 项 | 说明 |
|---|---|
| **巨型文件未拆分** | `scripts/render_review.py`、`scripts/gate_check.py` 尚未按职责拆分（评审 §七.8）。前置条件：先补渲染快照回归基线 |
| **提示词语境残留** | 五个角色提示词源自原项目；已清洗路径，但正文语境仍带原项目痕迹（如多 Agent 工作区假设） |
| **无原生并行编排** | 单会话顺序执行各阶段；宿主支持 subagent 时可自行并行化 |

### 7. 环境要求

- 需宿主支持 **Agent Skills（`SKILL.md`）规范**；已在 TRAE 与 Claude Code 验证
- **除 `init_workspace.py` 这类初始化脚本外，门禁/渲染脚本必须在工作区目录下运行**（脚本按 `cwd` 定位 `中间产物/`、`workflow_state.json`）
- 核心管线需 **Python 3.10+**；可选依赖见 `requirements-optional.txt`

## 门禁不可跳过（v2.5.0 防跳过层）

> 触发问题：「换一个 agent 软件 / 模型，它不按 SKILL 里写的命令跑，直接写交付物怎么办？」
> 原项目的答案是：**提示词不是约束**。所以 v2.5.0 把「门禁执行」做成了交付物自己的属性。

| 层 | 机制 | 落点 |
|---|---|---|
| ① 单一执行入口 | `a2/a3/a4/lv/a5` 只通过 `gate_run.py` 跑：先验上游回执 → 跑门禁 → **PASS 才写回执** | `scripts/gate_run.py` |
| ② 回执链 | 「产物字节 sha256 + 门禁执行摘要」按 `chain_prev` 链式绑定；删/改/插一条都会断链 | `最终产物/{batch}/_gate_ledger.json` |
| ③ 交付口硬闸 | `qbank.py export-md` 往 `最终产物/{batch}/` 写交付 MD 前，验 A2/A3/A4（schema 2.0+ 含 lv）回执与阶段顺序；缺回执 / 字节不符 → **exit 1** | `scripts/qbank.py` |
| ④ 交付 MD 绑定 | 导出成功后追加 `export` 回执绑定 MD 字节；导出后手改 MD → 审计 `ARTIFACT_MISMATCH` | `scripts/qbank.py` |
| ⑤ 事后审计 | 扫 `最终产物/` 下全部批次：产物在回执不在 / 断链 / 产物被改 / 签收缺阶段 / 批次号不合规 → FAIL | `scripts/gate_audit.py` |

```bash
cd <工作区>
python {SKILL}/scripts/gate_run.py --batch batch001 --stage a2   # 出题后
python {SKILL}/scripts/gate_run.py --batch batch001 --stage a3   # 质检后
python {SKILL}/scripts/gate_run.py --batch batch001 --stage a4   # 修复后（交付前）
python {SKILL}/scripts/gate_run.py --batch batch001 --stage lv   # schema 2.0+ 批次
python {SKILL}/scripts/gate_run.py --batch batch001 --stage a5   # 复习资料（纯题库批次自动跳过）
python {SKILL}/scripts/gate_audit.py --all                       # 回执审计
```

> **终审 `final` 不在回执链**：`gate_check.py --stage final` 读 `workflow_state` 自述字段，本 skill
> 流程不机械产生，做成回执前置会让诚实用户死锁；它仍可手动跑，属质量汇总而非交付闸门。

**为什么它能防住「别的软件跳过」**：闸门在 **Python 脚本**里，不在提示词里——不依赖任何宿主 hook、不依赖
宿主是否加载了 SKILL.md、也不依赖 agent 是否读了规则。agent 完全无视本文时，**走 `export-md` 这条交付路径**
的产物仍必须先过 A2/A3/A4 门禁；跳过门禁**拿不到交付 MD**，事后审计还能把「产物在、回执不在」判红。

**边界（诚实声明）**：本地无法 100% 阻止伪造/绕开——有 shell 的 agent 能自己 append 回执，也能**绕开
`export-md` 直接写文件**（这时只有 `gate_audit` 能事后发现）。这套机制保证的是**跳过必留痕（缺回执/断链/
字节不符）+ 走 `export-md` 的交付必拒收 + 审计可复核**，不是密码学防伪，也不是文件系统级围栏。

## 跨宿主编排（v2.6.0 宿主无关交接包）

> v2.5.0 解决了「换宿主会不会跳过门禁」，v2.6.0 解决「换宿主还能不能跑编排」。
> 门禁层本来就是纯 Python、与宿主无关；现在把**派活**也从提示词变成数据。

`scripts/host_handoff.py build` 生成 `中间产物/{batch}/_handoff/{stage}.json`：
`owner / role_skill / inputs[].path+sha256+read / outputs[] / preflight / gate / done / write_scope / parallel_safe`。
包里**不含任何宿主工具名**，哈希复用 `gate_ledger.file_sha256`（与回执链同一真相源），内容无时间戳、重复生成同一字节。

| 档 | 宿主 | 消费方式 |
|---|---|---|
| L2 | 可派生隔离子代理（DSH / WorkBuddy / Claude Code 等） | 派子任务，`parallel_safe=true` 的阶段可并行 |
| L1 | 单会话 IDE Agent（Trae / Cursor 等） | 同会话按序执行，每阶段重读 `_ctx.md`，按 `inputs[].read` 限读 |
| L0 | 无 Agent / 人工 | `brief` 打印人读交接单 |

```bash
python {SKILL}/scripts/host_handoff.py build --batch batchNNN --stage a3
python {SKILL}/scripts/host_handoff.py brief --batch batchNNN --stage a3
```

**三条纪律**：包里不写工具名；`write_scope=question_bank` 任何宿主不并发写；`inputs_fingerprint` 不符即包过期，重跑 `build`。
完整契约见 `skills/medagentwork/references/host-portability.md`。

## 安装

技能采用通用 Agent Skills 格式（SKILL.md + scripts/ + references/ + schemas/ + assets/ + pipeline.yaml），支持 40+ 兼容客户端。

**方式一：Claude Code 插件市场**（一行命令，自动获取更新）：

```bash
/plugin marketplace add 2710074390-cyber/medagentwork-skill
/plugin install medagentwork@medagentwork-skill
```

**方式二：Vercel Skills CLI**（从 GitHub 直接安装）：

```bash
npx skills add 2710074390-cyber/medagentwork-skill -g -y
```

**方式三：手动复制**（适用于所有 Agent Skills 兼容客户端）：

**TRAE**：把 `skills/medagentwork/` 整个目录复制到你的工作区技能目录：

```
<你的复习资料项目>/.trae/skills/medagentwork/
```

TRAE 也支持 **导入 .zip**（设置 → 技能与命令 → 创建 → 上传包含 `SKILL.md` 的 zip），
或启用 `.agents/skills/` 规范目录后自动发现。

**Claude Code**：复制到个人技能目录（全局可用）或项目技能目录：

```
~/.claude/skills/medagentwork/          # 全局
<你的复习资料项目>/.claude/skills/medagentwork/   # 单项目
```

**WorkBuddy**：复制到 `~/.workbuddy/skills/medagentwork/`（CodeBuddy 为 `~/.codebuddy/skills/`）。

**其他兼容环境**：任何支持 Agent Skills（SKILL.md）规范的宿主均可，将 `skills/medagentwork/` 放入对应技能目录即可。

**安装自检**（可选）：`python smoketest/run_smoketest.py` 会在临时工作区跑通「批次登记 → 坏题阻断 → 修复 → FAIL==0 放行 → MD 导出 → 规则命中断言 → 示例工作区引导 → 视觉门禁 → **真实 a2→a3→a4→export 防跳过链路**」全链路（66 项断言），用于确认脚本在你机器上可用。如果只安装了 `skills/medagentwork/`，改用 `python {SKILL}/scripts/doctor.py --workspace <工作区>`。

> 下文用 `{SKILL}` 表示技能安装目录（即包含 `SKILL.md` 的目录）。手动复制到 `.trae/skills/medagentwork/` 后，`{SKILL}` 就是该目录，不要再套一层 `skills/medagentwork`。

> **前置条件：数据需自备**
> 本 skill 只含**机制**不含**数据**（无真题、无教材）。金标准由你手动维护；无金标准时走显式降级模式（见「金标准」一节）。

## 快速开始

### 1. 初始化独立工作区

下载或安装 skill 后，先在一个**单独的工作区目录**运行：

```bash
python {SKILL}/scripts/init_workspace.py ./我的医学复习 --subject 内科学
```

想先用内置 3 题示例跑通校验/导出（不调用 LLM）：

```bash
python {SKILL}/scripts/init_workspace.py ./我的医学复习 --subject 内科学 --example
python {SKILL}/scripts/doctor.py --workspace ./我的医学复习
```

`doctor.py` 会检查 Python 版本、工作区结构、输入素材、GoldenSet 与可选依赖，并给出下一步提示。首次使用的完整 Agent 流程见 `SKILL.md` 的「§2.1 首次使用：Agent 必须执行的 5 步」。

如果只想初始化当前目录：

```bash
python {SKILL}/scripts/init_workspace.py --subject 内科学
```

### 2. 放入你自己学校的资料

把自己学校的教师重点、课程安排、教材摘录和有权使用的真题资料放进：

```text
我的医学复习/
└── 输入素材/
    └── 内科学/
        ├── 内科学_教师重点_本校.md
        ├── 课程安排.md
        └── 教材摘录_第1章.md
```

教师重点建议使用 `<科目>_教师重点_<学校或日期>.md` 命名。**门禁命令按实际文件名读取，脚本不会展开 `*` 通配符**；多份重点请先合并为一个文件，或分别传入。

**考试重点应使用你自己学校的版本。**学校不同，重点范围和命题习惯可能不同；不需要改 Python 脚本或重做管线，换输入素材后照常运行即可。

### 3. 让 Agent 开始批次

```text
加载 medagentwork 技能。使用输入素材/内科学/内科学_教师重点_本校.md 和教材摘录，开始新批次：内科学，目标 50 题。
```

也可以先用内置示例体验：`init_workspace.py --example` 已包含 3 道题，可直接跑 `validate_options.py` 与 `qbank.py export-md`；`examples/minimal/` 是同一份示例的只读镜像。

Agent 会按“编排 → 出题 → 质检 → 修复 → 成册”的五角色工作流执行，并在阶段门禁失败时停止返工。

## 依赖

| 组件 | 依赖 | 说明 |
|---|---|---|
| 核心管线（`scripts/` 下全部脚本：validate 引擎、gate_check、quality_gate、workflow_state、qbank、fact_check、bloom_sampler、kaoyan_picker、contract_check、pipeline_config、quality_policy、init_workspace、doctor，以及 `check_*` / `verify_*` / `build_*` / `render_*` 等门禁与辅助脚本） | **无**（纯标准库） | Python 3.10+ |
| schema 契约校验（`contract_check.py`） | jsonschema | 可选；缺失时 `contract_check.py` 无法完成校验并报错，`ingest.py` 自动跳过 |
| R10/R11 分词精度增强 | jieba | 可选，缺失时回退 n-gram 滑窗 |
| 完整 YAML 解析 | PyYAML | 可选，缺失时回退内置最小解析器 |

完整的可选依赖清单见 `requirements-optional.txt`：

```bash
pip install -r requirements-optional.txt
```

## 配置与阈值

阈值有两处单一事实来源：

- **题库出题/校验阈值**：`skills/medagentwork/pipeline.yaml` 的 `thresholds:` 段，由 `scripts/pipeline_config.py` 在**运行时**读取（零依赖；未安装 PyYAML 时用内置最小解析器；读取失败回退内置默认值）。
- **HC-25 的 R0–R4 阶段质量基准**：`scripts/quality_policy.json` 的 `profiles` 段（pilot / release_teacher_keypoint 等），由 `scripts/quality_policy.py` 与 `scripts/quality_gate.py` 读取。
- **复习资料视觉阈值**：同上文件的 `visual_*` 段（三色覆盖、Callout 密度/类型、展开区、表格、连续纯文本上限），由 `scripts/check_review_visual.py` 读取。

```yaml
thresholds:
  r2_ratio_fail: 2.0              # R2 长度比 FAIL 阈值
  r2_ratio_warn: 1.5              # R2 长度比 WARN 阈值
  option_length_max: 20           # R13 单选项字数上限
  option_avg_max: 18              # R13 选项平均字数上限
  bloom_deviation_max: 15         # Bloom 单层偏差上限(%)
  bloom_recompute_tolerance: 5    # Bloom 独立重算与自述值的允许偏差(%)
  r8_legit_terms_default: [...]   # R8 短选项豁免词表（按科目可叠加）
  r8_legit_terms_tcm: [...]
```

改配置即全局生效，**不需要改 Python 代码**。可用 `python {SKILL}/scripts/pipeline_config.py` 核对题库阈值，用 `python {SKILL}/scripts/quality_policy.py --show pilot` 核对阶段基准（`--validate` 校验策略文件完整性）。

## 门禁保证什么、不保证什么

**过了门禁 ≠ 题目在临床上正确。** 请区分两层质量：

| | 确定性门禁（脚本） | MedQC（LLM）+ 人工签收 |
|---|---|---|
| **保证** | 形式合规：长度/单位/重复词/认知分布/JSON 结构/契约字段 | 语义质量：答案临床上对不对、解析是否自洽 |
| **不保证** | ❌ 不判断临床正确性、不判断解析是否成立 | ❌ 不保证机械规则全过 |

- `GATE-A3` 的 **D20 分数**读自质检报告，属 LLM 自述 —— 门禁只保证「字段存在且非 0」（fail-closed）。
- `GATE-A3` 的 **Bloom 分布**已加固：门禁用题库 JSON **独立重算**并与自述值交叉验证，偏差 > 5% 即 BLOCKED。**GATE-A3 内只有 Bloom 这一维做了重算。**
- **答案正确性的最终责任人是人工签收**；金标准比对只覆盖有真题的那部分配额。

## 复习资料视觉规范

复习资料**只交付 MD**；视觉与可读性口径统一由 `references/review-visual-spec.md` 裁决（**TKC 可读性增强版，2026-12-24 定版**），避免“提示词一套、渲染器一套”：

- **结构**：有教师重点时走 TKC v1.0（教材浓缩型：科目导航 → 模块件套 → 考点块 → 主动回忆）；无教师重点时走教学计划版 D1–D5。BPA v1.0 的九槽位仅用于历史产物。
- **可读性增强（默认）**：每个考点开头 `> [!INFO] 一句话结论`；正文用 `<b class="term">`（深蓝术语）与 `<b class="num">`（红色关键数字）加粗，段首标签 `<b class="lbl">`；每段最多 4 术语 + 5 数字，单段 ≤220 字，圆圈序号改列表；固定语义色（红=数字/最易错、蓝=术语/标题、紫=机制、绿=口诀/处理、橙=陷阱、深玫红=红线）。
- **视觉**：Obsidian 白底单栏 + 原生标题/Callout/表格；🔴🟡🟢 三色分级必须同时带“掌握/熟悉/了解”文字；INFO/MECH/WARNING/TIP/IMPORTANT/NOTE 六类 Callout；每模块 Callout ≥4、展开区 ≥2；不做自定义 HTML 彩色卡片/多栏重排。
- **排版/打印**：单段 ≤220 字；对比表 ≤5 列、单元格 ≤20 字、重点行标色；因果链与决策树用 ASCII，禁 Mermaid；打印基线为 A4、正文 10.2pt/行高 1.66、H2 16.3pt 深蓝、H4 11.2pt 红色（详见规范 §3）。
- **无障碍**：颜色不得作为唯一通道；正文对比度 ≥4.5:1；掌握/熟悉/了解同时靠文字标签区分。
- **打印/Obsidian**：可选 `assets/review-visual.css`（复制到 `.obsidian/snippets/` 启用，含 `term/num/lbl` 语义色）；PDF 由用户从 Obsidian 人工导出。
- **门禁**：`check_review_visual.py`（V1–V5 + V14）已接入 `quality_gate.py` 的 `review_visual` 检查；V14 支持带 `term/num/lbl` 类的 `<b>`；`<details>/<summary>` 已禁用，HTML 不是交付物；V19 可读性抽检按规范 §6.2 执行。

> 视觉规范是基线，不保证所有 Obsidian 主题/导出设置下外观完全一致；主题覆盖时以实际阅读视图与打印结果为准。

## 金标准（GoldenSet）

HC-18 要求每批 15%–25%（目标 20%）为金标准引用题，而 `GoldenSet/` 只允许用户手动维护 —— **没有自备真题的用户会卡在这条门禁上**。因此提供显式降级路径：

```bash
# 有金标准（推荐）：放入 GoldenSet/structured/ 后
python {SKILL}/scripts/kaoyan_picker.py pick --subject <科目> --keywords "<词>" --target <题数×0.2> --out ...
python {SKILL}/scripts/kaoyan_picker.py check --file 最终产物/{batch}/ALL_questions_FIXED.json

# 无金标准：显式声明降级（报告中留痕 degraded=true，并打印醒目警告）
python {SKILL}/scripts/kaoyan_picker.py check --file ... --golden-absent
```

不加 `--golden-absent` 时默认 fail-closed（占比不足即 FAIL）—— 降级必须主动声明，不会悄悄放行。最小可用模板见 `skills/medagentwork/assets/golden_set_template.json`（10–20 题即可生效）。

## 目录结构

```
├── .claude-plugin/
│   └── marketplace.json     # Claude Code 插件市场清单（/plugin marketplace add 用）
├── .github/
│   └── workflows/ci.yml     # CI：compileall + pyflakes + 冒烟测试 + 配置解析 + 发布预检
├── examples/
│   └── minimal/             # 3 题可运行示例（输入素材/示例科目/ + 中间产物/batch001/）
├── tools/
│   └── preflight_publish.py # 投稿/发布前预检（frontmatter + 悬空链接）
├── smoketest/
│   └── run_smoketest.py     # 冒烟测试（66 项断言，含规则命中、首次使用引导、视觉门禁与真实防跳过链路）
└── skills/medagentwork/
    ├── SKILL.md             # 技能入口：定位与适用边界 + 安全说明 + 管线总览 + 门禁速查
    ├── references/          # 按需加载的角色手册与规则
    │   ├── runbook.md       #   批次生命周期 / 门禁命令 / 故障处置
    │   ├── medmaster.md     #   编排规则
    │   ├── medgen.md        #   出题阶段执行规则
    │   ├── medqc.md         #   质检阶段执行规则
    │   ├── medfix.md        #   修复阶段执行规则
    │   ├── medreview.md     #   复习资料成册执行规则
    │   ├── hard-constraints.md  #   HC/D/R 硬约束全集（HC-0 ~ HC-27 教训库）
    │   ├── quality-gate.md  #   HC-25 全流程质量基准与 R0–R4 阶段门禁
    │   ├── review-detail.md #   HC-26 复习资料详细度契约（九槽位/八块/阈值）
    │   ├── review-visual-spec.md # 复习资料视觉/可读性规范（TKC 可读性增强版：Obsidian 白底单栏/语义色/打印/V19）
    │   ├── concept-layer.md #   HC-27 概念标注与概念层（节点/三类边/C1–C8/概念卡）
    │   ├── tkc-v1.md        #   教师重点浓缩版（TKC v1.0 可读性增强版）生成规则
    │   ├── bpa-v1.md        #   已退役（仅跳转到 tkc-v1.md）
    │   ├── host-portability.md # v2.6.0 交接包契约与 L2/L1/L0 三档（跨宿主必读）
    │   └── prompts/         #   五个角色的完整提示词（路径已清洗为分享版）
    ├── scripts/             # 全部门禁/状态/渲染脚本（纯标准库）
    │   ├── init_workspace.py / doctor.py / save.py / ingest.py / utils.py  # 工作区初始化、首次使用自检、产物摄入与公共工具
    │   ├── pipeline_config.py / quality_policy.py / quality_policy.json  # 题库阈值与 R0–R4 策略（单一事实来源）
    │   ├── validate_options.py / validate/                          # R1–R13 + B1/JS1/S3 规则引擎
    │   ├── gate_check.py / quality_gate.py                          # 阶段门禁（GATE-A2~终审）与 R0–R4 编排
    │   ├── gate_run.py / gate_ledger.py / gate_audit.py             # 防跳过：阶段门禁唯一执行面 / 回执链 / 审计
    │   ├── host_handoff.py                                          # v2.6.0 宿主无关交接包（build / brief，哈希与回执同源）
    │   ├── workflow_state.py / contract_check.py                    # 状态原子写与产物契约校验
    │   ├── bloom_sampler.py / fact_check.py / frequency_analyzer.py / kaoyan_picker.py  # 分布、事实、考点与金标准配额
    │   ├── check_keypoint_coverage.py / check_learning_value.py     # HC-20 重点覆盖 / HC-24 学习价值门禁
    │   ├── check_review_detail.py / check_review_visual.py / spaced_schedule.py  # HC-26 详细度 / 视觉排版门禁 / 间隔复习
    │   ├── check_source_concepts.py / check_concept_graph.py        # HC-27 生成期标注 / 概念图门禁
    │   ├── build_concept_graph.py / label_concepts.py / build_concept_cards.py  # 概念图/标注/概念卡
    │   ├── clean_produce_markup.py / verify_produce_rules.py / verify_page_numbers.py  # 产物形态与页码门禁
    │   ├── qbank.py / render_qbank_html.py / render_review.py（历史） # 题库数据层与 MD/HTML 渲染
    │   └── telemetry.py / regression_db.json                        # JSONL 事件日志 / 回归教训库
    ├── schemas/             # agent2/3/4 产物契约 + review_detail / kc 契约
    ├── assets/              # 押题卷/成品页历史 HTML 模板、金标准模板、review-visual.css、example_workspace 示例工作区
    └── pipeline.yaml        # 声明式管线配置（阶段/门禁/SLO/thresholds）
```

## 分发与投稿

本仓库已具备自发布条件（无需任何审核）。发布前跑一次预检：

```bash
python tools/preflight_publish.py --strict    # 致命=0 警告=0 即通过
```

| 渠道 | 方式 | 状态 |
|---|---|---|
| **Claude Code 插件市场** | `/plugin marketplace add 2710074390-cyber/medagentwork-skill` | ✅ 已就绪（`.claude-plugin/marketplace.json`） |
| **Vercel Skills（skills.sh）** | `npx skills add 2710074390-cyber/medagentwork-skill` | ✅ 直接索引公开仓库 |
| **ClawHub** | 网页发布：[clawhub.ai/import](https://clawhub.ai/import) → Import from GitHub | ✅ 可提交（需接受 MIT-0 条款） |
| **agentic-awesome-skills** | Fork → 放入 `skills/` → `npm run validate` → PR | ✅ 已满足其 frontmatter 与章节要求 |
| TRAE / WorkBuddy / Cursor 等 | 复制 `skills/medagentwork/` 到各自技能目录 | ✅ 无门槛 |

`SKILL.md` frontmatter 已按主流注册表规范填写：`category: ai` / `risk: critical` /
`source: community` / `date_added` / `tags` / `tools`，并含必需的
`## When to Use This Skill` 与 `## Security & Safety Notes` 章节。

## 持续集成

`.github/workflows/ci.yml` 在每次 push / PR 时（Python 3.10 / 3.12 矩阵）执行：语法编译检查（`compileall`）、静态检查（`pyflakes`，仅提示不阻断）、冒烟测试（含规则命中断言）、`pipeline.yaml` 阈值可解析性验证，以及投稿/发布前预检（`tools/preflight_publish.py --strict`）。

## 变更记录

见 [CHANGELOG.md](CHANGELOG.md)。当前发布版本 **v2.6.0**。

- **v2.6.0（2026-11-07）**：**跨宿主编排**——新增 `host_handoff.py`（`build` / `brief`，生成宿主无关的阶段交接包，字段含 `inputs_fingerprint` 过期判定）、`references/host-portability.md` 规范；五角色提示词清除 Cherry Studio / DSH subagent 残留，改为按交接包 + L2/L1/L0 三档执行；`SKILL.md` 增加 §7.2 与 `tools` 宿主清单；`medmaster.md` / `runbook.md` / README 同步接线。交接包哈希复用 `gate_ledger.file_sha256`，不侵入 `gate_run.py`、不改回执语义。
- **v2.5（2026-11-06）**：**防跳过门禁**——新增 `gate_run.py`（阶段门禁唯一执行面：preflight 验上游回执 → 跑门禁 → PASS 写回执）、`gate_ledger.py`（产物字节 + `chain_prev` 回执链）、`gate_audit.py`（工作区审计）；`qbank.py export-md` 增加交付口验真（验 A2/A3/A4 回执与阶段顺序，导出后把 MD 字节也绑进 `export` 回执）；冒烟测试 66 项（含真实 a2→a3→a4→export 链路）；并修掉 telemetry 签名、`workflow_state` halt 作用域、GATE-A4 与 MD 死锁、validate 批次发现等既有缺陷。
- **v2.5 之前的本地改动（随 v2.5 一并发布）**：首次使用引导补全——新增 `doctor.py`、`init_workspace.py --example`、3 题可运行示例，统一安装路径/教师重点命名/`validate_options.py` 退出码口径；新增复习资料视觉规范、`review-visual.css` 与 `check_review_visual.py`，并解决 `<details>`/复习资料 HTML 的口径冲突。
- **v2.4（2026-10-31）**：面向分发优化：新增独立工作区初始化、可移植 R0–R4 质量门禁、本校考试重点快速开始流程，并更新插件版本元数据。
- **v2.3（2026-10-31）**：对齐原项目 10-23 ~ 10-31 的规则线——**HC-25 全流程质量基准**（R0–R4 阶段门禁 + `quality_policy.json` 阈值单一事实来源）、**HC-26 复习资料详细度**（九槽位 + 模块八块 + 自测对账，新增 `check_review_detail.py`）、**HC-27 概念层**（概念图 / 标注 / C1–C8 门禁 / Obsidian 概念卡，新增 5 个脚本）、**HC-22 真题双族配额**，并补齐此前被引用但未分发的 `check_learning_value.py`。
- **v2.2（2026-09-21）**：移除全部插图相关功能。
- **v2.1（2026-09-12）**：依据仓库评审报告完成 P1/P2 缺陷修复与 5 项中期结构性改进。

## 与原版的差异

| 原版特性 | skill 版处理 |
|---|---|
| RAG 知识库检索（向量+重排序） | 缩减：直接读素材文件；检索增强由宿主 agent 自行接入 |
| 插图管线（图谱复用 / AI 底图 / 中文标注 / WebP） | **v2.2 起整体移除**；需要请使用 [v2.1](https://github.com/2710074390-cyber/medagentwork-skill/releases/tag/v2.1)（插图终版） |
| 考研/执业医师真题库内容（HC-22 / HC-23） | 规则保留，`real_question_cli.py` 与 OCR/解析流水线**不含**（依赖用户自备真题扫描册）；无真题走 HC-18 降级 |
| 站点发布与最新性校验（HC-21） | **不含**：无部署脚本、无 `check_site_freshness.py`；规则以"三道闸 + 文案与数据同源"写在硬约束里 |
| R0–R4 编排器 `quality_gate.py` | 分发版已包含，按 `references/quality-gate.md` 运行；仅检查 skill 包实际提供的门禁，不依赖原项目的站点、插图和研究脚本 |
| Cloudflare 站点部署 / MedKit 桌面生成器 | 不含（与管线无关） |

## 使用约定

- **除 `init_workspace.py` / `doctor.py` 这类初始化/自检脚本外，门禁/渲染脚本必须在工作区目录下运行**（脚本按当前目录定位 `中间产物/`、`workflow_state.json` 等）：`cd <工作区> && python {SKILL}/scripts/xxx.py ...`
- 工作区建议先运行 `{SKILL}/scripts/init_workspace.py` 创建；它不会修改 skill 包。首次使用建议再跑一次 `doctor.py`。
- **阶段门禁只跑 `gate_run.py`**（唯一执行面）；直接跑 `validate_options.py` / `gate_check.py` **不写回执**，`qbank.py export-md` 会拒绝把交付 MD 写进 `最终产物/`。`--dry-run` 只用于调试，产物不可交付。
- `validate_options.py` 的退出码口径：**FAIL>0 → 1；仅 WARN → 0；文件缺失/未解析到题目 → 2**。WARN 不阻断交付，但应记录并在下一版收敛。
- **教师重点使用你自己学校的版本**；文件名建议为 `<科目>_教师重点_<学校或日期>.md`。换学校时只换 `输入素材/<科目>/` 下的重点文件，不改管线。
- 金标准（GoldenSet）只允许用户手动维护——真题/权威题库由你自行放入；没有金标准时必须显式使用 `--golden-absent` 降级。

## 设计哲学（一分钟版）

- **门禁即防线**：LLM 自检不可信，一切质量判定交给确定性脚本
- **教训入库**：每次事故沉淀为可机械执行的规则（`regression_db.json` + HC 表），同类错误永不重犯
- **结构模板优于字数约束**：选项长度靠「每题选项共享相同语法结构」，而非 min/max 字数
- **NBME 反套路**：R10 词重复 / R11 收敛 / R2 长度比等机械化检测，防 LLM 出题的隐性泄题
- **补丁溯源**：修复必须同步源文件，杜绝「聚合文件修好了、源文件还坏着」
- **配置即事实来源**：阈值集中在 `pipeline.yaml` 与 `quality_policy.json`，运行时读取
- **Bloom 独立重算**：不采信 LLM 自述的认知分布，从题库重算并交叉验证
- **规则命中有测试**：冒烟测试断言 R1、R2、R5、R7、R8、R10–R13 与 JS1 真的被触发，而不是只验“脚本能跑”
- **视觉规范即事实来源**：复习资料的 token、字号、Callout、表格与打印规则集中在 `references/review-visual-spec.md`，并由 `check_review_visual.py` 机械检查，不再散落在提示词与渲染器里
- **防跳过靠机制，不靠纪律（v2.5）**：阶段门禁统一走 `gate_run.py` 并写回执链；交付口验 A2/A3/A4 回执、导出后绑定交付 MD、`gate_audit.py` 复核——提示词与宿主 hook 都不承担约束职责（走 `export-md` 的交付路径换任何宿主软件都绕不过；直接写文件属本地边界）

## 许可

[MIT](LICENSE)。技能本体（文档、提示词、脚本、方法论）由原作者原创。
注意：skill 不含任何真题、教材等第三方版权数据——这些由使用者自备，且其使用需遵循相应版权方的授权条款。
