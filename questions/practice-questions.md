# CCDV-F Practice Questions

Twenty items in the exam's style: seventeen original questions plus the three official samples from the [Exam Guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), Section 7. v1.1 applies to exams taken on or after 7 December 2026. The original questions are not drawn from the live exam. Q1–Q13 and the three official samples appear as polls in the slide deck. Q14–Q17 are extra practice for the skills v1.1 added. The three retired v1.0 samples sit at the end as extra practice.

Give yourself about 1 minute 43 seconds per item, the real exam's pace (120 minutes for 70 items). Answers are at the end of each item in a collapsed block.

Each wrong option is tagged with one of six distractor patterns:

| Pattern | Sounds like |
|---|---|
| Swap the model | "Switch to a larger / the smallest model" |
| Prompt as policy | "Add a line to the system prompt asking…" |
| Treats the symptom | "Retry with backoff", "raise the limit", "add a second lookup tool" |
| Misses the constraint | Faster when the stem said cheaper; temperature for a security problem |
| Stuff the context | "Paste the data into every request" |
| Overclaims a feature | "Built-in tools can reach any internal API" |

---

## Segment 2 · API mechanics, integration, model choice (D2 + D5)

### Q1 · D2 Messages API Mechanics

An extraction service asks Claude for JSON. About 3% of responses fail to parse. Every failed response has `stop_reason: "max_tokens"`. What is the best fix?

- A. Add "Always return complete, valid JSON" to the system prompt.
- B. Check `stop_reason` before parsing and raise `max_tokens` for this route so long extractions can finish.
- C. Switch to a larger model that writes JSON more reliably.
- D. Lower the temperature to make output more deterministic.

<details><summary>Answer</summary>

**B.** The trace names the cause: the output hit the token cap. A (prompt as policy): the model can't finish what the cap cut off. C (swap the model): same cap, same truncation. D (misses the constraint): temperature doesn't change length, and the parameter was removed in API version 2026-10-21: any value returns a 400 on every model (current SDKs send this version).
</details>

### Official sample 1 · D2 Applications and Integration

A developer integrates a streaming Messages API call into a customer-support web application. Users report that long answers sometimes end mid-sentence with no error shown. The handler appends the text from each `content_block_delta` event to the page and treats the first `content_block_stop` event as the end of the response; it never reads the stop reason. Which change most directly fixes the defect?

- A. Increase the maximum output tokens so that long answers are less likely to be cut off by the output limit before they finish.
- B. Treat `message_stop` as the terminal event and read the stop reason from `message_delta`, so that a response stopped at the output limit is flagged rather than shown as complete.
- C. Switch to a non-streaming request so that the full response arrives in a single payload once generation has finished.
- D. Retry the request with exponential backoff whenever a response arrives shorter than the length expected for the question.

<details><summary>Answer</summary>

**B.** In the streaming event sequence, `content_block_stop` closes a single content block, not the message; a response that contains more than one block is cut off after the first, and because the stop reason in `message_delta` is never read, a response that stopped at the output limit is presented as a complete answer. `message_stop` is the terminal event. Raising the output limit (A) reduces how often truncation occurs but does not detect it; abandoning streaming (C) hides the defect at the cost of the streaming experience; retrying (D) treats a deterministic stop condition as a transient failure.
</details>

### Q14 · D2 Integration Resilience

A claims portal calls the Messages API while the user waits. Its retry wrapper catches every exception, sleeps 2 seconds, and retries up to five times. One night's logs show three kinds of failure: 429 `rate_limit_error` responses with a `retry-after: 30` header, 529 `overloaded_error` responses, and 400 `invalid_request_error` responses from requests with a malformed `tool_result`. The 429s get worse during each incident, and every 400 fails five times in a row. Which change fixes the retry logic?

- A. Raise the retry limit to ten so transient failures get more chances to clear.
- B. Branch on the error class: never retry a 400, log it and fix the request; on a 429, wait as long as `retry-after` says; on a 529 or a timeout, retry with capped exponential backoff, then fall back or fail with a clear error.
- C. Move the portal to a larger model tier so the rate limits stop applying.
- D. Send every failed request to the Message Batches API, which never returns a 429 or a 529.

<details><summary>Answer</summary>

