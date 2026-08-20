# Hermes Token Pressure — 匹配链接

GitHub 上**没有**名为 `hermes-token-pressure` 的独立仓库。  
Token / context pressure 是 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) 的内置能力：在接近压缩阈值时发出压力提示，并按 token 状态触发 compaction。

检索时间：2026-08-20。

## 主仓库与文档

| 说明 | 链接 |
| --- | --- |
| 主仓库 | https://github.com/NousResearch/hermes-agent |
| 官网 | https://hermes-agent.nousresearch.com |
| Context compression / caching 文档（含 Context Pressure Warnings） | https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching |
| 文档源文件 | https://github.com/NousResearch/hermes-agent/blob/main/website/docs/developer-guide/context-compression-and-caching.md |
| 中文文档 | https://github.com/NousResearch/hermes-agent/blob/main/website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/developer-guide/context-compression-and-caching.md |
| Agent loop 文档 | https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop |
| Context engine 插件文档 | https://hermes-agent.nousresearch.com/docs/developer-guide/context-engine-plugin |

当前文档说明：中间档 context-pressure 警告已移除（模型会提前“放弃”复杂任务）。压缩在 `compression.threshold`（默认 50%）触发；gateway session hygiene 作为 85% 安全网。

## 核心源文件

| 文件 | 作用 | 链接 |
| --- | --- | --- |
| `agent/context_compressor.py` | 主压缩引擎（默认 50% 阈值） | https://github.com/NousResearch/hermes-agent/blob/main/agent/context_compressor.py |
| `agent/context_engine.py` | ContextEngine ABC | https://github.com/NousResearch/hermes-agent/blob/main/agent/context_engine.py |
| `agent/conversation_compression.py` | 循环内压缩 / token 写回 | https://github.com/NousResearch/hermes-agent/blob/main/agent/conversation_compression.py |
| `agent/prompt_caching.py` | Anthropic prompt cache | https://github.com/NousResearch/hermes-agent/blob/main/agent/prompt_caching.py |
| `agent/display.py` | CLI/gateway 压力展示（历史 `format_context_pressure*`） | https://github.com/NousResearch/hermes-agent/blob/main/agent/display.py |
| `agent/manual_compression_feedback.py` | 手动 `/compress` 反馈 | https://github.com/NousResearch/hermes-agent/blob/main/agent/manual_compression_feedback.py |
| `run_agent.py` | Agent loop / `_compress_context` | https://github.com/NousResearch/hermes-agent/blob/main/run_agent.py |
| `gateway/run.py` | Gateway 85% session hygiene | https://github.com/NousResearch/hermes-agent/blob/main/gateway/run.py |
| `gateway/agent_cache_pressure.py` | Gateway cache pressure | https://github.com/NousResearch/hermes-agent/blob/main/gateway/agent_cache_pressure.py |
| `tui_gateway/server.py` | TUI HUD / live usage | https://github.com/NousResearch/hermes-agent/blob/main/tui_gateway/server.py |
| `web/src/components/MemoryPressureBanner.tsx` | Web 内存压力条 | https://github.com/NousResearch/hermes-agent/blob/main/web/src/components/MemoryPressureBanner.tsx |

## 相关测试

| 文件 | 链接 |
| --- | --- |
| Protected tail pressure | https://github.com/NousResearch/hermes-agent/blob/main/tests/agent/test_protected_tail_pressure_61932.py |
| Gateway cache pressure | https://github.com/NousResearch/hermes-agent/blob/main/tests/gateway/test_agent_cache_pressure.py |
| Context compressor | https://github.com/NousResearch/hermes-agent/blob/main/tests/agent/test_context_compressor.py |
| Preflight compression gate | https://github.com/NousResearch/hermes-agent/blob/main/tests/agent/test_preflight_compression_gate.py |
| Memory pressure banner | https://github.com/NousResearch/hermes-agent/blob/main/web/src/components/MemoryPressureBanner.test.tsx |

早期独立文件 `tests/test_context_pressure.py` / `tests/run_agent/test_context_pressure.py` 已不在 `main` 上。

## 关键提交与已合并 PR

