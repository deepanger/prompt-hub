---
name: mri-review
description: 多视角深度 PR 审查（架构 ARCH / 第一性原理 FP / 人类认知 COG / 减法 SUB / AI 味儿 AI）。各视角由子 agent 并行审查，每条发现再由不同模型家族的子 agent 对抗验证，最终输出按严重度编号的报告。当用户要求 "mri review"、深度审查 PR / 分支 / 改动，或要求从架构、第一性原理、认知负担、可删减性、AI slop 角度审查时使用。
compatibility: opencode
metadata:
  version: "0.1"
---

# MRI Review

## 依赖

| subagent | 职责 | 模型 |
|---|---|---|
| `mri-finder` | 单视角审查 | 继承主 agent（GPT） |
| `mri-refuter` | 对抗验证 | Gemini（必须与 finder 不同模型家族） |

本 skill 目录内的文件（组装 prompt 时读取并**嵌入原文**，不要让 subagent 自己去找）：

- `perspectives/{arch,fp,cog,sub,ai}.md`：各视角说明
- `references/severity.md`：级别定义
- `references/finder-contract.md`：finder 规则与输出格式
- `references/refuter-contract.md`：refuter 规则与输出格式
- `assets/report.html`：HTML 报告模板（步骤 9 使用）

## 参数

`<target> [perspectives]`

- **target**：PR 号或 URL / 分支名 / `base..head` / 留空（当前分支对比默认分支）
- **perspectives**：`all` | `arch,fp` | `all -sub` | 留空（由 triage 推荐，等用户确认）

视角代码：`ARCH` 架构 · `FP` 第一性原理 · `COG` 人类认知 · `SUB` 减法 · `AI` AI 味儿

---

## 流程

### 1. 定位改动

确定两个本地可用的 commit：`BASE`（merge-base）和 `HEAD`。**不要 checkout，不要改动用户的工作区。**

- PR 号 / URL：
  `gh pr view <n> --json title,body,baseRefName,headRefOid,commits`
  `git fetch origin pull/<n>/head:mri/pr-<n>`
  `BASE = git merge-base origin/<baseRefName> mri/pr-<n>`，`HEAD = mri/pr-<n>`
- 分支名：`BASE = git merge-base <默认分支> <branch>`，`HEAD = <branch>`
- `base..head`：`BASE = git merge-base base head`，`HEAD = head`
- 留空：`HEAD = HEAD`，`BASE = git merge-base <默认分支> HEAD`

得到：

- `DIFF_CMD = git diff <BASE> <HEAD>`
- `READ_MODE`：HEAD 就是当前检出且工作区干净时为"直接读文件"，否则为"`git show <HEAD>:<path>`"

收集：`git diff --stat <BASE> <HEAD>`、`git log --format=%s%n%b <BASE>..<HEAD>`、PR 标题和描述（如有）。

### 2. Triage

**用户已给出 perspectives 时**：解析后直接进入步骤 3，不再询问。

**否则**：根据 diff stat 和改动内容推荐视角，按下面的格式展示，然后**停下等用户回复**：

```
改动：14 files, +420 −96（src/config/*, cli/*）
推荐：
  ✓ ARCH  新增配置加载路径，跨两个模块
  ✓ FP    行为变更：默认值来源改变
  ✓ COG   新增 3 个配置项和 2 个 CLI flag
  ✗ SUB   新增代码 < 50 行
  ✓ AI    改动由 AI 生成
回复 ok，或 all / arch,cog / all -sub
```

推荐规则：

- **ARCH**：新增模块、类型、分支、跨模块依赖，或修改公共接口
- **FP**：修 bug、性能优化、行为变更。除纯机械改动外几乎总是开启
- **COG**：涉及配置、CLI/API、错误信息、命名，或任何需要人读、配、操作的界面；diff 很大时也开启
- **SUB**：新增代码超过约 50 行
- **AI**：改动由 AI 生成或辅助（默认视为是），只有纯删除或纯人工改动时才关闭
- 纯文档、typo、格式化、依赖版本升级：推荐全部关闭并说明理由。用户坚持就照做

### 3. 提取 PR 意图

由主 agent 自己完成，不派 subagent。只陈述，不评价，≤150 字：

```
INTENT
问题：<要解决什么>
方案：<PR 声称的做法>
范围：<涉及哪些模块/行为>
来源：PR 描述 | commit 推断
```

