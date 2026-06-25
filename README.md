# AnySearch Resilient Research

`anysearch-resilient-research` 是一个个人 Codex skill，用于在使用 AnySearch 做大型、多来源资料检索时，降低上游偶发超时、慢响应、动态页面提取失败对整体任务的影响。

它不是新的搜索客户端，也不替代 `anysearch`。它是建立在现有 `anysearch` skill 之上的轻量编排层：先拆查询、优先用 `search` 获取候选来源、只对少数高价值页面使用 `extract`，并在超时时保留已有结果后缩小范围继续。

## 适用场景

使用这个 skill 的典型场景：

- 使用 AnySearch 调研大型主题，需要多来源、多分支检索。
- AnySearch `search` 偶发超时、变慢、卡住或不稳定。
- `batch_search` 中单个失败导致整批结果不可用，需要拆成较小查询。
- `extract` 对动态页面返回内容过薄或不可用。
- 需要在不静默切换搜索服务的前提下，最大化保留已获得资料。

不建议用于：

- 一个简单术语、一个明确事实的小型搜索。
- 不涉及 AnySearch 的普通网页检索任务。
- 需要直接更换其他搜索提供方的任务；这种情况应先征得用户同意。

## 仓库结构

```text
.
├── README.md
├── skill/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── docs/
    ├── specs/
    │   └── 2026-06-24-anysearch-resilient-research-design.md
    ├── plans/
    │   └── 2026-06-24-anysearch-resilient-research.md
    └── conversation-notes/
        └── 2026-06-24-discussion-summary.md
```

## 安装

将仓库中的 `skill` 目录复制到 Codex skills 目录，并命名为 `anysearch-resilient-research`。

PowerShell 示例：

```powershell
Copy-Item -Path .\skill -Destination "$env:USERPROFILE\.codex\skills\anysearch-resilient-research" -Recurse
```

安装后应存在：

```text
%USERPROFILE%\.codex\skills\anysearch-resilient-research\SKILL.md
%USERPROFILE%\.codex\skills\anysearch-resilient-research\agents\openai.yaml
```

## 使用方式

在 Codex 中，当任务涉及 AnySearch 大型资料检索或 AnySearch 超时恢复时，可以显式要求：

```text
使用 $anysearch-resilient-research 调研 2025-2026 年大模型 Agent 评测方法。
```

也可以不显式点名 skill，只描述任务：

```text
请使用 AnySearch 做多来源资料检索。如果某个查询或页面超时，不要让整个任务中断；保留已有结果，缩小查询后继续。不要使用其他搜索引擎。
```

skill 的 `agents/openai.yaml` 开启了：

```yaml
policy:
  allow_implicit_invocation: true
```

这允许 Codex 在匹配场景下主动调用该 skill。

## 推荐工作流

1. 明确最终交付物。
2. 将主题拆成 3-6 个独立问题。
3. 对 AnySearch 支持的垂直领域，先调用 `get_sub_domains`。
4. 优先执行较小的 `search` 查询，每个查询返回 3-5 条结果。
5. 保存每个成功分支，合并候选来源池。
6. 按 URL、标题、DOI 或其他标识符去重。
7. 仅对 2-3 个高价值静态页面使用 `extract`。
8. 如果 AnySearch 超时，对同一请求只重试一次；再次失败后缩小范围或换静态来源。
9. 明确报告已验证证据、推断内容和未解决资料缺口。

## PowerShell 示例

```powershell
$cli = "C:\Users\hulianyi\.codex\skills\anysearch\scripts\anysearch_cli.js"
node $cli get_sub_domains --domain academic
node $cli search "LLM agent evaluation survey" --domain academic --sub_domain academic.search --sdp "year_from=2025,category=Computer Science" --max_results 5
```

## 超时处理规则

| 症状 | 处理 |
|---|---|
| 第一次 `search` 超时 | 对相同请求重试一次 |
| 再次 `search` 超时 | 缩小关键词、减少结果数到 3，或拆分问题 |
| `batch_search` 失败 | 将批次中的查询拆开逐个执行，保留成功分支 |
| `extract` 超时或动态页面内容过薄 | 保留搜索摘要，寻找静态 HTML/PDF/DOI 替代来源 |
| AnySearch 服务持续不可用 | 报告限制，并在使用其他搜索来源前询问用户 |

## 本地验证记录

发布前已在本机运行：

```text
Skill is valid!
Content validation passed
Scope validation passed
```

另做过新会话隐式触发测试：在没有显式点名 `$anysearch-resilient-research` 的情况下，只要求 AnySearch 多来源检索和超时恢复，Codex 能主动选择该 skill，并按规则拆分查询、限制重试、保留部分结果。

## 注意事项

- 该 skill 依赖已有 `anysearch` skill 和 AnySearch CLI 配置。
- 不包含 API key，不应在日志、命令或输出中暴露 API key。
- 不修改原有 `anysearch` skill。
- 不无限重试失败请求。
- 不静默切换到其他搜索提供方。
