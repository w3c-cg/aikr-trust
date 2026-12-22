# Review triage — every comment in `w3c-cg/aikr#43`

This package was reviewed in `w3c-cg/aikr#43` between 2026-11-23 and 2026-12-08. That thread
produced 29 comments. This file accounts for all of them, in four groups. Nothing is dropped
silently; where a comment was not adopted, the reason is stated instead of a verdict on the
reviewer.

## 1. Adopted — the change is in this package

| Comment | Reviewer | What was asked or found | State in this package |
| --- | --- | --- | --- |
| Collapse `could-not-determine` into explicit outcomes (2026-11-23) | `zambodotdev` | The single indeterminate outcome hides different situations | Four non-pass outcomes now exist (`record-unresolved`, `absent`, `check-incomplete`, and the unresolved-lineage code), see `CONFORMANCE.md` |
| `absent` should not be `check-incomplete` (2026-11-24) | `zambodotdev` | A record that declares no scope is not an incomplete check | D03 reports `absent` with `NO_DECLARED_SCOPE` |
| `SHA256SUMS` names a removed file (2026-11-27) | `zambodotdev` | `sha256sum -c` exited non-zero: 143 of 144 | `policy.json.bak` no longer named; 143 lines, 143 files, `sha256sum -c` exits 0 at that head |
| `make_sums.py` not portable (2026-11-27) | `zambodotdev` | Absolute paths in the generator | Generator rewritten portable |
| Two overlapping branches, one reviewable line (2026-11-27) | `zambodotdev` | Reviewing two lines at once is unreviewable | Merged; one branch |
| Mutation survivors on `check.mjs` L123 (2026-11-28) | `zambodotdev` | Two survivors reproduced site for site | The defect was in the **oracle**, not the checker: the cross-check compared verdicts, not per-check results. Fixed; 40 mutants, 28 killed, 0 survived |
| Define "oracle", "receipt", "mutation" (2026-11-28) | reviewer via thread | Terms used without definition | Defined in `CONFORMANCE.md` |
| Header and outside-runs table stale (2026-11-29) | `bigblackcoder` | Header named `ec2e949` as head; sums row 158; outside-runs table ended at `3b683a1`; Brennan's row missing | Header now names `b533f05`; sums row states 158 at `b533f05` and 154 at `ec2e949`; Brennan's `ec2e949` row added |

## 2. Outside reruns — evidence, not opinions

These are third-party reruns of **our two implementations**, fetched as anonymous tarballs of a
named commit, with nothing cached. They are recorded because they happened, and they are
recorded as reruns — not as an independent implementation and not as an endorsement.

| Date | Who | Head | What recomputed |
| --- | --- | --- | --- |
| 2026-11-27 | `zambodotdev` | `365a052` | 143/143 `sha256sum -c`; `check.py` 122 rows; `crosscheck` 0 divergences |
| 2026-11-28 | `zambodotdev` | `3b683a1` | 149/149; signature Good; policy digest unchanged; mutation 35/35 and 40 reproduced site for site |
| 2026-11-28 | `zambodotdev` | `ec2e949` | 154/154; signature Good; policy digest unchanged |

A return run also exists in the opposite direction: the submitter cloned
`gitlab.com/rambozambodotdev/zambo` at `a1e8eab` and ran `python conformance.py` (rc 0,
143 vectors / 146 checks). It is recorded in the thread, not in this package's evidence table,
because it is the submitter's run on someone else's corpus.

## 3. Self-corrections — kept on the record

| Date | Correction |
| --- | --- |
| 2026-11-28 | The CI workflow has **five** jobs (`selftest`, `parity`, `digest`, `sums`, `mutation`), not "four gates plus two report-only jobs" |
| 2026-11-28 | The "oracle" is the comparison program, not the checker under test; the mutation-survivor defect was in the ruler |

Both corrections are quoted in the thread and are not retro-edited here.

## 4. Not adopted, and why

| Comment | Reviewer | Reason not adopted |
| --- | --- | --- |
| Ship a repository-wide CI workflow with this work (in `aikr#43` it was included) | — (raised by the maintainers' close note) | The maintainers asked that a check workflow be proposed separately, and that this package be the folder only. The workflow is therefore out of scope here by instruction, not by disagreement |
| Keep `krt-shapes.ttl`-side changes alongside (adjacent to `#15`) | — | Belongs to `#15`'s subject, not this package; `#15` was closed for its own reasons |

## 5. What this triage does not claim

- It does not claim the reviewers agreed with the package. Two of them reviewed it closely; that
  is not the same as consensus.
- It does not claim the outside reruns make the package independently implemented. The intake
  table in `CONFORMANCE.md` is still empty, and that empty row is the honest state.