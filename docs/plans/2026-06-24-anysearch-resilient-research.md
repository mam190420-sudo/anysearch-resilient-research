# AnySearch Resilient Research Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一个可被隐式调用的个人 Codex skill，在大型 AnySearch 资料检索开始时主动编排查询，并在上游偶发超时时保留部分成果、缩小范围后继续。

**Architecture:** 新 skill 作为现有 `anysearch` skill 之上的轻量编排层，不复制 CLI 或网络实现。最终目录只包含 `SKILL.md` 和 `agents/openai.yaml`，通过触发元数据、书面工作流和确定性校验实现。

**Tech Stack:** Codex Skills、Markdown、YAML、PowerShell、Python `init_skill.py`/`quick_validate.py`

---

## 文件结构

- 创建：`C:\Users\hulianyi\.codex\skills\anysearch-resilient-research\SKILL.md`——触发条件和弹性资料检索工作流。
- 创建：`C:\Users\hulianyi\.codex\skills\anysearch-resilient-research\agents\openai.yaml`——UI 元数据和隐式调用策略。
- 不修改：`C:\Users\hulianyi\.codex\skills\anysearch\**`。

## Task 1：建立 RED 基线

- [x] **Step 1：记录现有 AnySearch skill 哈希**

运行：

```powershell
Get-FileHash "C:\Users\hulianyi\.codex\skills\anysearch\SKILL.md" -Algorithm SHA256
Get-FileHash "C:\Users\hulianyi\.codex\skills\anysearch\scripts\anysearch_cli.js" -Algorithm SHA256
```

预期：输出两个 SHA256，留作最终“不修改现有 AnySearch”的比较基线。

- [x] **Step 2：运行完整内容校验并确认失败**

运行：

```powershell
$skill = "C:\Users\hulianyi\.codex\skills\anysearch-resilient-research"
$skillFile = Join-Path $skill "SKILL.md"
$agentFile = Join-Path $skill "agents\openai.yaml"
if (-not (Test-Path $skillFile)) { throw "RED: SKILL.md missing" }
if (-not (Test-Path $agentFile)) { throw "RED: agents/openai.yaml missing" }
```

预期：失败并显示 `RED: SKILL.md missing`，证明测试能检测到尚未实现的 skill。

## Task 2：初始化 skill 骨架

- [x] **Step 1：运行官方初始化器**

运行：

```powershell
python "C:\Users\hulianyi\.codex\skills\.system\skill-creator\scripts\init_skill.py" anysearch-resilient-research `
  --path "C:\Users\hulianyi\.codex\skills" `
  --interface 'display_name=AnySearch 弹性资料检索' `
  --interface 'short_description=大型资料检索与 AnySearch 超时恢复工作流' `
  --interface 'default_prompt=使用 $anysearch-resilient-research 完成大型资料检索，并在 AnySearch 偶发超时时保留部分结果、缩小查询后继续。'
```

预期：创建 `anysearch-resilient-research`，其中包含 `SKILL.md` 和 `agents/openai.yaml`。

- [x] **Step 2：确认没有生成多余资源目录**

运行：

```powershell
Get-ChildItem "C:\Users\hulianyi\.codex\skills\anysearch-resilient-research" -Recurse | Select-Object FullName
```

预期：只有 `SKILL.md`、`agents` 和 `agents\openai.yaml`。

## Task 3：写入最小完整工作流

- [x] **Step 1：将 `SKILL.md` 替换为以下内容**