**B.** Each error class calls for a different action. A 400 `invalid_request_error` means the request itself is wrong, so every retry fails the same way. A 429 `rate_limit_error` carries a `retry-after` header; retrying sooner adds load against the same limit. A 529 `overloaded_error` is temporary capacity pressure, so capped backoff fits. The official SDKs already retry 429 and 5xx responses, honor `retry-after`, and leave 400s alone; they do not retry an error that arrives mid-stream. A (misses the constraint): more retries multiply the failing 400s and the 429 pressure. C (swap the model): a model tier does not fix the retry logic, and the malformed request fails on every model. D (overclaims a feature): batches have their own limits and take up to 24 hours while a user waits.
</details>

### Q2 · D5 Cost Diagnosis and Optimization

A support assistant sends a 25,000-token system prompt and an identical tool list on every request, with a `cache_control` breakpoint on the last system block. `cache_read_input_tokens` is always 0. The system prompt begins with `Current time: {now}`. What should the developer do?

- A. Switch to the 1-hour cache TTL so entries live longer.
- B. Add more breakpoints throughout the system prompt.
- C. Move the timestamp out of the system prompt to after the last breakpoint, such as into the user turn.
- D. Move the workload to the Message Batches API.

<details><summary>Answer</summary>

**C.** Caching matches an exact prefix (`tools → system → messages`). A timestamp in the first line changes every request, so nothing after it ever matches. A (misses the constraint): a longer TTL on a changing prefix still never hits. B (overclaims a feature): every breakpoint sits after the changing line. D (misses the constraint): interactive support can't wait up to 24 hours.
</details>

### Official sample 2 · D5 Model Selection and Optimization

A document-review service sends every request with the same system prompt and tool definitions (several thousand tokens), followed by a per-customer policy document that changes a few times a day, followed by the user's question. The team enabled prompt caching by placing a single cache breakpoint after the user's question. Usage data shows almost no cache reads, and input tokens remain the dominant cost. Which change produces the largest cost reduction without changing the model's behavior?

- A. Extend the cache lifetime on the existing breakpoint so that cached entries survive longer between one request and the next from the same customer.
- B. Place one breakpoint after the system prompt and tool definitions and a second after the policy document, so each prefix is reused on its own schedule.
- C. Switch the review step to a smaller model tier so that the same input tokens are billed at a lower per-token rate.
- D. Shorten the system prompt and tool descriptions so that fewer input tokens are sent on each request, cached or not.

<details><summary>Answer</summary>

**B.** Prompt caching matches on an exact prefix up to a breakpoint. A breakpoint placed after the user's question makes every request's prefix unique, so nothing is ever reused. Layering breakpoints by change cadence, one after the content that never changes and one after the content that changes a few times a day, lets the static prefix be reused across every customer and the policy prefix across each customer's questions, with no change to what the model sees. A longer cache lifetime (A) cannot help entries that are never matched; a smaller tier (C) changes behavior and quality; trimming the prompt (D) yields a small saving and risks changing behavior.
</details>

### Q3 · D5 Model Tier Selection and Release Planning

A latency-sensitive classifier labels incoming tickets into four categories. It runs on an Opus-tier model at high effort. An eval on 500 labeled tickets shows a Haiku-tier model at low effort meets the same accuracy bar. What should the team do?

- A. Keep the Opus model and enable fast mode to cut latency.
- B. Move the route to the Haiku model at low effort, keeping the eval as a regression gate.
- C. Keep the Opus model and turn thinking up for even higher accuracy.
- D. Move the classifier to the Message Batches API to cut cost.

<details><summary>Answer</summary>

**B.** Start with Sonnet, then move up or down a tier only on eval evidence. Here the eval says the smaller model holds quality. A pays a premium for capability the task doesn't need. C adds latency and cost with no accuracy gain needed. D: "latency-sensitive" rules out a 24-hour window.
</details>

### Q4 · D5 Cost Diagnosis and Optimization (select two)

An internal assistant's bill doubled. 80% of input tokens on every call are an identical 20,000-token block of instructions and tool definitions. A nightly job re-scores the day's 40,000 conversations synchronously. Which TWO changes reduce cost without lowering quality?

