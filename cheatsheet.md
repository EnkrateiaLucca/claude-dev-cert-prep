# CCDV-F Cheat Sheet

## The exam

Exam Guide v1.1, for exams from 7 Dec 2026 · 70 items (60 scored + 10 unscored, not marked) · 120 min (~1 min 43 s each) · scenario-based multiple choice; each item says how many to select · pass 720 / 1,000 scaled · score report adds percent correct per domain · $125 · Pearson VUE online or test center · valid 12 months · registration needs a Claude Partner Network email.

| Domain | Weight | Skills |
|---|---|---|
| D2 Applications and Integration | 20% | Messages API Mechanics · Application Boundary and Surface Behavior · Configuration and SDLC Integration · Integration Resilience |
| D1 Agents and Workflows | 17% | Architecture and Runtime Selection · Agent SDK Construction and Hooks · Agent Pattern Diagnosis |
| D6 Prompt and Context Engineering | 15% | Context Management for Long-Running Sessions · Prompt Revision · Structured Output and Defensive Parsing · Grounding and Source Citation |
| D5 Model Selection and Optimization | 12% | Generation Mechanics and Model Options · Model Tier Selection and Release Planning · Cost Diagnosis and Optimization |
| D4 Eval, Testing, and Debugging | 10% | Evaluation Design · Failure-Mode Diagnosis |
| D8 Tools and MCP | 10% | Tool Design and Response Shaping · MCP Server Development and Integration · Capability Mechanism Selection |
| D3 Claude Code | 8% | Claude Code Operation · Claude Code Customization and Extension |
| D7 Security and Safety | 8% | Prompt Injection and Jailbreak Defense · Deterministic Guardrails and Least Privilege · API Key and Credential Handling |

**Reading an item:** read the last line first, underline the deciding constraint, then strike options that match a distractor pattern: swap the model · prompt as policy · misses the constraint · stuff the context · overclaims a feature.

## API mechanics (D2)

| stop_reason | Your code |
|---|---|
| `end_turn` | Use the answer |
| `tool_use` | Run the tool, return `tool_result`, loop |
| `max_tokens` | Truncated: don't parse; raise the cap or continue |
| `stop_sequence` | Expected cut |
| `pause_turn` | Send back unchanged to continue |
| `refusal` | HTTP 200, no content; handle, don't retry |
| `model_context_window_exceeded` | Trim or compact history |

| Request shape | When |
|---|---|
| Synchronous | Short calls, backend jobs |
| Streaming (SSE) | A user is watching; long outputs; avoids HTTP timeouts |
| Async client | Concurrency without blocking |
| Message Batches | Bulk, offline: 50% off, up to 24 h, up to 100,000 requests, results keyed by `custom_id` |

**Streaming:** `message_stop` ends the message; `content_block_stop` ends one block only; act only on complete blocks; tool input arrives as partial JSON; `stop_reason` and usage arrive in `message_delta`; discard partial turns on a dropped stream.

**Structured output:** `output_config.format` (JSON schema) for responses; `strict: true` for tool inputs; still check `stop_reason`; prefill returns 400 on current models.

**Integration Resilience:** branch on the error class. 400 `invalid_request_error`: fix the request, never retry · 401/403: fix auth · 429 `rate_limit_error`: wait for `retry-after` (a spend-cap 429 has none and keeps failing) · 529 `overloaded_error` and 504 `timeout_error`: capped backoff, then fall back · SDKs retry 429 and 5xx for you; they never retry an error event mid-stream.

## Cost and models (D5)

**Caching:** exact prefix, order `tools → system → messages` · `cache_control: {type: "ephemeral"}` · max 4 breakpoints · TTL 5 min (default) or 1 h · write 1.25× / 2×, read 0.1× (0.05× on Opus/Sonnet 5.5, 0.025× on Fable) · model-dependent minimum length · verify with `cache_read_input_tokens` · timestamps or IDs in the prefix kill the hit rate. **Layered:** one breakpoint per change cadence (tools + system, then per-customer docs, then the conversation). **Rolling:** `cache_control` on the last block each turn, or top-level `cache_control` for automatic caching; lookback reaches 20 blocks.

