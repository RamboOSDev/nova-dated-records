# The Nova Project — the work itself, and what happened to it

## What Nova is

Nova grew in two connected strands in my work between February and August 2026. (In my GitHub family, "Nova" names this system and scanner work; "WeNova / WINOVA" names a separate contests platform. Both appear in the family count below.)

**Strand 1 — the self-improving system (design).** In my Claude.ai chats I set the goals, in my own words, for a system that builds and improves itself, learns from its mistakes, audits itself, and works under a human gate. (A persistent memory file was also part of the design — first suggested by the assistant — and the proof-chain plan came from a ChatGPT plan I brought, which Claude kept in its replies.) I directed this design across dated sessions from March to June 2026 (see the timeline in the README). This strand exists as dated design documents, instructions and reviews inside the export — it was never shipped as a running product, and I do not present it as one.

**Strand 2 — the working scanner (built).** Nova also became a concrete tool: a checker that inspects authorization logic in Supabase applications (`rls-definer-authz-checker`). Its working files live in my Claude.ai project "Nova." (created 23 May 2026) and are published verbatim in this repository. Note that these two files document the scanner strand:

- [`project/CLAUDE.md`](project/CLAUDE.md) — the project's agent instructions: identity, methodology ("Verify → Measure → Fix → Re-Verify", "No claims without measured precision/recall", "False positives published, not hidden"), the four-role assembly line (Engineer / Detector / Blind Labeler / Inspector), and the frozen ruleset hash.
- [`project/STATE.md`](project/STATE.md) — the project's own state file, dated 23 May 2026: what is done, what is gated, and the decisions taken.

## The project's own signature

The frozen detector carries a cryptographic signature inside the project files:

- **RULESET_HASH (V0.3, frozen):** `e7c1220fada209188f6c7d347bdb974763cd36be887540f699641b10ae65b204`
- **Pre-registration v1.2: frozen** (stored as a hashed file, per the project rules).

The hash identifies the frozen ruleset; the ruleset itself is not published here.

## What happened to the project

- **23 May 2026** — Detector V0.3 frozen; pre-registration v1.2 frozen; four test projects selected. Work stood at **Stage 1**: fixing the capture environment (migrations failing 70–88% on vanilla Postgres; the fix — faithful Supabase replay — identified but not yet applied). Phase 2 (out-of-sample validation) was gated behind that fix, and the Trust Receipt was not yet published.
- **2026** — The scanner strand continued in public on GitHub: `nova-scan` — "Security scanner for AI-generated code (Cursor, Lovable, v0, bolt)" — with a public landing page (`nova-scan-landing`).
- A private `nova` repository (per my archived GitHub record) describes itself as a "development preview: verified runtime, offline model tools, and experimental orchestration. No trained weights."
- The wider Nova/WeNova family on my GitHub totals **20 repositories and 4,633 commits** (my archived record, 31 Dec 2026; most of these repositories are private, so readers cannot verify this count — it is stated from my own record).
- The self-improving-system design (Strand 1) was **not** turned into a running product by me. Its complete record is the dated chats in the export — which is exactly why the dates matter.

## Why this page exists

Between June and December 2026, Anthropic published work on related themes — the themes the design strand is about. The records, the research comparison and my questions are in the [README](README.md) and [EVIDENCE.md](EVIDENCE.md).