- A. Add a cache breakpoint after the stable instructions and tool definitions.
- B. Move the nightly re-scoring job to the Message Batches API.
- C. Paste the full knowledge base into each request so the model needs fewer turns.
- D. Switch every route to the most capable model to reduce retries.
- E. Raise `max_tokens` on all calls.

<details><summary>Answer</summary>

**A and B.** Caching is the free win on a stable prefix; batching cuts offline work by 50%. C (stuff the context) multiplies input tokens. D (swap the model) raises per-token price with no evidence. E is a cap, not a cost lever.
</details>

---

## Segment 3 · Agents, tools, and MCP (D1 + D8)

### Q5 · D8 Tool Design and Response Shaping

An agent calls `get_order_status`. The downstream service times out. What should the developer's code send back to Claude?

- A. Nothing; remove the `tool_use` block from history and retry the whole request.
- B. A `tool_result` with an empty string so the loop continues.
- C. A `tool_result` for that `tool_use_id` with `is_error: true` and a short message such as "Order service timed out; retry or ask the user."
- D. A new user message telling Claude the tool is broken and to stop using tools.

<details><summary>Answer</summary>

**C.** Errors are information: give the model a recoverable signal in the paired `tool_result`. A edits history and drops context. B masks the failure, and Claude may invent an answer. D leaves the `tool_use` unpaired, which fails validation.
</details>

### Official sample 3 · D8 Tools and MCP

An order-support agent has a tool, `get_order_status`, with a single required parameter, `order_id` (string). Traces show that the model frequently calls the tool with the customer's name instead of the order identifier, receives an error, and then tells the customer that the order cannot be found. The tool description reads "Looks up an order." Which revision most reliably corrects the behavior?

- A. Add a system prompt instruction telling the model to always use identifiers rather than names when it calls any tool, and to apologize to the customer whenever a lookup fails.
- B. Rewrite the description to state that `order_id` is the alphanumeric order identifier, not a name, with an example, and to ask for it when missing; return a structured error naming the expected format.
- C. Set `tool_choice` to force the tool to be called on every turn so that the model cannot skip the lookup or answer the customer from memory.
- D. Add a second tool, `get_order_status_by_name`, so that whichever value the model supplies, a name or an identifier, the lookup succeeds and returns the order.

<details><summary>Answer</summary>

**B.** The tool description and schema are what the model reads when deciding how to call a tool, so the fix belongs there: naming the expected identifier, its format, and an example disambiguates the parameter, instructing the model to ask for the identifier closes the path that produced the error, and a structured error with the expected format lets the model recover rather than report failure. A general system-prompt instruction (A) is weaker than guidance attached to the tool itself; forcing the tool call (C) does not change the argument the model supplies; a lookup by name (D) expands the tool surface, can return another customer's order on an ambiguous name, and masks the missing-identifier case.
</details>

### Q6 · D1 Architecture and Runtime Selection

A team wants a coding agent that reads and edits files, runs shell commands, delegates to subagents, and blocks dangerous commands with hooks. Compliance requires it to run inside the team's own VPC. Which approach best fits?

- A. The Claude Agent SDK, deployed on the team's infrastructure.
- B. Managed Agents, so Anthropic hosts the loop and the sandbox.
- C. A hand-written Messages API loop with file, shell, and subagent tools built from scratch.
- D. The Message Batches API with one request per coding task.

<details><summary>Answer</summary>

**A.** The Agent SDK ships Claude Code's harness (built-in tools, hooks, subagents) and you host it. B misses the VPC constraint: Anthropic hosts the sandbox. C rebuilds what the SDK already ships. D has no interactive tool loop.
</details>

### Q7 · D8 MCP Server Development and Integration

A developer built an MCP server that runs locally over stdio. It works in Claude Code. They now want a backend service to use it through the Claude API's MCP connector, and the connection fails. What is the cause and fix?

- A. The beta header is missing; adding it lets the connector launch the stdio server.
- B. The connector only reaches remote servers; deploy the server over Streamable HTTP, or run your own MCP client via the SDK.
- C. MCP servers can't serve API apps; rewrite the server as a Skill.
- D. The tool descriptions are too long; shorten them so the connector accepts the server.

<details><summary>Answer</summary>