**Cost levers, cheapest first:** cache → batch → trim input → effort → model tier → track cost per completed task.

**Models:** start on Sonnet; move to Opus or Fable only when an eval shows a miss; move to Haiku only when an eval shows quality holds. **Release Planning:** pin exact model IDs in production; rerun the regression eval on each new release and move only when it passes.

**Reasoning:** adaptive thinking + `effort` (low → max) per request. `budget_tokens` is deprecated (400 on newest models). Thinking bills as output. Sampling parameters were removed in API version 2026-10-21: any value returns a 400 on every model (current SDKs send this version); temperature 0 never guaranteed identical output anyway.

## Agents and tools (D1 + D8)

- Workflow if you can draw the flowchart. Agent only when the task is complex, valuable, viable, and errors are recoverable. Self-host the harness when data must stay in your infrastructure; otherwise a managed, sandboxed runtime works.
- Agent SDK Construction and Hooks: put required steps in hooks or code; the model can skip a prompt rule.
- Agent Pattern Diagnosis: read the trace for the missing pattern (loop termination, subagent isolation, memory, context management).
- Claude asks; your code runs the tool. Pair every `tool_use` with a `tool_result` in the next user turn; all parallel results in one message; failures as `is_error: true`.
- Thinking blocks go back unchanged.
- Tool descriptions: what, when to use, when not to use, what it returns. Overlapping tools get exclusion conditions or merge into one tool with a type parameter.
- Manual loop · Tool Runner · Claude Agent SDK (harness, you host) · Managed Agents (Anthropic hosts loop + sandbox).
- Built-in tool (already shipped) · custom tool (one app, one action) · Skill (packaged procedure) · MCP server (reusable connection across apps).
- MCP: tools, resources, prompts · stdio (local) or Streamable HTTP (remote) · the API connector reaches remote servers only · tool definitions cost context.

## Prompting, context, security (D6 + D7)

| Symptom | Missing piece |
|---|---|
| Wrong shape | Output constraint / structured outputs |
| Scope drift | Specific system prompt |
| Invented structure | Few-shot examples in tags |
| Breaks on a variant | Constraint or example for the variant |

**Grounding and Source Citation:** small, stable corpus → full documents in context, cached, with `citations: {enabled: true}`; large or fast-changing corpus → retrieve passages · give a "not found" answer path · citations can't combine with `output_config.format`.

**Context levers:** prune tool output · compaction · subagents · external memory · clear history between tasks · attach only the MCP servers you use.

**Security:** untrusted input is data, never instructions · least privilege first · layer guardrails (input screening, output validation, tool permissions, hooks, human approval) · keys in a secret manager behind a backend, separate per environment, rotated on exposure · a Developer API key calls Claude (scope it to one workspace); an Admin API key manages the org, can't call Claude, and never ships in an app.

## Claude Code, evals, and debugging (D3 + D4)

- CLAUDE.md = always-on context. Settings = enforcement: managed → user → `.claude/settings.json` (shared) → `.claude/settings.local.json` (personal). Deny beats allow.
- Hooks: `PreToolUse` blocks (exit code 2); `PostToolUse` audits.
- Customization and Extension: CLAUDE.md = every session · `.claude/rules/` = every session or by file path · Skill = on-demand procedure or `/name` workflow · subagent = isolated context, returns a summary · hook = must happen every time · plugin = bundle of these for other repos.
- Modes: default · acceptEdits · plan · auto · dontAsk · bypassPermissions (isolated containers only). Headless: `claude -p --output-format json`.
- Evaluation Design: golden set drawn from real traffic · code graders where they fit · an LLM judge only after it agrees with human labels at a bar you set (rubric, pass/fail or fixed scale, reasoning before the score) · rerun on every prompt or model change.
- Failure-Mode Diagnosis: read the trace before touching the prompt. API error or malformed request = integration layer; clean call, wrong content = model output (hallucination, refusal, under-acting, context loss, format drift, inconsistency). Fix the cause, then add the case to the regression set.
