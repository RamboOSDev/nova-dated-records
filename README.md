# Nova — Dated Records (Public Archive Page)

**What this is.** In my Claude.ai chats between February and August 2026, I set goals — in my own words — for a system I called **Nova**: a system that builds and improves itself, learns from its mistakes, audits itself, and works under a human gate. (A persistent memory file was also part of the design — first suggested by the assistant.) I directed its design across many dated sessions.

Between June and December 2026, Anthropic published work on related themes: recursive self-improvement, AI speeding up AI development, and formal software verification with Claude. None of those publications mention Nova or me.

**I am not claiming theft.** I am publishing dated records, the overlap in topics and timing, and my questions — and letting readers judge.

## The archive

On **1 January 2027** I exported my data from Claude.ai using Anthropic's official export tool (account: Amro Abu Raida). The export contains four files:

| File | Size | SHA-256 |
|---|---|---|
| conversations-000.zip | 34,682,610 bytes | `26671b1c8160ba22f9d342bc9644db8aad70e833c5a83942726767b0c45390d3` |
| projects-000.zip | 9,330 bytes | `bc5da60a2c5c607f7ba84c0eef3da8f4e0c888f20978e57a98e45296578bdfd9` |
| reflections-000.zip | 423 bytes | `711c1645205285f2c0abb65bf3b22e32a5a1c25ca39ce807909abb63db11ed50` |
| light_metadata-000.zip | 3,454 bytes | `cc7f55ade36462d1dfa95a71ab1711bebaaa8ed8b99f19d9fddb08f8e36adb23` |

`conversations-000.zip` holds 115 conversations (220 MB of JSON uncompressed), spanning 12 February – 9 August 2026. The 15 chats with Nova in the title were created between 12 February and 6 August (last message 9 August); two of them are empty.

The raw export is **not** published here: it contains my family's private life far beyond Nova. The hashes above identify the exact export files; anyone I share them with can check them, and the full Nova chats can be shown to any serious reviewer on request.

## Timeline (all dates from the export itself)

- **19 Mar 2026** — A persistent memory file for Nova is first discussed in my chats. *Accuracy note: the assistant suggested it first.*
- **1 Apr 2026** — My own words (Arabic): a system that "builds itself… studies where it stands, proposes how to grow, develops itself and applies it." *Context: my reply to an idea Claude had proposed minutes earlier, in a chat about the WeNova app; the words themselves describe a self-building system.*
- **6 Apr 2026** — The design adds learning from mistakes. *Part of the wording came from a status report I uploaded and Claude's reply to it, which I adopted.*
- **29 Apr 2026** — My own words, about a trading system: a "self-building" system that "reads the markets, tries new strategies, keeps what works, drops what fails, without my intervention." The same day: nova-truth with a proof chain (proof_chain). *The proof_chain plan came from a ChatGPT plan I brought; Claude kept it in its replies.*
- **4 May 2026** — "Nova must audit Nova" — a self-audit requirement, in a discussion about checking code engines. *Wording adopted from Claude's replies.*
- **7–14 May 2026** — Architecture review of Nova Brain OS, directed by me. *The Pattern Library idea was first suggested by the assistant, on 2 May; I do not claim it. These were reviews I requested; part of their text came from prompts I uploaded.*
- **13 Jun 2026** — Nova Mind blueprint, directed by me.
- **15 Jun 2026** — "Reflexively self-improves: Not just learning new rules — improving its own encoder, prover, and repair engine based on what it encounters." *(Export timestamp 22:05 UTC — early 16 Jun in Brussels; the same brief was pasted in three chats.)*
- **16 Jun 2026** — A "lesson library": a structured memory of every mistake Claude made and its fix, loaded at session start.
- **19 Jun 2026** — Nova formal trust platform, proposed to Claude: mining, synthesis, validation against a firewall, and a human gate. *Its own text notes the miner and synthesizer were designed but not yet built.*

## Anthropic's later publications

- **4 Jun 2026** — "When AI builds itself" (Anthropic Institute): AI speeding up AI development; the prospect of recursive self-improvement. (https://www.anthropic.com/institute/recursive-self-improvement)
- **22 Oct 2026** — Formal software verification with Claude at larger scale. (https://www.anthropic.com/research/formal-verification)
- **10 Dec 2026** — Working paper on recursive self-improvement. (https://www.anthropic.com/research/working-papers)
- **17 Dec 2026** — Rattle released: a language for end-to-end program verification. (https://github.com/anthropics/rattle)

## In fairness

None of Anthropic's publications mention Nova. Their focus differs: research speed and economics, and software verification — not the system design in my chats. Ideas like AI memory and self-improvement also have public prior art (e.g., I. J. Good, 1965; Reflexion, 2023). What lines up is the **topics and the timing**, documented above from records on Anthropic's own platform.

## My questions

1. Can ideas from Claude.ai chats ever influence research directions?
2. How are users' design ideas handled?

I would welcome an answer.

— Amro Raida (@amroaburaida), 1 January 2027

## Repository contents

- [PROJECT.md](PROJECT.md) — the Nova project itself: the work, its own files, and what happened to it.
- [EVIDENCE.md](EVIDENCE.md) — the research, the signatures (SHA-256), the comparison table, and how to verify.
- [project/CLAUDE.md](project/CLAUDE.md) and [project/STATE.md](project/STATE.md) — the project's own files, verbatim from the export (23 May 2026).