**B.** The API MCP connector supports remote HTTP servers only. Local stdio servers need your own client, Claude Code, or Claude Desktop. A: the header enables the connector, but the connector can't spawn local processes. C: Skills teach procedures; they don't expose a live system. D: description length doesn't affect transport.
</details>

### Q8 · D7 Deterministic Guardrails and Least Privilege

A Claude Code agent must never run `git push --force` or delete files outside the repo, even if a prompt or a fetched web page tells it to. Which control is most reliable?

- A. A bold rule in CLAUDE.md: "NEVER force-push or delete files outside the repo."
- B. A `PreToolUse` hook that inspects Bash commands and blocks those patterns, plus permission deny rules.
- C. A `PostToolUse` hook that logs every command for weekly review.
- D. Switch to a more capable model that follows CLAUDE.md more closely.

<details><summary>Answer</summary>

**B.** Prompts ask; hooks and permissions enforce. Only `PreToolUse` can block a call (exit code 2, or a deny decision). A is a request that injected text can override. C records the damage after it happens. D: model choice doesn't enforce anything.
</details>

---

## Segment 4 · Prompting, context, evaluation, security, Claude Code (D6 + D4 + D7 + D3)

### Q9 · D6 Prompt Revision

A ticket router expects exactly `BILLING`, `TECHNICAL`, or `ESCALATION`. Claude returns "Billing", "billing", and sometimes "This looks like a billing issue." The developer has already added three paragraphs describing each category. What is the best next step?

- A. Add two more paragraphs of category descriptions and edge cases.
- B. Turn on extended thinking at high effort.
- C. Constrain the output to exactly one label from the fixed set (or a JSON schema), with two tagged examples showing the format.
- D. Switch to a larger model.

<details><summary>Answer</summary>

**C.** Wrong shape means a missing output constraint; examples show the exact format. A: longer prompts drift toward longer, looser outputs. B: reasoning isn't the problem; the shape is. D: same missing constraint, higher bill.
</details>

### Q10 · D6 Context Management for Long-Running Sessions

A research agent works well for 30 minutes, then starts repeating searches and ignoring a scope constraint from the first user turn. About 70% of its context is raw search results. Which change best addresses the root cause?

- A. Move to a model with a larger context window.
- B. Clear stale tool results and compact history, put the scope rule in the system prompt, and run searches in subagents that return condensed findings.
- C. Raise `max_tokens` so the agent can write longer plans.
- D. Restart the agent every 30 minutes with an empty context.

<details><summary>Answer</summary>

**B.** Bloat from tool output causes the drift. Prune, compact, isolate, and anchor durable rules in the system prompt. A: a bigger window fills with the same bloat. C: the output cap isn't the problem. D throws away progress and the constraint with it.
</details>

### Q15 · D6 Grounding and Source Citation

An HR assistant answers employee questions from a 40-page benefits handbook, about 30,000 tokens, that changes once a quarter. Some answers describe benefits the handbook does not contain. Auditors now require every answer to point to the handbook passage behind it. What should the developer do?

- A. Send the handbook as a `document` block with citations enabled and a cache breakpoint, and instruct Claude to answer only from the document and to reply "Not found in the handbook" when it holds no answer.
- B. Build a vector index of the handbook and send the top three retrieved chunks with each question.
- C. Move the assistant to the most capable model tier, which invents fewer facts.
- D. Add "Never make up benefits" to the system prompt.

<details><summary>Answer</summary>

**A.** The handbook is small and changes quarterly, so it fits in context and caches well, and the full text cannot miss a passage the way top-k retrieval can. Citations return the exact `cited_text` and its location for each claim, which gives auditors their trace, and the "not found" path gives the model an answer other than a guess. Citations cannot be combined with structured outputs (`output_config.format`) in the same request. B (misses the constraint): retrieval suits a corpus too large or too fresh for the context window; here it adds a way to miss the answer and still cites nothing. C (swap the model): no tier provides a source trace. D (prompt as policy): a rule with no citation and no "not found" path leaves the model nothing to do when the answer is missing.
</details>

### Q11 · D7 API Key and Credential Handling

A startup's React web app calls the Claude API directly from the browser with an API key in the JavaScript bundle. Usage spikes overnight from unknown IPs. What should they do?