| 编号 | 状态 | 标题 | 链接 |
| --- | --- | --- | --- |
| #2159 | MERGED | feat: context pressure warnings for CLI and gateway | https://github.com/NousResearch/hermes-agent/pull/2159 |
| commit `c52353c` | — | 同上落地提交 | https://github.com/NousResearch/hermes-agent/commit/c52353cf8a3e8aaa2ea710560c37b75d059efb21 |
| #4012 | MERGED | fix: prevent context pressure warning spam after compression | https://github.com/NousResearch/hermes-agent/pull/4012 |
| #6411 | MERGED | fix(agent): tiered context pressure warnings + gateway dedup | https://github.com/NousResearch/hermes-agent/pull/6411 |
| commit `54db7cb` | — | 分级 85%/95% 警告 | https://github.com/NousResearch/hermes-agent/commit/54db7cbbe1fe74a361485b95d2370b8b679bbd0a |
| #18265 | MERGED | fix(compression): include system prompt + tool schemas in token estimates | https://github.com/NousResearch/hermes-agent/pull/18265 |

## 开放 / 关闭的后续议题

| 编号 | 状态 | 标题 | 链接 |
| --- | --- | --- | --- |
| #23808 | OPEN | fix(tui): show live context pressure in HUD | https://github.com/NousResearch/hermes-agent/pull/23808 |
| #40850 | OPEN | feat(tui): multiline status bar + context pressure colors | https://github.com/NousResearch/hermes-agent/pull/40850 |
| #44348 | OPEN | feat: add context fill warning before compression | https://github.com/NousResearch/hermes-agent/pull/44348 |
| #34450 | OPEN | feat: add compression warn_threshold to suggest /new | https://github.com/NousResearch/hermes-agent/pull/34450 |
| #30901 | OPEN | feat: Context Guardrails and Token Budgeting v1 | https://github.com/NousResearch/hermes-agent/pull/30901 |
| #86926 | OPEN | feat(api): expose session context usage and compaction events | https://github.com/NousResearch/hermes-agent/pull/86926 |
| #48622 | OPEN | feat(tools): stub_mode to reduce tool schema tokens | https://github.com/NousResearch/hermes-agent/pull/48622 |
| #87490 | OPEN | fix(agent): cap compaction threshold floor at 85% | https://github.com/NousResearch/hermes-agent/pull/87490 |
| #79717 | OPEN | fix(compression): stop fresh-tail context overflow retry loops | https://github.com/NousResearch/hermes-agent/pull/79717 |
| #4379 | OPEN | Token overhead: 73% of each API call is fixed (~13.9K) | https://github.com/NousResearch/hermes-agent/issues/4379 |
| #23934 | CLOSED | fix(compression): separate provider-exact vs projected token state | https://github.com/NousResearch/hermes-agent/pull/23934 |
| #23902 | CLOSED | Compression fires prematurely — estimate overwrites API value | https://github.com/NousResearch/hermes-agent/issues/23902 |
| #14695 | CLOSED | Post-compression estimate excludes tools schema | https://github.com/NousResearch/hermes-agent/issues/14695 |
| #61932 | CLOSED | Cannot compress further when protected tail is large | https://github.com/NousResearch/hermes-agent/issues/61932 |
| #69568 | CLOSED | fix(skills): expose context pressure to slash skills | https://github.com/NousResearch/hermes-agent/pull/69568 |
| #58296 | CLOSED | feat: surface context pressure status | https://github.com/NousResearch/hermes-agent/pull/58296 |

## 配套仓库

| 仓库 | 说明 | 链接 |
| --- | --- | --- |
| `NousResearch/hermes-compression-eval` | ContextCompressor 离线 probe 评测 | https://github.com/NousResearch/hermes-compression-eval |
| `NousResearch/hermes-toolperf-evals` | 工具集 token 效率 A/B harness | https://github.com/NousResearch/hermes-toolperf-evals |
| `Bichev/hermes-dashboard` | Token / 成本监控看板（#4379 引用） | https://github.com/Bichev/hermes-dashboard |

## 外部解读

| 说明 | 链接 |
| --- | --- |
| Mem0：Hermes vs Claude 的 context compression | https://mem0.ai/blog/how-hermes-and-claude-handle-context-compression-in-real-production-agents-(and-what-you-should-extract) |
| Medium：Hermes 如何处理 context window | https://medium.com/@maclarensg_50191/how-hermes-agent-solves-the-context-window-problem-and-what-every-agent-builder-should-borrow-bf90071f4757 |
