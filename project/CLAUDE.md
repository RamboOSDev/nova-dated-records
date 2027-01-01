# Nova Project — Claude Code Agent Instructions

## Project identity
Nova inspects authorization logic in Supabase applications.
Core detector: `rls-definer-authz-checker` (V0.3, frozen).

## Methodology (inviolable)
- Verify → Measure → Fix → Re-Verify
- No claims without measured precision/recall
- False positives published, not hidden
- No shipping before out-of-sample generalization proven
- Trust Receipt is the product; honesty is the moat

## Current phase
Stage 1 — Capture environment fix (migration apply-success).
Phase 2 (out-of-sample validation) is gated behind this fix.

## Assembly line roles
- CC #1 (Engineer): Enumeration, selection, sandbox, capture.
  NO detector, NO labeling, NO kickoff of #2/#3.
- CC #2 (Detector): Frozen V0.3 on captures. Track A — SEALED.
- CC #3 (Blind Labeler): Labels from captures only. Track B — SEALED.
- CC #4 (Inspector): Unseals, matches, computes, Trust Receipt.

## Key rules
- Pre-registration v1.2 frozen.
- RULESET_HASH: e7c1220fada209188f6c7d347bdb974763cd36be887540f699641b10ae65b204
- Pre-reg v1.2 ≠ STAGE0-PACKET.md. Store pre-reg as hashed file in repo.
- .repovaccine/ = live Nova lab. opencode-lab-output/ = WeNova docs only.

## Current blockers
- Migrations 70-88% failure with vanilla postgres.
  Fix: faithful Supabase replay (Supabase CLI or supabase/postgres image).
- I6 corrected: NOASSERTION ≠ license. WellFit excluded, N=4.

## Communication
Direct. No preamble. No disclaimers. Technical precision. Admit uncertainty.

Current state: @STATE.md