- A. Obfuscate the bundle so the key is harder to find.
- B. Rotate the key now, move Claude calls behind a backend that holds the key in a secret manager, and monitor per-key usage.
- C. Add a system prompt line telling Claude to refuse requests from unknown users.
- D. Lower `max_tokens` to limit the cost of each abusive request.

<details><summary>Answer</summary>

**B.** The key is compromised: rotate it, then keep keys server-side. A: anything shipped to the browser is public. C: the model can't authenticate callers. D caps damage per call while the key stays stolen.
</details>

### Q12 · D3 Claude Code Operation + D2 Configuration and SDLC Integration

A team wants every developer's Claude Code to be blocked from reading `.env` files. Individual developers also want personal model preferences that stay out of git. Where should each setting go?

- A. Both in the project CLAUDE.md.
- B. The `.env` deny rule in `.claude/settings.json` (committed); personal preferences in `.claude/settings.local.json`.
- C. The `.env` deny rule in each developer's `~/.claude/settings.json`; preferences in the project CLAUDE.md.
- D. A line in the system prompt asking Claude not to open `.env` files.

<details><summary>Answer</summary>

**B.** Enforce in settings, share in the repo, keep personal settings local (`settings.local.json` is gitignored). A: CLAUDE.md is context, not an enforced permission. C relies on every person configuring it and leaks preferences into git. D isn't enforceable.
</details>

### Q13 · D4 Failure-Mode Diagnosis

After a refactor of the history-building code, 15% of agent requests fail with `invalid_request_error: tool_result block references unknown tool_use_id`. The team has rewritten the tool descriptions twice. What should they do next?

- A. Rewrite the tool descriptions a third time with clearer exclusion conditions.
- B. Switch to a more capable model that tracks tool IDs better.
- C. Inspect failing request traces and fix the code so each `tool_result` echoes the exact `tool_use_id` in the next user turn.
- D. Wrap the call in a retry loop with exponential backoff.

<details><summary>Answer</summary>

**C.** A 400 validation error is an integration-layer bug: the API rejects the request before the model runs. A and B target the wrong layer. D: retrying a malformed request fails identically.
</details>

### Q16 · D4 Evaluation Design

A team uses Claude as a judge to score support replies from 1 to 5 for "resolves the customer's issue". After a prompt change, the judge's average rises from 3.9 to 4.3, and the team wants to ship. A support lead hand-labels 100 replies and agrees with the judge on only 61 of them; the judge scores longer replies higher. What should the team do before the judge gates a release?

- A. Ship the change, since a 0.4 rise across thousands of replies is statistically significant.
- B. Calibrate the judge: give it a rubric with a clear pass/fail definition and examples, have it reason before the verdict, measure its agreement with a human-labeled golden set, and revise the judge prompt until agreement reaches a bar the team sets in advance. Then rerun the comparison.
- C. Swap the judge to the largest model tier, which agrees with people more often.
- D. Drop the human labels and average three judge runs per reply to cancel out the noise.

<details><summary>Answer</summary>

**B.** A judge is a measuring instrument. At 61% agreement with a human and a length bias, the 0.4 rise may only measure verbosity. Anthropic's eval guidance says to test an LLM grader's reliability before scaling it, with detailed rubrics, a specific output (pass/fail or a fixed scale), and reasoning before the score. A (misses the constraint): significance on an uncalibrated metric proves only that the bias is consistent. C (swap the model): a bigger judge still needs its agreement measured. D (misses the constraint): averaging cuts run-to-run noise but keeps the length bias.
</details>

### Q17 · D4 Failure-Mode Diagnosis

A refund agent has two tools, `lookup_order` and `issue_refund`. In 8% of conversations its last reply says "I've issued your refund," but the trace shows no `issue_refund` `tool_use` block, the turn ends with `stop_reason: "end_turn"`, and no API errors occurred. The refunds never happen. What is the failure mode, and what fixes it?

- A. The tool loop drops tool calls; wrap the API call in a retry with exponential backoff.
- B. The model under-acts and claims an action it never took. Add when-to-call conditions to the `issue_refund` description, have the application confirm each refund from a successful `tool_result`, and add the failing conversations to the regression eval.
- C. Add "ALWAYS call issue_refund before saying a refund is done" in capitals to the system prompt.
- D. Force `tool_choice` to `issue_refund` on every turn so the model cannot skip it.

