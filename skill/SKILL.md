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
