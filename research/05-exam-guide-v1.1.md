# Exam Guide v1.1 (effective 7 December 2026): What Changed

Checked: 2026-12-01. Source: [CCDV-F Exam Guide v1.1 (PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), hosted on the Partner Academy (Skilljar) CDN. Its document-control table reads: "1.1 · Revised objectives, descriptions, and sample items · December 2026".

Candidates who sit the exam on or after 7 December 2026 get v1.1. Candidates who sit before that date get v1.0 (see `01-exam-guide.md`).

## Format

|                   | v1.0 (to 6 Dec)                          | v1.1 (from 7 Dec)                                                              |
| ----------------- | ---------------------------------------- | ------------------------------------------------------------------------------ |
| Items             | 53                                       | **70: 60 scored + 10 unscored** (not identified)                               |
| Item style        | Multiple choice + multiple response      | **Scenario-based** multiple choice; each item says how many to select          |
| Skills            | 25, each weighted, numbered (1.1, 2.6 …) | **24 named skills, no numbers, no per-skill weights**; weights per domain only |
| Time · pass · fee | 120 min · 720/1,000 · $125               | unchanged                                                                      |
| Score report      | Pass/fail + scaled score                 | Adds **percent-correct per domain**                                            |
| Pace              | ~2 min 15 s per item                     | **~1 min 43 s per item**                                                       |

## Domain weights

| #   | Domain                           | v1.0  | v1.1    | Δ     | ~Scored items of 60 |
| --- | -------------------------------- | ----- | ------- | ----- | ------------------- |
| D1  | Agents and Workflows             | 14.7% | **17%** | +2.3  | ~10                 |
| D2  | Applications and Integration     | 33.1% | **20%** | −13.1 | ~12                 |
| D3  | Claude Code                      | 3.1%  | **8%**  | +4.9  | ~5                  |
| D4  | Eval, Testing, and Debugging     | 2.6%  | **10%** | +7.4  | ~6                  |
| D5  | Model Selection and Optimization | 16.8% | **12%** | −4.8  | ~7                  |
| D6  | Prompt and Context Engineering   | 11.0% | **15%** | +4.0  | ~9                  |
| D7  | Security and Safety              | 8.1%  | **8%**  | −0.1  | ~5                  |
| D8  | Tools and MCP                    | 10.6% | **10%** | −0.6  | ~6                  |

The weights are flatter. The top pair (D2+D5) drops from 49.9% to 32%. The bottom pair (D3+D4) rises from 5.7% to 18%. Eval and Claude Code are no longer skippable.

## The 24 skills (v1.1 names)

- **D1 Agents and Workflows:** Architecture and Runtime Selection (workflow vs agent; orchestrator/subagent decomposition; self-hosted harness vs managed, sandboxed agent runtime) · Agent SDK Construction and Hooks (hooks make required actions deterministic) · Agent Pattern Diagnosis (from a trace: loop termination, subagent isolation, memory, context-window management)
- **D2 Applications and Integration:** Messages API Mechanics (structure, tool use, streaming, vision, thinking, caching, structured output, stop reasons; realtime vs batch) · Application Boundary and Surface Behavior · Configuration and SDLC Integration (CLAUDE.md, settings.json, model version pinning, prompt versioning, plugin dependencies, CI) · **Integration Resilience** (streaming terminal events; retry/fallback that distinguishes rate limit, overloaded, invalid request, timeout; Files API multi-format ingestion)
- **D3 Claude Code:** Claude Code Operation (CLI, desktop, IDE, web, mobile; sessions; CLAUDE.md hierarchy; settings.json; permission modes; headless and streaming modes; built-in commands) · **Customization and Extension** (choose Skill, plugin, Rules file, hook, subagent or slash command for a team workflow; author and package it)
- **D4 Eval, Testing, and Debugging:** **Evaluation Design** (LLM-as-judge calibrated against human labels, golden sets, regression tests, behavioral checks, defensible metrics) · **Failure-Mode Diagnosis** (hallucination, refusal, under-acting, context loss, format drift, inconsistent output; integration layer vs model output; fix the cause)
- **D5 Model Selection and Optimization:** Generation Mechanics and Model Options (tokens, context windows, sampling and non-determinism, adaptive thinking, effort levels) · Model Tier Selection and **Release Planning** (regression evals across model releases) · Cost Diagnosis and Optimization (caching with **single, layered and rolling breakpoints**, batch, token budgets; quantify impact)
- **D6 Prompt and Context Engineering:** Context Management for Long-Running Sessions (compaction, tool-output pruning, subagent isolation, when to start fresh) · Prompt Revision (close a gap regression evals exposed) · Structured Output and Defensive Parsing · **Grounding and Source Citation** (cite sources, return "not found", full context vs retrieval by corpus size, cost, freshness)
- **D7 Security and Safety:** Prompt Injection and Jailbreak Defense · Deterministic Guardrails and Least Privilege · API Key and Credential Handling (server-side proxy, **workspace-scoped vs admin keys**, environment separation, rotation, access monitoring)
- **D8 Tools and MCP:** Tool Design and Response Shaping (schema, description, minimal actionable result, error handling, execution side, approval pattern) · MCP Server Development and Integration (resources, tools, prompts; stdio vs HTTP; authentication) · Capability Mechanism Selection (built-in tool, custom tool, Skill, MCP)

Bold marks material that v1.0 did not name or that the course covered only in passing.

## Official samples (all three replaced)

| v1.1 sample | Domain | Tests | Key |
|---|---|---|---|
| 1 | D2 | Streaming handler treats first `content_block_stop` as the end and never reads the stop reason | **B**: `message_stop` is terminal; read stop reason from `message_delta` |
| 2 | D5 | One cache breakpoint after the user question → no cache reads | **B**: two breakpoints, after system+tools and after the policy doc (layer by change cadence) |
| 3 | D8 | Model passes customer name as `order_id`; description "Looks up an order." | **B**: rewrite the description (format, example, ask when missing) + structured error |

The v1.0 samples (Batch API, prompt injection, tool description) are retired.

## Preparation advice that changed

v1.1 §6 asks candidates to build "at least one tool-using Claude agent or workflow, with the Claude Agent SDK or a custom harness, that includes custom tools or an MCP server, structured outputs, prompt caching, an evaluation run against a golden set, and deterministic guardrails." Its practice list adds: diagnosing failures from traces and error output, calibrating an LLM-as-judge against human labels, placing cache breakpoints, revising a failing prompt, grounding answers in supplied documents.

## Course impact

New schedule (time follows weight):

| Segment | Time | Domains | v1.1 weight |
|---|---|---|---|
| 1. The exam and the blueprint | 15 min | All | — |
| 2. API mechanics, integration, model choice | 35 min | D2 + D5 | 32% |
| 3. Agents, tools, and MCP | 30 min | D1 + D8 | 27% |
| 4. Prompting, context, evaluation, security, Claude Code | 30 min | D6 + D4 + D7 + D3 | 41% |
| 5. Readiness map and study plan | 10 min | All | — |
