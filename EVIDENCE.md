# Evidence — research, signatures, and how to verify

## 1. The signatures (SHA-256)

The archive is my official Claude.ai data export, requested from Anthropic and downloaded on **1 January 2027**. Its four files, with sizes and SHA-256 hashes:

| File | Size (bytes) | SHA-256 |
|---|---|---|
| conversations-000.zip | 34,682,610 | `26671b1c8160ba22f9d342bc9644db8aad70e833c5a83942726767b0c45390d3` |
| projects-000.zip | 9,330 | `bc5da60a2c5c607f7ba84c0eef3da8f4e0c888f20978e57a98e45296578bdfd9` |
| reflections-000.zip | 423 | `711c1645205285f2c0abb65bf3b22e32a5a1c25ca39ce807909abb63db11ed50` |
| light_metadata-000.zip | 3,454 | `cc7f55ade36462d1dfa95a71ab1711bebaaa8ed8b99f19d9fddb08f8e36adb23` |

Inside the project itself, the frozen detector carries its own signature: **RULESET_HASH** `e7c1220fada209188f6c7d347bdb974763cd36be887540f699641b10ae65b204` (see `project/CLAUDE.md`). The hash identifies the frozen ruleset; the ruleset itself is not published here.

The commit history of this repository is the public timestamp of this publication (1 January 2027).

### How to verify
- Quotes and dates from my chats come from `conversations.json` inside `conversations-000.zip`; the dated chat quotes were checked against the source messages, and quotes written in Arabic are given in translation. Project dates come from `projects-000.zip`, and GitHub dates and counts from my GitHub record.
- Anyone who obtains the export files can recompute the SHA-256 hashes and confirm they match the table above, byte for byte.
- The raw export is not published: it contains my family's private life beyond Nova. The full Nova chats can be shown to any serious reviewer on request.

## 2. The research — Anthropic's publications (verified)

Each item below was checked against Anthropic's own pages:

- **4 Jun 2026** — "When AI builds itself" (Anthropic Institute), on AI already speeding up AI development and the prospect of recursive self-improvement: https://www.anthropic.com/institute/recursive-self-improvement
- **22 Oct 2026** — Formal verification research: using Claude to make formal software verification feasible at a much larger scale: https://www.anthropic.com/research/formal-verification
- **10 Dec 2026** — Anthropic Institute working paper on recursive self-improvement (RSI Working Paper 2026-04): https://www.anthropic.com/research/working-papers
- **17 Dec 2026** — Rattle released: a language for end-to-end program verification: https://github.com/anthropics/rattle

## 3. The comparison — my dated record vs. their publication

| Theme | My dated record (from the export) | Anthropic's publication | Days between |
|---|---|---|---|
| Self-building system | 1 Apr 2026 — goals in my own words | "When AI builds itself", 4 Jun 2026 | 64 |
| Self-building system | 29 Apr 2026 — definition in my own words | "When AI builds itself", 4 Jun 2026 | 36 |
| Self-improvement architecture | 7–14 May 2026 — Nova Brain OS review (directed) | "When AI builds itself", 4 Jun 2026 | 21–28 |
| Formal trust platform | 19 Jun 2026 — platform design (directed) | Formal verification research, 22 Oct 2026 | 125 |
| Reflexive self-improvement | 15 Jun 2026 — design document (directed; 16 Jun in Brussels) | RSI working paper, 10 Dec 2026 | 178 |

*Notes on the table: the two "own words" rows are my 1 April reply in a chat about the WeNova app and my 29 April definition of a trading system — full context is in the README timeline. The "formal trust platform" row lines up my platform design with Anthropic's verification research by date and theme only; they are different works.*

## 4. In fairness — what this evidence does NOT show

- None of Anthropic's publications mention Nova or me.
- The general concepts are older than both of us: recursive self-improvement dates to I. J. Good (1965); error-learning loops appear in public research (e.g., Reflexion, 2023); Anthropic itself wrote about agent memory before my chats.
- Some formulations in my chats were first suggested by the assistant, or came from plans and replies I relayed and adopted (including a ChatGPT plan). Where that is the case, the timeline in the README says so, item by item.
- No evidence available to me shows a channel by which Anthropic took anything from my chats. What the record does show is: **the design family was documented, under my direction and partly in my own words, on Anthropic's own platform, before the related publications — in most cases by months; in one case (Brain OS) by three weeks.** That is the fact pattern behind my questions — nothing more, and nothing less.
