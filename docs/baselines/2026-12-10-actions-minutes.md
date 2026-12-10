# GitHub Actions minutes — baseline and savings plan (2026-12-10)

Measured 2026-12-10 16:30 UTC from the GitHub API: every workflow run created since 2026-11-01 in the 16 repos that have runs (2,358 runs), every job timed. The account billing API is not reachable from cloud sessions, so billed minutes are reconstructed the way GitHub bills them: per job, rounded **up** to the whole minute, Linux ×1. Public repos (torrons) are free. Jobs that never started (0 steps, the billing block of 12-07 and 12-09) are excluded. Scripts: `collect.py` and `analyze.py` in the sites project files, `ci-minutes/scripts/` (re-run them for the next baseline; never overwrite this file).

## The numbers

| | November (full month) | December 1–10 |
|---|---|---|
| Billed minutes | 3,493 | 3,871 |
| GitHub Pro quota | 3,000 | 3,000 |
| Jobs | 927 | 2,437 |
| Jobs under 1 minute (billed as 1) | 404 | 1,887 |
| Minutes lost to rounding up | 512 | 1,667 |

December's pace is ~12,000 min/month. Most of it came on two days of mass PR work (12-02: 1,906; 12-04: 1,292), but November alone, a normal month, already ran over the quota.

### Where December's minutes went (billed, overlapping categories)

| Bucket | Billed min | What it is |
|---|---|---|
| Branches `claude/*` | 1,792 | Every push to an agent PR reruns full CI |
| `security.yml` (6 site repos + fontes) | 965 | 3 jobs of ~20 s each = 3 billed min per run; runs on PR **and again** on the merge push |
| Branches `renovate/*` | 710 | Separate PRs per dependency, each rebased and re-tested repeatedly |
| Full CI rerun on push to `main` | 650 | Same tree the PR already tested |
| fontes-antiquae Docker build on PRs | 369 | 9.6 min image build on every PR push |
| infra / torrons-infra `lint.yml` | 152 | 31 real minutes, split into tiny jobs |
| Schedules (backups, publish, health, refresh) | 84 | Fine as is |

Top single jobs: yodidac `ci` 742, fontes `Docker Build` 484, yodidac `semgrep` 438, fontes `Test` 265, posteguillo `build` 198, nathan `fast` 163.

## Savings plan (no check is dropped)

Every scanner, test, build and deploy keeps running before code reaches production. The plan removes duplicate runs and rounding waste.

| # | Change | Repos | Est. saving (Dec pace, 10 days) |
|---|---|---|---|
| S1 | `security.yml`: run gitleaks + OSV + semgrep as steps of **one** job (same scanners, same blocking) | 6 sites + canonical in renovate-config | ~450 |
| S2 | `security.yml`: drop the duplicate scan on push to `main`; keep PR scan + weekly full-history scan. Direct pushes that skip a PR (scheduled data-refresh bot commits, docs pushes) are then covered by the weekly scan, a gap of up to 7 days; requiring PRs on `main` would close it but breaks the bots, so it is not proposed | same | ~250 |
| S3 | Renovate: one weekly window, group non-major updates into one PR per repo, `rebaseWhen: conflicted`, cap open PRs | renovate-config presets (+ nathan: move off Dependabot version updates) | ~500 |
| S4 | Agent PRs: open as **draft**, CI skips drafts, agents run the local gate first and mark ready once → one CI run per PR instead of one per push. `cancel-in-progress` everywhere (missing in tender, kobo, infra, torrons-infra lint) | all repos with PR CI | ~700 |
| S5 | Push to `main`: skip test suites when the merged tree equals the PR head that already passed (yodidac already does this); build + deploy still run | posteguillo, didacperezescrich, krtffl.dev, fontes, strength, nadie-sabe-nada | ~300 |
| S6 | fontes-antiquae: Docker image build only on `main`/tags, not on every PR push | fontes-antiquae | ~370 |
| S7 | `lint.yml`: merge tiny jobs into one | infra, torrons-infra | ~100 |
| S8 | Fix red CI that Renovate keeps re-running (mojodojo `test`, casahouse `test` fail on almost every run; mojodojo `nightly` runs on PRs) | mojodojo, casahouse | small now, stops churn |
| S9 | `paths-ignore` for docs-only changes on every CI (yodidac, krtffl.dev, posteguillo already do) | la-ruina, nadie-sabe-nada, didacperezescrich, tender, casahouse | small |

Estimated total: ~2,600 of 3,871 billed minutes (~65%). Applied to November, a normal month lands around 1,300–1,500 minutes, well inside the 3,000 quota with room for heavy weeks.

## Considered and not recommended now

- **Self-hosted runner on Hetzner** (free minutes; GitHub postponed its planned $0.002/min self-hosted fee). Costs ~€4–5/month for a box, plus upkeep, and puts deploy tokens on a machine we run. Not needed if S1–S9 land; revisit if a month still runs over.
- **Making repos public** (public repos run free): only torrons is public today. The others are private by choice; not proposed.
- **Paying overage**: Linux minutes cost less from 2026-01-01 (GitHub cut hosted-runner prices up to 39%). At December's pace the overage would be tens of dollars a month; after the plan, expected ~0.

Sources: [GitHub changelog, Actions pricing update](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/), [GitHub: 2026 pricing changes for Actions](https://resources.github.com/actions/2026-pricing-changes-for-github-actions/).

## Follow-up

- Re-measure on 2026-12-17 and 2027-01-05 with the scripts and add a new dated file.
- Status of each change lives in the ledger below, updated as PRs merge.

Approved by dídac 2026-12-10 ("apply all S1–S9"). What shipped after two independent review rounds:

| # | Outcome |
|---|---|
| S1 | Done: one scan job in the ten repos that carry the shared `security.yml` (canonical in renovate-config). Semgrep marks the checkout as git safe.directory. |
| S2 | Done: no push-to-main re-scan; weekly full-history scan stays. |
| S3 | Changed: the presets were already weekly and grouped. `updateNotScheduled: false` was tried and reverted, because it would also confine automerge and lockfile maintenance to the Monday window. nathan's Dependabot is now grouped to ~2 PRs a week. Renovate's cost falls through S1, S2 and S4 instead. |
| S4 | Done in every repo with PR CI, the security scan included. Drafts run nothing; marking a PR ready runs every check before merge. |
| S5 | Done where it pays: posteguillo, fontes-antiquae (Test), strength; yodidac already had it. It was dropped from nadie-sabe-nada after review, because its skip trusted another workflow's check. It was not added where tests take under 30 s. |
| S6 | Reduced: the fontes image build and trivy scan still run on PRs that change an image input, because Renovate automerges those and release.sh does not check CI. Drafts skip it. |
| S7 | Done: infra and torrons-infra lint is one job. torrons-infra no longer runs twice per PR push. |
| S8 | mojodojo: the real failure was a sentry-go v0.50 test (fixed); the tenant-isolation suite stays a PR gate. casahouse: Renovate's npm 12 broke `npm ci` (pinned to npm 10); its Renovate PR still needs an auth0 code change (open). Most December "failures" were jobs blocked by billing, not red tests. |
| S9 | Done, except where a gate reads docs (didacperezescrich re-includes them; casahouse re-includes CHANGELOG_PUBLIC.md). |

Because S3 and S6 shrank, expect somewhat less than the ~65% first estimated. Re-measure on 2026-12-17 and 2027-01-05.
