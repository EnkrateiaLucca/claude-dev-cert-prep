# November 2026 Deltas: Platform and Exam Changes Since the Course Was Built

Checked: 2026-11-26.

## Context

The course was built on 2026-10-26 and 2026-10-27 (see `01-exam-guide.md`, `02-community-resources.md`). This note lists the confirmed platform and exam changes since then, so later edits to notebooks, slides and the cheatsheet can act on them. Each source page was fetched with `curl` on 2026-11-26 and its text read.

Label conventions: `[source: url]` marks a fetched and read source. `[unverified]` marks a claim I could not confirm with a fetched page.

## Changed

| Area | What changed | Source |
|------|--------------|--------|
| Model lineup | Claude Fable 5.2 (`claude-fable-5-2`) launched 2026-11-09, for "demanding reasoning and long-horizon agentic work", $8 / $40 per MTok, 1M context, 128k max output. | [source: https://platform.claude.com/docs/en/release-notes/overview] |
| Model lineup | Latest models are now Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. The page says: "If you're unsure which model to use, start with Claude Opus 5.5 for most workloads." | [source: https://platform.claude.com/docs/en/about-claude/models/overview] |
| API version | API version `2026-10-21` released 2026-10-21. In it, a request that sends `temperature`, `top_p` or `top_k` "returns a 400 error, even at the parameter's default value". | [source: https://platform.claude.com/docs/en/api/migration-2026-10-21] [source: https://platform.claude.com/docs/en/release-notes/overview] |
| SDKs | New SDK majors send `2026-10-21` by default: Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0, Ruby 2.0.0, ant CLI 2.0.0. They are also relicensed from MIT to Apache 2.0. | [source: https://platform.claude.com/docs/en/release-notes/overview] |
| SDKs | The new SDKs send the API key as `Authorization: Bearer <key>` instead of `X-Api-Key` (the API accepts either header; `AnthropicFoundry` still sends `x-api-key`). | [source: https://platform.claude.com/docs/en/api/migration-2026-10-21] |
| Tool use | Forced `tool_choice` (`any`, `tool`) returns a 400 error on Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5, Fable 5.1 and Mythos 5.1. Use `auto` with strict tool use, or structured outputs. `auto` and `none` still work. | [source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools] |
| Tool use | Opus 5 and Haiku 5.5 still accept forced tool use, but a forced call skips thinking. | [source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools] |
| Caching | Cache-read multipliers: 0.025× on Fable 5.2 / Mythos 5.2 and Fable 5.1 / Mythos 5.1; 0.05× on Opus 5.5 and Sonnet 5.5; 0.1× on all other models. | [source: https://platform.claude.com/docs/en/about-claude/pricing] [source: https://platform.claude.com/docs/en/release-notes/overview] |
| Fast mode | Fast mode launched for Fable 5.2 on the Claude API on 2026-11-09 ($16 / $80 per MTok, `speed: "fast"`, no beta header). Opus 4.8 fast mode is deprecated, with removal on 2026-11-30. | [source: https://platform.claude.com/docs/en/release-notes/overview] [source: https://platform.claude.com/docs/en/about-claude/pricing] |
| Cloud platforms | Anthropic-operated: Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry. Partner-operated: Amazon Bedrock and Claude Models on Google Cloud (Google managed), which set their own retirement schedules. | [source: https://platform.claude.com/docs/en/about-claude/model-deprecations] |
| Cloud platforms | Claude Models on Google Cloud (Anthropic managed) launched 2026-10-22: the Claude API operated by Anthropic, reached through a Google Cloud project, with IAM access and Marketplace billing. | [source: https://platform.claude.com/docs/en/release-notes/overview] |
| Cert registration | Since 2026-11-12, candidates sign in to Pearson with single sign-on through Partner Academy and pay at Pearson checkout. Scheduling, delivery and results stay with Pearson; badges still come through Credly. | [source: https://anthropic-partners.skilljar.com/page/faq-certifications] |
| Cert registration | Reschedule or cancel up to 48 hours before a test-center appointment, or one hour before an OnVUE appointment. Missing the window, or not showing up, forfeits the exam fee. | [source: https://anthropic-partners.skilljar.com/page/faq-certifications] |

## Checked, unchanged

- Exam format: multiple choice and scenario-based multiple response, 120 minutes (about 135 minutes seat time). [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
- Price: Claude Certified Developer – Foundations is $125 USD before partner discount. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
- Passing score: scaled 100–1,000, minimum 720. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
- Retake waits: 14, 30, then 90 days after successive failures; at most 4 attempts per rolling 12 months. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
- Validity: 12 months from the date earned. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
- Claude Code permission modes: still six (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`). [source: https://code.claude.com/docs/en/permission-modes]
- MCP spec: the current version is still 2026-07-28 ("Version 2026-07-28 (latest)"), which predates the course. [source: https://modelcontextprotocol.io/specification/latest]

Out of scope: a separate "Claude Certified Developer – Professional" exam ($175) now exists. This course covers Foundations only. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]

## Discrepancies

No fetched page contradicts the briefing claims. Three wording points for later edits:

- Opus 4.8 fast mode is deprecated, not yet removed: removal is scheduled for 2026-11-30, four days after this check. [source: https://platform.claude.com/docs/en/release-notes/overview]
- The 0.025× cache-read rate for Fable 5.2 appears on the pricing page, not in the release notes or on the models overview. [source: https://platform.claude.com/docs/en/about-claude/pricing]
- The FAQ lists five certifications but says the 720 passing score applies "for all four certifications". This is the page's own inconsistency. Foundations is confirmed either way. [source: https://anthropic-partners.skilljar.com/page/faq-certifications]
