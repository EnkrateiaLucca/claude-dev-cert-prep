# Hands-on exercises

Exam Guide v1.1 asks every candidate to "Build and ship at least one tool-using Claude agent or workflow, with the Claude Agent SDK or a custom harness, that includes custom tools or an MCP server, structured outputs, prompt caching, an evaluation run against a golden set, and deterministic guardrails." These five exercises cover that build in small steps. Each one starts from an official Anthropic notebook or repo, so you write the exam-relevant part yourself and skip the boilerplate.

You need an API key from [platform.claude.com](https://platform.claude.com) and the SDK (`pip install anthropic` or `npm install @anthropic-ai/sdk`; use pip 26.2.2 or newer, which drops the compromised emSign CA). Use a current model ID such as `claude-sonnet-5-5`. Some older notebooks still use forced `tool_choice`, assistant prefill, or `budget_tokens`. Current models return a 400 for prefill and `budget_tokens`; forced `tool_choice` returns a 400 on Opus 5.5, Sonnet 5.5 and Fable (Haiku 5.5 still accepts it).

## 01 · Stop reasons and streaming (D2 Messages API Mechanics)

1. Build a multi-turn CLI chat that resends the full history every call.
2. Branch on every `stop_reason`: `end_turn`, `tool_use`, `max_tokens`, `stop_sequence`, `pause_turn`, `refusal`, `model_context_window_exceeded`. Treat `max_tokens` as truncated and `refusal` (HTTP 200) as no content.
3. Switch the call to streaming. Read `stop_reason` and `usage` from the `message_delta` event. Kill the connection mid-stream and make sure nothing partial lands in your history.

Start from: [`anthropics/courses` API fundamentals](https://github.com/anthropics/courses/tree/master/anthropic_api_fundamentals) (archived; swap in a current model ID).

**Check yourself:** what does your app do when an input is already larger than the context window?

## 02 · Prompt caching and Message Batches (D5 Cost Diagnosis and Optimization + D2 Messages API Mechanics)

1. Put a large, stable system prompt behind a `cache_control` breakpoint. Log `cache_creation_input_tokens` and `cache_read_input_tokens` on two calls in a row.
2. Add `Current time: {now}` to the top of the system prompt and watch the hit rate drop to zero. Move it after the breakpoint and watch it come back.
3. Submit 100 classification requests as one batch, each with a `custom_id`. Poll until `processing_status` is `ended`, then join results by `custom_id`.

Start from: [`claude-cookbooks/misc/prompt_caching.ipynb`](https://github.com/anthropics/claude-cookbooks/blob/main/misc/prompt_caching.ipynb) and [`misc/batch_processing.ipynb`](https://github.com/anthropics/claude-cookbooks/blob/main/misc/batch_processing.ipynb).

**Check yourself:** at what request count does the 5-minute cache pay for its 1.25× write?

## 03 · Tool-use loop with a guard (D8 Tool Design and Response Shaping + D1 Agent SDK Construction and Hooks + D7 Deterministic Guardrails and Least Privilege)

1. Write the loop that runs while `stop_reason == "tool_use"`. Keep every assistant content block in history.
2. Return all parallel tool results in one user message. Return a failed tool call as a `tool_result` with `is_error: true`.
3. Give one tool a dangerous side effect (a fake `delete_file`). Gate it behind a human approval step in your loop, then rebuild the same guard as a `PreToolUse` hook in the Claude Agent SDK.

Start from: [`claude-quickstarts/agents`](https://github.com/anthropics/claude-quickstarts/tree/main/agents) (a loop under 300 lines) and [`claude-agent-sdk-python/examples/hooks.py`](https://github.com/anthropics/claude-agent-sdk-python/tree/main/examples).

**Check yourself:** why does a system-prompt rule against deleting files fail where the hook succeeds?

## 04 · One MCP server, two transports (D8 MCP Server Development and Integration)

1. Build a server that exposes one tool, one resource, and one prompt.
2. Run it over stdio from Claude Code (`.mcp.json` at the repo root). Test it with the MCP Inspector.
3. Serve the same server over Streamable HTTP and call it from the Messages API with the MCP connector.

Start from: [`modelcontextprotocol/python-sdk` example servers](https://github.com/modelcontextprotocol/python-sdk/tree/main/examples/servers) and [`anthropics/skills/skills/mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder).

**Check yourself:** when would you ship this capability as a Skill instead of an MCP server?

## 05 · Golden set + calibrated LLM judge (D4 Evaluation Design)

1. Pick one prompt from exercise 01 or 03. Collect 30 to 50 realistic inputs and label each one by hand: an expected answer, or pass/fail.
2. Grade with code wherever a rule works (exact match, schema check). For the open-ended cases, write an LLM judge with a rubric, a pass/fail output, and reasoning before the verdict. Run the judge on a different model from the one under test.
3. Calibrate the judge: run it on your hand-labeled cases and compute agreement with your labels. Set a bar first (for example 90%), then revise the rubric until the judge clears it. Read every disagreement.
4. Change the prompt, rerun the full set, and treat any drop as a failed release.

Start from: [`claude-cookbooks/misc/building_evals.ipynb`](https://github.com/anthropics/claude-cookbooks/blob/main/misc/building_evals.ipynb) (code-graded, human-graded and model-graded evals) and the docs page [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) (tips for LLM-based grading).

**Check yourself:** your judge matches your labels on 95% of passes and 40% of fails. Can it gate a release?

## More exercises by blueprint skill

| Skill | Exercise | Starting point |
|---|---|---|
| D6 Structured Output and Defensive Parsing | Extract JSON with `output_config.format`, validate it, retry with the validation error | `claude-cookbooks/tool_use/extracting_structured_json.ipynb` |
| D1 Architecture and Runtime Selection | Build one task as a prompt chain and as orchestrator-workers; compare cost and failures | `claude-cookbooks/patterns/agents/` |
| D1 Architecture and Runtime Selection | Managed agent with a human-approval gate and prompt versioning | `claude-cookbooks/managed_agents/` |
| D8 Capability Mechanism Selection | One capability built three ways: Skill, custom tool, MCP server | `anthropics/skills/skills/skill-creator` |
| D3 Claude Code Operation + Customization and Extension | Compare strict vs lax `settings.json`, add a Bash-validator hook, run `claude -p` headless | `anthropics/claude-code/examples/` |
| D6 Context Management for Long-Running Sessions | Long agent run with and without compaction and tool-output pruning | `claude-cookbooks/tool_use/automatic-context-compaction.ipynb` |
| D7 Prompt Injection and Jailbreak Defense + Deterministic Guardrails | Agent reads a page with hidden instructions; prove a prompt warning fails, then block with a hook | Pair `misc/building_moderation_filter.ipynb` with `managed_agents/CMA_gate_human_in_the_loop.ipynb` |
| D4 Failure-Mode Diagnosis | Trace a failing run to its layer (integration or model output) and fix the cause | `claude-cookbooks/observability/` |
| D6 Grounding and Source Citation | Answer from a supplied document with citations enabled and a "not found" path | `claude-cookbooks/misc/using_citations.ipynb` |
