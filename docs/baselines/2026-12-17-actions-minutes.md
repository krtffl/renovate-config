# GitHub Actions minutes: re-measure, 2026-12-17

Previous baseline: [2026-12-10-actions-minutes.md](2026-12-10-actions-minutes.md).
Measured 2026-12-17 ~09:05 UTC with the same scripts and method: every run since
2026-11-01 in 16 repos, each job billed as its duration rounded up to a whole
minute (Linux ×1), jobs with 0 steps excluded, public `torrons` billed at 0.

## What happened between the two measurements

The account-level billing stop that began on 2026-12-07 lasted until
**2026-12-17 ~08:25 UTC**. From 2026-12-10 (after the savings PRs merged) to that
time, 985 jobs were refused with 0 steps and almost nothing ran. A week-on-week
comparison of totals is therefore not meaningful yet; the comparison below is per
run, from the first ~35 minutes after Actions came back.

| Window | Billed min | Jobs that ran |
| --- | ---: | ---: |
| 2026-12-01 → 12-09 (before the change) | 4,642 | 2,310 |
| 2026-12-10 → 12-17 08:25 (mostly 12-10, before merge; then blocked) | 778 | — |
| 2026-12-17 08:25 → 09:05 (Actions back) | 150 | 60 |

Of those 150 minutes, 130 came from `claude/*` PR branches (one batch of PRs
pushed to ~13 repos, most of them twice), 17 from `main`, 3 from `renovate/*`.

## Security scan cost per run (the main change, S1)

Average billed minutes per `security.yml` run, before (Nov 1 → Dec 9) and after
the one-job layout:

| Repo | Before | After (n) |
| --- | ---: | ---: |
| krtffl.dev | 3.0 | 1.0 (2) |
| la-ruina | 3.1 | 1.8 (5) |
| nadie-sabe-nada | 3.0 | 1.2 (5) |
| posteguillo_imperator | 3.0 | 1.3 (3) |
| yodidac | 8.2 | 7.0 (1) |
| didacperezescrich | 3.1 | 3.0 (2) — change not pushed yet, still three jobs |

So the per-run saving is about 55–65% on the small site repos, as planned.
Sample sizes are small; re-measure on 2027-01-05.

## Checks still doing their job

- **semgrep scans real files** in the new docker layout (the `safe.directory` fix
  works): la-ruina 181 files, kobo 174, mojodojo 1,013, all with 1,074 rules.
- **osv-scanner now fails on most PRs because of real new advisories** published
  while Actions was stopped, not because of the workflow. Examples: la-ruina
  `css-what` 6.2.2/7.0.0 → 8.1.0 (3 medium); mojodojo `klauspost/compress`
  1.19.1 → 1.20.2 (high), `otel/trace`, `x/net`, `disintegration/imaging` (no fix).
  These need dependency updates in each repo.
- gitleaks: no leaks found in the runs checked.

## Open

- didacperezescrich: the change still waits for the owner's local push
  (`main` last moved 2026-12-09).
- nathan #12: required check `fast` re-run 2026-12-17 now that Actions runs.
- Biggest remaining lever, unchanged from the 12-10 baseline: agent PR branches.
  Push once per PR after local gates, keep PRs draft while iterating.