```markdown
---
name: anysearch-resilient-research
description: Use when AnySearch is used for large or multi-source research, or when its search or extract calls are slow, flaky, hanging, intermittently timing out, or returning thin unusable page content.
---

# AnySearch Resilient Research

## Overview

Keep large research useful under intermittent upstream failures. Isolate queries, preserve successful partial results, and spend extraction calls only on high-value sources.

**REQUIRED SUB-SKILL:** Use `anysearch` for CLI syntax, runtime selection, vertical-domain rules, and API-key handling.

## Workflow

1. Define the deliverable and split the topic into 3-6 independent questions.
2. For supported vertical domains, call `get_sub_domains` first and include every required parameter.
3. Run focused `search` calls with 3-5 results each. Prefer sequential calls or batches of at most 2-3 queries. Preserve each successful result set immediately.
4. Build a candidate pool. Deduplicate URLs, titles, DOIs, and other identifiers; then select sources for authority and coverage.
5. Use search snippets when sufficient. Run `extract` one URL at a time and only for 2-3 high-value static pages when methods, metrics, limitations, or precise evidence are needed.
6. Synthesize from verified results, distinguish evidence from inference, and report unresolved gaps.

## Timeout Recovery

| Symptom | Action |
|---|---|
| First `search` timeout | Retry the same request once. |
| Repeated `search` timeout | Narrow keywords, reduce results to 3, or split the question. |
| `batch_search` failure | Re-run its queries individually and preserve successful branches. |
| `extract` timeout or thin dynamic-page output | Keep the search snippet, locate a static HTML/PDF/DOI alternative, and do not loop on the same URL. |
| Service remains unavailable | Report the limitation and ask before using another search provider. |

Never treat one timeout as a broken installation. Never retry indefinitely. Never expose API keys.

## PowerShell Example

```powershell
$cli = "C:\Users\hulianyi\.codex\skills\anysearch\scripts\anysearch_cli.js"
node $cli get_sub_domains --domain academic
node $cli search "LLM agent evaluation survey" --domain academic --sub_domain academic.search --sdp "year_from=2025,category=Computer Science" --max_results 5
```

For a small ordinary query, use `anysearch` directly without unnecessary decomposition.

## Common Mistakes

- Sending one monolithic query for the whole report.
- Using `extract` before shortlisting sources.
- Repeating the same failing dynamic URL.
- Discarding successful branches because one query failed.
- Silently switching search providers without user approval.
```

- [x] **Step 2：将 `agents/openai.yaml` 替换为以下内容**

```yaml
interface:
  display_name: "AnySearch 弹性资料检索"
  short_description: "大型资料检索与 AnySearch 超时恢复工作流"
  default_prompt: "使用 $anysearch-resilient-research 完成大型资料检索，并在 AnySearch 偶发超时时保留部分结果、缩小查询后继续。"

policy:
  allow_implicit_invocation: true
```

## Task 4：GREEN 校验与范围验证

- [x] **Step 1：运行官方结构校验**

运行：

```powershell
python "C:\Users\hulianyi\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "C:\Users\hulianyi\.codex\skills\anysearch-resilient-research"
```

实际验证：`Skill is valid!`

- [x] **Step 2：运行内容和触发条件校验**

运行：

```powershell
$skill = "C:\Users\hulianyi\.codex\skills\anysearch-resilient-research"
$body = Get-Content -Raw -Encoding UTF8 (Join-Path $skill "SKILL.md")
$agent = Get-Content -Raw -Encoding UTF8 (Join-Path $skill "agents\openai.yaml")
$required = @(
  "description: Use when",
  "large or multi-source research",
  "intermittently timing out",
  "REQUIRED SUB-SKILL",
  "get_sub_domains",
  "3-5 results",
  "Retry the same request once",
  "ask before using another search provider"
)
foreach ($text in $required) {
  if (-not $body.Contains($text)) { throw "Missing required content: $text" }
}
if (-not $agent.Contains('allow_implicit_invocation: true')) { throw "Implicit invocation is not enabled" }
if (-not $agent.Contains('$anysearch-resilient-research')) { throw "Default prompt does not mention the skill" }
"Content validation passed"
```

实际验证：`Content validation passed`

- [x] **Step 3：检查文件范围和占位内容**

运行：

```powershell
$skill = "C:\Users\hulianyi\.codex\skills\anysearch-resilient-research"
$files = Get-ChildItem $skill -Recurse -File | ForEach-Object { $_.FullName.Substring($skill.Length + 1) }
$expected = @("agents\openai.yaml", "SKILL.md")
if (Compare-Object ($files | Sort-Object) ($expected | Sort-Object)) { throw "Unexpected skill files" }
if (Select-String -Path (Join-Path $skill "SKILL.md") -Pattern "TODO|TBD|PLACEHOLDER|\[TODO" -CaseSensitive:$false) { throw "Placeholder content remains" }
"Scope validation passed"
```

实际验证：`Scope validation passed`

- [x] **Step 4：确认现有 AnySearch 未被修改**

最终确认原 `anysearch` skill 和 CLI 哈希与基线一致。

- [x] **Step 5：场景自检**

逐项对照 `SKILL.md`：

1. “调研 2025-2026 年大模型 Agent 评测方法”——应从开始就拆成多个问题并调用该 skill。
2. “AnySearch 最小搜索第一次超时、第二次成功”——应只重试一次并保留成功结果。
3. “搜索一个简单术语”——应直接使用 `anysearch`，不执行大型检索编排。

三个场景均能从触发描述和正文找到唯一、无矛盾的处理路径。

## 发布补充

本仓库发布版额外包含：

- `README.md`：使用说明、安装说明、验证记录和注意事项。
- `docs/conversation-notes/2026-06-24-discussion-summary.md`：从对话中提取的背景、诊断、工作流决策和测试摘要。
