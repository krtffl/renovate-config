# Actions minutes baseline, 2026-12-23

Third reading after [2026-12-10](2026-12-10-actions-minutes.md) and
[2026-12-17](2026-12-17-actions-minutes.md). Written because December reached
the $30 December budget (3,000 included + 5,000 bought = 8,000 minutes) and
GitHub has refused private-repo jobs since 2026-12-19 07:39Z.

## Method

Same as before, from per-job timings in the Actions API (read-only; no run was
started). Each job is rounded up to a whole minute; Linux ×1. Jobs with zero
steps (refused by billing) are excluded. torrons and renovate-config are public
and free (both excluded). Scripts: `ci-minutes/scripts/collect-2026-12.py` and
`analyze-2026-12.py` in the project files. 22 repos were read (19 had jobs), by creation day, 2026-12-01 → 2026-12-23.

Cross-check: this method gives **8,169** for December. GitHub's billing page
showed 8,357 Linux minutes, less 222 in torrons = 8,135. The two agree within
0.5 %.

## Where December went

| period | billed min | what it was |
| --- | ---: | --- |
| 12-01 → 12-07 | 3,898 | before the 12-10 savings; 12-02 (1,900) and 12-04 (1,302) were agent merge waves; the billing stop began on 12-07 after 11:35Z |
| 12-08 → 12-16 | 16 | billing stop, almost nothing ran |
| 12-17 | 2,778 | catch-up after the stop ended at 08:21Z |
| 12-18 | 1,330 | catch-up continued |
| 12-19 → 12-21 | 147 | 12-19: Renovate 131 + schedules 5, mixed with refusals until 17:09Z; 12-21: 11 min of `dynamic` jobs |

**Four days (12-02, 12-04, 12-17, 12-18) used 7,310 of 8,169 minutes (89 %).**
The other full running days used 42-252 minutes each.

### 12-17 → 12-23, after the stop ended (4,255 min)

The one-run rule was approved at 12:31Z on 12-17, so the first four hours of
this window ran under the old habits.

| source | min |
| --- | ---: |
| agent PR branches (`claude/*`) | 2,077 |
| Renovate branches | 1,420 |
| Dependabot branches | 55 |
| pushes to main | 644 |
| other PR branches | 7 |
| schedules, dispatch, dynamic | 52 |

By repo: mojodojo 1,549 · yodidac 926 · fontes-antiquae 703 · casahouse 257 ·
posteguillo 246 · nathan 150 · nadie-sabe-nada 118 · the rest under 100 each.

## The two causes

### 1. Renovate re-runs CI every time main moves

`automerge.json` sets `rebaseWhen: "behind-base-branch"`. Every merge to main
rebases every open Renovate PR in that repo, and each rebase runs the full PR
CI again. Renovate's default `updateNotScheduled: true` lets this happen on any
day, not only in the Monday window. With many agent merges landing on 12-17 and
12-18, Renovate PRs were re-tested over and over:

| repo · branch | workflow runs 12-17 → 12-19 |
| --- | ---: |
| mojodojo · `renovate/gomod-non-major` | 36 |
| mojodojo · `renovate/github.com-auth0-go-auth0-3.x` | 30 |
| mojodojo · `renovate/docker-non-major` | 22 |
| fontes-antiquae · `renovate/cargo-non-major` | 18 |
| yodidac · `renovate/npm-non-major` | 16 |

228 Renovate runs in three days (9 of them in public torrons, free). mojodojo alone: 103 workflow runs, 733 minutes. Each rebase there starts three
workflows (`build.yaml`, `security.yml`, `nightly.yaml`), so one rebase costs
about 19 minutes; `gomod-non-major`'s 36 runs are 12 rebases.

No repo requires any status check on main (every main ruleset is only
no-deletion and no-force-push), so these rebases are not needed for merging. The merged tree is still
tested again on main.

### 2. Agent PRs that did not follow the one-run rule

The rule (draft until the review is clean, then one CI run) was approved at
12:31Z on 12-17. From 13:00Z to the end of 12-17, agent branches still ran 66 PR
runs (448 min). Most came from one task, the ast-grep/jscpd rollout: yodidac
#374, mojodojo #104 and fontes-antiquae #101 were opened as ready PRs at
11:29-11:32Z, before the rule, and stayed ready while 18-19 pushes each landed,
until they merged at 15:24-15:31Z. Every push to a ready PR runs full CI.

The same task's mojodojo PRs on 12-18 (#106-#111) show the rule working: each
was opened as a draft and ran CI only after it was marked ready. #109 and #110
were turned back to draft and readied again, so they ran full CI twice.

## What changes before 2027-01-01

1. **Renovate: rebase only when a branch conflicts** (`rebaseWhen: "conflicted"`
   in both `automerge.json` and `automerge-ci.json`, which both set
   `behind-base-branch` today). This removes the re-test on every main merge. Cost: a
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
   merged. 3,830 over 31 days is about 120 minutes a day.

## January estimate

This is a judgment, not a measurement: there has been no ordinary week since
the rules were applied. The five full running days outside the bursts (12-01,
12-03, 12-05, 12-06, 12-19) used 707 minutes, about 140 a day. At that pace a
month is about 4,400, **over the 3,830 ceiling**. But four of those days came
before the 12-10 savings (security scan cut by half or more), and 12-19 was 131
minutes of Renovate runs, mostly rebases, that the change above removes. With both, a day is
roughly 80-110 minutes, or 2,500-3,400 a month. So the $5 plan holds only with
the Renovate change, drafts actually used, and no day like 12-17 (2,778 minutes,
most of a month's budget).

Re-measure 2027-01-05 and 2027-01-15.