### 4. 并行审查

每个启用的视角各发起一个 `mri-finder` task，所有 task **在同一轮里并行发出**。prompt 按以下顺序拼接：

```
PERSPECTIVE: <CODE>
<perspectives/<code>.md 原文>

<references/severity.md 原文>

<references/finder-contract.md 原文>

<INTENT>

DIFF: <DIFF_CMD>
READ_MODE: <READ_MODE>
```

### 5. 证据过滤（机械执行，不做判断）

以下 finding 直接丢弃，不送对抗验证，只计数：

- 缺 `location`，或主位置不在本次 diff 的改动行内
- `evidence` 既不是具体场景也不是可数指标（例如"可能影响可维护性"）

### 6. 对抗验证

在同一轮里并行发出：

- 每条 **blocking / should**：单独发一个 `mri-refuter` task
- 所有 **nit + question**：合并成一个 `mri-refuter` task，每条带临时 id

prompt：

```
<references/refuter-contract.md 原文>

<references/severity.md 原文>

<INTENT>

DIFF: <DIFF_CMD>
READ_MODE: <READ_MODE>

FINDING [<临时 id>] (from <CODE>)
<finding 原文>
```

处理结果：`REJECT` 删除该条；`DOWNGRADE` 改为新级别；`UPHOLD` 保留。

### 7. 汇总与裁决

1. **合并同根因**：不同视角指向同一个根因时合并为一条，视角并列（`FP+ARCH`），级别取最高。
2. **冲突裁决**：视角之间结论矛盾时（典型例子：ARCH 主张抽象，SUB 判定 YAGNI；ARCH 认为应沿用旧路径，AI 判定是幽灵兼容），由你根据 INTENT 和代码库现状给出**唯一判断**。只保留胜出方，并在该条加一行 `裁决：` 写理由。不要把矛盾的两条同时交给用户。
3. **约束**：不得恢复已被驳回的条目；任何条目的级别不得高于 finder 给出的原始级别。
4. **排序编号**：按 blocking → should → nit → question 排序，同级内按影响从大到小。编号用两位数，**全局递增**（B01, B02, S03…），不按级别各自从 01 开始。

### 8. 输出

用中文，严格按下面的模板。没有条目的级别整节省略。

```markdown
# MRI · <PR 标题或分支名>

**结论：<阻塞 | 建议修改 | 可合并>** — <n> blocking · <n> should · <n> nit · <n> question
**意图**：<一句话>
**视角**：<本次启用的视角，如 ARCH · FP · COG · SUB · AI>

---

## Blocking

### [B01·FP+ARCH] <一句话结论，用陈述句>
`path/to/file.ts:L42-L88`
<问题说明，1–3 句>
- 证据：<具体场景或指标>
- 裁决：<仅在有冲突裁决时出现>

## Should

### [S02·COG] ...

## Nit

- [N04·SUB] `path:L12` <一句话> — <证据>

## Question

- [Q05·FP] `path:L30` <问题> — <需要作者提供什么信息>

---
<sub>对抗验证：驳回 <n> · 降级 <n> · 证据不足丢弃 <n></sub>
```

规则：

- **结论**：有 blocking 写"阻塞"；否则有 should 写"建议修改"；否则写"可合并"。
- **标题**要写结论本身，不要只写话题："配置项最终值要跨 4 个文件、3 条覆盖规则才能确定"，而不是"配置问题"。
- 不写修复方案，不写替代实现。
- 不展示对抗过程的细节，只保留最后一行统计。
- 没有任何发现时，只输出头部，结论写"可合并"，并加一句"未发现问题"。

### 9. HTML 报告

1. 读取 `assets/report.html`，**只替换** `<script id="mri-data" type="application/json">` 里的 JSON，模板其余部分原样保留。字段说明见模板内的注释；结论和各级计数由模板自动计算，不要写进 JSON。
2. JSON 内容与步骤 8 的 markdown 报告完全一致（同样的编号、标题、位置、证据、裁决）。文本中的代码用反引号包裹；任何 `</` 写成 `<\/`。
3. 写入 `<repo>/.git/mri-review/<YYYYMMDD-HHmm>-<target-slug>.html`。放在 `.git` 下，不会污染工作区，也不会被提交。
4. 在 markdown 报告末尾附上该文件的绝对路径。
