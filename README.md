# Claude Certified Developer – Foundations (CCDV-F): Exam Prep

Course materials for the O'Reilly live training [*Claude Certified Developer – Foundations Exam Prep: A Two-Hour Crash Course*](https://learning.oreilly.com/live-events/claude-certified-developer-foundations-exam-prep-a-two-hour-crash-course/0642572438371/). The official [Exam Guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) (effective 7 December 2026) is the compass for everything here. For exams before 7 Dec, use [Exam Guide v1.0](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542875%2FClaude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf).

## What's inside

| Path | What it is |
|---|---|
| `presentation/claude-dev-foundations-exam-prep.html` | Live slide deck (remark.js). Open in a browser; press `P` for presenter notes. |
| `presentation/claude-dev-foundations-exam-prep.pdf` | PDF export of the deck |
| `questions/practice-questions.md` | 17 original exam-style questions, the 3 official v1.1 samples, a rapid-fire round, and the 3 retired v1.0 samples, with answers and distractor analysis |
| `cheatsheet.md` | The whole course on one page |
| `exercises/` | Five hands-on builds that cover the exam guide's "build and ship at least one tool-using Claude agent or workflow" advice, plus a map of official notebooks by blueprint skill |
| `claude_api_basics_script_course.py` | Guided, runnable tour of the Messages API, one lesson per request field |
| `basic_claude_api_stuff.py` | Minimal `uv run` smoke test for your API key |
| `request-shapes-tokens.html` | Calculator: same tokens, different bill per request shape |
| `research/` | Sourced research notes: exam guide v1.0, community resources, prompt-as-policy, November 2026 platform changes, and `05-exam-guide-v1.1.md` (what v1.1 changed), with the official v1.1 PDF saved as `exam-guide-v1.1.pdf` |
| `research/03-prompt-as-policy.md` | Why prompt rules aren't controls |

## Schedule (120 min)

| Segment | Time | Exam domains |
|---|---|---|
| 1. The exam and the blueprint | 15 min | All |
| 2. API mechanics, integration, model choice | 35 min | D2 (20%) + D5 (12%) |
| 3. Agents, tools, and MCP | 30 min | D1 (17%) + D8 (10%) |
| 4. Prompting, context, evaluation, security, Claude Code | 30 min | D6 (15%) + D4 (10%) + D7 (8%) + D3 (8%) |
| 5. Readiness map and study plan | 10 min | All |

## Exam at a glance

Exam code CCDV-F · 70 items, 60 scored and 10 unscored (not identified) · 120 minutes · scenario-based multiple choice; each item says how many options to select · scaled score 720/1,000 to pass; the score report adds percent correct per domain · $125 · Pearson VUE (online or test center) · valid 12 months, free on-time renewal · no prerequisites. Registration requires a Claude Partner Network organization email.

## Official resources

- [Exam Guide v1.1 (PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf): for exams from 7 Dec 2026; 8 weighted domains, 24 named skills, 3 sample questions
- [Exam Guide v1.0 (PDF)](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542875%2FClaude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf): for exams before 7 Dec 2026; 25 weighted skills
- [Official prep path](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations) (Partner Academy): five lessons, about 13 hours
- [Certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications)
- [Claude API docs](https://platform.claude.com/docs) · [Claude Code docs](https://code.claude.com/docs) · [MCP docs](https://modelcontextprotocol.io)
- [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) · [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) · [anthropics/skills](https://github.com/anthropics/skills)

## Community resources

Spot-checked against current docs in November 2026. Community material is unofficial; verify anything that disagrees with the docs.

| Resource | What it offers |
|---|---|
| [vkorost/claude-certified-developer-guide](https://github.com/vkorost/claude-certified-developer-guide) | 23-chapter study book by a candidate who passed; every claim cites the docs; trap tables per chapter; written Sept 2026, before the 5.5 models: ch. 9's forced `tool_choice` advice now returns 400 on Opus 5.5, Sonnet 5.5 and Fable, and ch. 3's prefill paragraph is obsolete |
| [preporato/claude-certification-guide](https://github.com/preporato/claude-certification-guide) | CCDV-F guide plus 30 questions with per-option explanations, including multiple response |
| [gwythyr/ccdv-practice-exam](https://github.com/gwythyr/ccdv-practice-exam) | 53-question interactive practice exam with a "why not" for every distractor (v1.0 length and weights) |
| [asampath1/myClaudeLab](https://github.com/asampath1/myClaudeLab) | Per-domain question sets, labs, and a 53-item mock from a candidate who scored 896 (v1.0 length and weights) |
| [chittychat-studio/ccdvf-course](https://github.com/chittychat-studio/ccdvf-course) | Runnable code for a 9-episode CCDV-F video series |
| [kuljotSB/Claude-Certified-Developer-CCDV-F](https://github.com/kuljotSB/Claude-Certified-Developer-CCDV-F) | Lab notebooks: Messages API, batches, structured outputs, MCP, Agent SDK |

Watch out for older question banks that key forced `tool_choice`, assistant prefill, or `budget_tokens` as correct answers. Current models return a 400 for prefill and `budget_tokens`; forced `tool_choice` returns a 400 on Opus 5.5, Sonnet 5.5 and Fable (Haiku 5.5 still accepts it).

## Before the session

1. Clone this repo.
2. Skim the official exam guide.
3. Optional: an Anthropic API key and the SDK (`pip install anthropic` or `npm install @anthropic-ai/sdk`; use pip 26.2.2 or newer, which drops the compromised emSign CA) for the exercises.
4. Optional: Claude Code, to follow the configuration segment hands-on.

Practice questions are original and are not drawn from the live exam, except the official samples quoted from the public exam guides. Platform facts (models, pricing, feature availability) were checked against Anthropic's documentation in November 2026 and will change; the exam tests the reasoning, not the version numbers.