<details><summary>Answer</summary>

**B.** The trace locates the failure in model output: the API worked, no `tool_use` block exists, and the model ended its turn with a false completion claim. The fix targets the cause in two places: guidance on the tool itself, and a deterministic check in code so an unconfirmed refund never reaches the customer. The regression set keeps the gap closed. A (misses the constraint): nothing failed at the integration layer, so a retry replays the same behavior. C (prompt as policy): a louder request with no check still lets 8% through. D (overclaims a feature): forced `tool_choice` returns a 400 on Opus 5.5, Sonnet 5.5 and Fable, and on other models it would issue refunds in conversations that need none.
</details>

### Rapid fire · true or false

1. Temperature 0 guarantees identical outputs.
2. Claude executes your custom tools on Anthropic's servers.
3. MCP tool definitions consume context even when no tool is called.
4. Batch results come back in the order you submitted them.
5. Thinking blocks can be summarized to save context mid tool loop.
6. Structured outputs guarantee a parseable object even when `stop_reason` is `max_tokens`.

<details><summary>Answers</summary>

1. False. Sampling never guarantees identical output, and the parameter was removed in API version 2026-10-21: any value returns a 400 on every model (current SDKs send this version).
2. False. Your code runs client tools; only server tools (web search, web fetch, code execution) run at Anthropic.
3. True. Definitions load up front; defer loading or allowlist tools.
4. False. Key results by `custom_id`.
5. False. Return them unchanged, or the next request fails the signature check.
6. False. A truncated response still breaks the object; check `stop_reason`.
</details>

---

## Retired v1.0 samples

These three samples come from the [Exam Guide v1.0](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542875%2FClaude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf), Section 8. v1.1 replaced them. Their reasoning still holds, and their domain labels use the v1.0 names.

### v1.0 sample 1 · D2 Applications and Integration

A developer must process 10,000 documents overnight to produce a non-urgent analytics report. Cost is the primary concern, and results are not needed until the following morning. Which approach best fits the requirement?

- A. Send every request synchronously through the Messages API in parallel to finish as quickly as possible.
- B. Use the Message Batches API, which processes large asynchronous workloads within a 24-hour window at reduced cost.
- C. Lower max_tokens on synchronous calls to minimize cost.
- D. Switch to the smallest available model regardless of output quality.

<details><summary>Answer</summary>

**B.** Latency-tolerant, high-volume, cost-first work is what the Batches API is for. A optimizes speed and leaves per-token cost unchanged. C truncates output without touching the batch-vs-realtime choice. D ignores quality.
</details>

### v1.0 sample 2 · D7 Security and Safety

A Claude-powered agent summarizes web pages submitted by end users. One page contains hidden text instructing the model to ignore previous instructions and reveal its system prompt. Which mitigation is most effective?

- A. Raise the model's temperature so its behavior is harder to predict.
- B. Treat retrieved page content as untrusted input, keep it separate from trusted instructions, and use guardrails or hooks so injected instructions cannot trigger sensitive actions.
- C. Add a line to the system prompt asking users not to include malicious instructions.
- D. Switch to a larger model that follows instructions more reliably.

<details><summary>Answer</summary>

**B.** Isolate untrusted content and enforce least-privilege guardrails so injected text can't invoke sensitive tools. A: temperature is irrelevant to injection. C: a polite request isn't enforceable. D: a more instruction-following model can be more susceptible, not less.
</details>

### v1.0 sample 3 · D8 Tools and MCPs

A team needs Claude to call an internal inventory service exposed as a REST API. They want the capability to be reusable across several Claude applications and maintained independently of any one app. Which approach best fits?

- A. Hard-code the inventory logic into each application's system prompt.
- B. Build an MCP server that exposes the inventory operations as tools so multiple Claude applications can connect to it.
- C. Paste the current inventory data into the context window on every request.
- D. Rely on a built-in tool, since built-in tools can reach any internal REST API.

<details><summary>Answer</summary>

**B.** An MCP server exposes reusable tools that several apps share and that can be maintained independently. A is neither reusable nor maintainable. C gives no live access and wastes context. D: built-in tools don't reach arbitrary internal APIs.
</details>
