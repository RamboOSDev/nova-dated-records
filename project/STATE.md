# Nova — Current State (2026-05-23)

## Where we are
Stage 1 — Capture environment fix in progress.

## What's done
- [x] V0.3 detector frozen (RULESET_HASH = e7c1220f...)
- [x] Pre-registration v1.2 frozen
- [x] 4 projects selected (WellFit excluded, I6 fixed)
- [x] ACL fidelity fixed in vanilla-PG env (_acltest = true/true/false)
- [x] §10 amendment: N=5→4, I6 corrected

## Gated (pending)
- [ ] Migration apply-success fix (switch to faithful Supabase replay)
  - Current: 70-88% failure. Target: ≥95% for admissibility.
- [ ] Re-verify ACL probe in faithful env
- [ ] Re-capture with faithful env
- [ ] OPERATIONALIZATION-ADDENDUM for review
- [ ] Green light for #2 ∥ #3

## Next (after gate)
- [ ] Run #2 (Detector) and #3 (Blind Labeler) in parallel
- [ ] Run #4 (Inspector) after both complete
- [ ] Publish Trust Receipt

## Key decisions
- N=4 (complete-population; seed vacuous)
- I6: SPDX/OSI-recognized license required
- Admissibility: ≥95% migration apply-success
- Supabase CLI preferred; supabase/postgres image fallback

## Key files
- Pre-Registration v1.2 (frozen) — ⚠ MUST BE STORED IN REPO
- Detector: checker-v3-effective.cjs, checker-v2.cjs, derive-policy-infra.cjs
- Capture: 03-capture-effective-state.sh
- Selection: 02-select.cjs, 02-selected.json
- Amendment: TRUST-RECEIPT.md §10
