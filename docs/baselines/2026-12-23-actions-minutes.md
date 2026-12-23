# Actions minutes baseline, 2026-12-23

Third reading after [2026-12-10](2026-12-10-actions-minutes.md) and
[2026-12-17](2026-12-17-actions-minutes.md). Written because December reached
the $30 December budget (3,000 included + 5,000 bought = 8,000 minutes) and
GitHub has refused every private-repo job since about 2026-12-19.

## Method

Same as before, from per-job timings in the Actions API (read-only; no run was
started). Each job is rounded up to a whole minute; Linux ×1. Jobs with zero
steps (refused by billing) are excluded. torrons and renovate-config are public
and free. Scripts: `ci-minutes/scripts/collect-2026-12.py` and
`analyze-2026-12.py` in the project files. All 22 repos the account owns were
read, by creation day, 2026-12-01 → 2026-12-23.

Cross-check: this method gives **8,189** for December. GitHub's billing page
showed 8,357 Linux minutes, less 222 in torrons = 8,135. The two agree within
1 %.

## Where December went

| period | billed min | what it was |
| --- | ---: | --- |
| 12-01 → 12-06 | 3,904 | before the 12-10 savings; 12-02 (1,904) and 12-04 (1,302) were agent merge waves |
| 12-07 → 12-16 | 20 | billing stop, nothing ran |
| 12-17 | 2,787 | catch-up after the stop ended at 08:21Z |
| 12-18 | 1,330 | catch-up continued |
| 12-19 → 12-21 | 148 | Renovate only, until the budget ran out |

**Four days (12-02, 12-04, 12-17, 12-18) used 7,323 of 8,189 minutes (89 %).**
On ordinary days the account used 40-190 minutes.

### After the 12-17 rules (12-17 → 12-23: 4,265 min)

| source | min |
| --- | ---: |
| agent PR branches (`claude/*`) | 2,091 |
| Renovate branches | 1,475 |
| pushes to main | 646 |
| schedules, dispatch, dynamic | 53 |

By repo: mojodojo 1,549 · yodidac 926 · fontes-antiquae 703 · casahouse 257 ·
posteguillo 246 · nathan 150 · nadie-sabe-nada 118 · the rest under 100 each.

## The two causes

### 1. Renovate re-runs CI every time main moves

`automerge.json` sets `rebaseWhen: "behind-base-branch"`. Every merge to main
rebases every open Renovate PR in that repo, and each rebase runs the full PR
CI again. Renovate's default `updateNotScheduled: true` lets this happen on any
day, not only in the Monday window. With many agent merges landing on 12-17 and
12-18, Renovate PRs were re-tested over and over:

| repo · branch | CI runs 12-17 → 12-19 |
| --- | ---: |
| mojodojo · `renovate/gomod-non-major` | 36 |
| mojodojo · `renovate/github.com-auth0-go-auth0-3.x` | 30 |
| mojodojo · `renovate/docker-non-major` | 22 |
| fontes-antiquae · `renovate/cargo-non-major` | 18 |
| yodidac · `renovate/npm-non-major` | 16 |

228 Renovate runs in three days. mojodojo alone: 103 runs, 733 minutes (its PR
CI is test + integration + image build + security, about 7 minutes a run).

No main ruleset requires a branch to be up to date (`strict` is off on every
repo), so these rebases are not needed for merging. The merged tree is still
tested again on main.

### 2. Agent PRs that did not follow the one-run rule

The rule (draft until the review is clean, then one CI run) was approved at
12:31Z on 12-17. After 13:00Z agent branches still ran 127 PR runs (811 min).
Most came from one task, the ast-grep/jscpd rollout: yodidac #374, mojodojo #104
and fontes-antiquae #101 were opened as ready PRs at 11:29Z and pushed to
about 19 times each until they merged at 15:30Z. Six mojodojo test PRs
(#106-#111) from the same task were also opened as ready PRs. Every push to a
ready PR runs full CI.

## What changes before 2027-01-01

1. **Renovate: rebase only when a branch conflicts** (`rebaseWhen: "conflicted"`
   in `automerge.json`). This removes the re-test on every main merge. Cost: a
   Renovate PR can merge while behind main. Main's own CI still tests the merged
   tree, as it does today. renovate-config is public, so the change costs no
   Actions minutes.
2. **The minutes watch goes back to the $5 ceiling** (3,830, warning at 2,681)
   when the budget returns to $5. web-blueprint #23 set it to 8,000 for
   December's $30 budget.
3. **The one-run rule is checked, not trusted.** Each thread opens its PRs as
   drafts. A PR opened ready is converted to draft before its next push.
4. **No catch-up burst on 1 January.** In order: one deploy run per site repo
   first; then held PRs at most one repo per day; Renovate and lockfile
   maintenance (first Monday, 2027-01-04) only after the rebase change has
   merged. Spread over the month, about 120 minutes a day fits 3,830.

## January estimate

Ordinary December days used 40-190 minutes. A month of them is about
3,000-4,000, which is too close to 3,830 to rely on. With the Renovate change
and drafts actually used, the estimate is 2,600-3,400. The $5 plan holds only
if no day repeats 12-17 (2,787 minutes in one day, most of a month).

Re-measure 2027-01-05 and 2027-01-15.
