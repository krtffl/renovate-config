# krtffl/renovate-config

Shared Renovate presets for every repo under the `krtffl` owner. Polyrepo: each repo carries a
one-line `renovate.json` that points here, and policy changes happen in this repo only.

Validated against Renovate `44.12.0` (`renovate-config-validator --strict`) and against
`renovate-schema.json` `x-renovate-version 44.11.8`.

## Files

| Preset | Reference | Purpose |
| --- | --- | --- |
| `default.json` | `github>krtffl/renovate-config` | Org baseline. Cadence, commit style, grouping, rate limits, security fast lane. Extends the six manager fragments. |
| `npm.json` | `…:npm` | npm. Apps not libraries, so ranges are bumped. Astro and Cloudflare toolchains grouped. |
| `gomod.json` | `…:gomod` | Go modules. Indirect deps security-only, `gomodTidy`. |
| `cargo.json` | `…:cargo` | Cargo workspaces. One PR per workspace. |
| `python.json` | `…:python` | pep621 / uv / requirements.txt. |
| `github-actions.json` | `…:github-actions` | SHA digest pinning for every `uses:`. |
| `docker.json` | `…:docker` | Dockerfile and compose. Digest pinning, base-image majors held. |
| `automerge.json` | `…:automerge` | Tier A. Repos with a real test suite on `pull_request`. |
| `automerge-ci.json` | `…:automerge-ci` | Tier A-narrow. Repos whose PR gate is a build or lint, not tests. |
| `manual.json` | `…:manual` | Tier C. Nothing merges without a human. |
| `dormant.json` | `…:dormant` | Tier D. Security updates only. |

The manager fragments are extended by `default.json`, so a repo never references them directly.
A Go-only repo still loads `npm.json`; its rules simply never match.

## Beyond Renovate

- [`docs/security-scanning.md`](docs/security-scanning.md): the self-run secret, dependency and code
  scanning workflow shared by the site repos (canonical files in `security/`).
- [`docs/baselines/`](docs/baselines/): dated snapshots of alerts and stuck PRs across the site repos.
  Add a new file per audit; never edit an old one.

## What each repo gets

```json
{"$schema":"https://docs.renovatebot.com/renovate-schema.json","extends":["github>krtffl/renovate-config"]}
```

Tiered repos swap the single `extends` entry for `…:automerge`, `…:automerge-ci`, `…:manual` or
`…:dormant`. Each tier preset extends the baseline itself, so there is never more than one entry.

Presets are intentionally **not** pinned to a tag. A policy change here reaches all 35 repos on the
next run. To freeze a repo during a migration, pin it: `github>krtffl/renovate-config#v1`.

## Cadence

Routine updates run Mondays 04:00–07:59 Europe/Madrid, capped at 3 concurrent PRs and 2 per hour
per repo. Lockfile refreshes run on the first Monday of the month, and so does a wrangler version
pinned in a workflow (see [Grouping](#wrangler-pinned-in-a-workflow)).

Security fixes ignore all of that. Renovate documents that a `vulnerabilityAlerts` PR bypasses
`commitHourlyLimit`, `prConcurrentLimit`, `prHourlyLimit` and `schedule` —
they "skip the line". (Read in the 45.39.2 source: `branchConcurrentLimit` still applies, counted
separately for security branches, so at most 5 security branches are open at once.) The org-wide 3-day release quarantine is also nulled for them, so a fix is not
held back by the malware-detection delay that applies to routine bumps.

Two independent feeds drive that lane:

- **GitHub Dependabot alerts** — requires the dependency graph and Dependabot alerts enabled per
  repo, plus `read` access to Dependabot alerts on the Renovate app installation.
- **`osvVulnerabilityAlerts`** — osv.dev, queried offline, **direct dependencies only**, and only
  for the crate / go / npm / pypi (and a few other) datasources. It is a backstop, not a
  replacement: it will not see the transitive `brace-expansion` and `undici` findings that GitHub
  surfaces today.

### What neither feed fixes: transitive npm dependencies

A GitHub alert only becomes a PR if Renovate has *extracted* the vulnerable package, and the npm
manager extracts from `package.json` alone — `dependencies`, `devDependencies`, `overrides`. A
package that exists only in `package-lock.json` is never a Renovate dependency, so its alert
matches nothing and no PR is raised, silently. Measured 2026-09-25: roma-aeterna's alert for
`devalue` (pulled in by astro) sat open a week with no PR, and a `--dry-run=extract` of that
commit listed 17 npm dependencies, none of them devalue. yodidac had nine such alerts.

- Anything pinned through `overrides` **is** covered — Renovate reads overrides as dependencies —
  but only inside the line the override pins (its major, or its minor in 0.x); see the next
  section. The exception is an override whose own key carries a version selector
  (`"undici@7.29.0": "7.29.1"`): Renovate skips it as `invalid-name`, so it gets no update of any
  kind; a selector on a parent key (`"miniflare@5.x": { "undici": … }`) is extracted normally.
- `transitiveRemediation` is not the answer: it was removed in Renovate v38 and now fails
  `renovate-config-validator --strict`.
- Upstream is building it (renovatebot/renovate#46377, #46391): lockfile-only fixes for
  transitive alerts under `rangeStrategy: update-lockfile`, which `vulnerabilityAlerts` here
  already sets. Re-check when it ships; it may land behind a new option.

Until then, fix a transitive alert by hand: `npm update <pkg>` when the parent's range allows the
patched version, or a scoped `overrides` entry when the parent pins it exactly. Ticking "lock file
maintenance" on the repo's Dependency Dashboard covers the first case.

Keeping Dependabot *alerts* on is what makes the fast lane work at all. It is a different feature
from Dependabot *security updates* and Dependabot *version updates*, both of which must be off — see
the runbook.

### Overrides never move to a later major, or to a later 0.x minor

An `overrides` entry pins a transitive dependency on behalf of a parent that needs that line, so
a bump out of the line is never a valid update — the parent has to move first. The line is the
major, or the minor for an override written in 0.x, where under semver the minor is the breaking
step. `npm.json` drops every override update whose new major is above the one written in the
override, and every update of a 0.x override whose new minor is above the written one. Updates
inside the line still arrive, security ones included, and ordinary dependencies are untouched.

Measured 2026-10-02: yodidac #142 rewrote the `miniflare` > `undici` override from `^7.29.1` to
`^8.0.0` as a `[SECURITY]` fix and went red at `npm ci`: the PR dropped undici 7.29.1 from the
lockfile and added no 8.x entry for miniflare, so npm refused the lockfile as out of sync
(`Missing: undici@8.11.2 from lock file`) and lint, build and tests were skipped. The override was
already patched. A second, 8.x copy of undici elsewhere in the lockfile still had open alerts, and
on the GitHub path Renovate folds every alert for a package into one rule that asks for the
**highest** first-patched version (`8.10.2`) and applies it to every copy below it.

Two things about the rule look odd and are deliberate. Both were measured with
`--platform=local --dry-run=lookup` on Renovate `44.127.0`, not assumed:

- **It sits under the `npm` manager key, not in `packageRules`.** An alert becomes a synthetic rule
  appended after the top-level `packageRules` with `enabled: true` in its `force` key, so the same
  rule in the top-level list stops routine override majors and is switched back on for security
  ones, on both feeds. Manager-level rules are evaluated after the synthetic one.
- **It compares majors itself instead of using `matchUpdateTypes: ["major"]`.** Renovate reads an
  override's locked version from the top-level `node_modules/<name>` lockfile entry, whichever
  parent the override is scoped to. la-ruina pins `miniflare` > `undici` at `7.29.1` while an
  unrelated undici `8.11.0` is hoisted to the top level, so Renovate labels `7.29.1 → 8.11.2` a
  *patch* — bound for the weekly `npm non-major` PR — and `7.29.1 → 7.30.0` a *major*.
  `matchUpdateTypes` dropped the safe one and kept the breaking one.

| Override update | Before | Same rule in `packageRules` | Rule under `npm` |
| --- | --- | --- | --- |
| to a later major, routine | raised | dropped | dropped |
| to a later major, GitHub alert | raised | **raised** | dropped |
| to a later major, OSV alert | raised | **raised** | dropped |
| inside its major, routine or security | raised | raised | raised |

#### 0.x overrides

The 0.x case is a second expression in the same rule — a rule matches when any of its
`matchJsonata` expressions does. For an override whose value starts with `0.<minor>` it drops an
update that is still 0.x and whose minor is above the written one; a jump to 1.x was already
dropped by the major comparison. Measured 2026-10-02 with the same dry-runs on Renovate
`44.132.2`. The OSV rows use osv.dev's own data. The GitHub rows use the local platform with its
alert fetch stubbed to return alerts built from GHSA-px8p-9vwx-vf98 (fflate `>= 0.7.0, < 0.7.5`
fixed in `0.7.5`, `>= 0.8.0, < 0.8.3` fixed in `0.8.3`); everything after the fetch is Renovate's
own code.

| 0.x override update | Before | 0.x expression in `packageRules` | Under `npm` |
| --- | --- | --- | --- |
| to a later minor, routine (`fflate ^0.7.4 → ^0.8.3`) | raised | dropped | dropped |
| to a later minor, GitHub alert (`fflate ^0.7.4 → 0.8.3`) | raised | **raised** | dropped |
| to a later minor, OSV alert (`axios 0.21.1 → 0.33.0`) | raised | **raised** | dropped |
| inside its minor, security, either feed (`fflate 0.7.4 → 0.7.5`) | raised | raised | raised |
| inside its minor, routine, no later minor published (`tmp ~0.2.1 → ~0.2.7`) | raised | raised | raised |
| inside its minor, routine, a later minor published (`fflate ^0.7.4 → ^0.7.5`) | **never offered** | raised | raised |

The last row is the second rule in `npm.json`, and without it the first one would have frozen the
override. Renovate offers one non-major update per dependency, the highest, so an override at
`0.6.0` with `0.6.1` and `0.8.0` published was only ever offered `0.8.0`; with that dropped and
nothing else done, the 0.x overrides in the test fixture got no routine update at all. The second
rule sets `separateMinorPatch` for an override written as `0.<minor>`, which makes the in-minor
patch an update of its own. It is confined to the lookup by `$not($exists(newVersion))`: matched
again when branches are built, it moved those patches out of `renovate/npm-non-major` into a
second PR, `renovate/patch-npm-non-major`. With the guard they ride in the weekly `npm non-major`
PR like any other patch.

The line is read from the override's value alone, never from the lockfile. Every shape below was
evaluated with the jsonata `2.2.1` that Renovate ships; the ones marked † were also run end to
end:

| Override value | Line read | What happens |
| --- | --- | --- |
| `^0.7.4`†, `0.7.4`†, `~0.7.4`†, `0.7.x`†, `^0.7`†, `>=0.7.4`†, `v0.7.4`, `=0.7.4` | 0.7 | 0.8 and later dropped, 0.7.x raised |
| `^0.0.30`† | 0.0 | 0.1 and later dropped; a later 0.0.x is still raised as a patch |
| `0`†, `^0`†, `0.x`† | no minor | free inside 0.x (`0 → 0.8.3` is raised); 1.x dropped |
| `<=0.7`† | 0.7 | 0.8 and later dropped |
| `<0.8`† | 0.8 | **not protected**: an update to 0.8.x is not dropped |
| `>=0.7.4 <0.9.0`†, `0.7.x \|\| 0.8.x` | 0.7, the first version | 0.8.x dropped although the range admits it |
| `$name`†, `latest`†, `*`†, empty | none | never matched |

A version selector on a parent key (`"pkg@2.x": { "fflate": … }`†) and nested parents† change
nothing: only the override's own value is read. `<0.8`, `<=0.7`, the two-sided range and `*` got
no routine update at all (0.7.4 locked, 0.7.5 and 0.8.3 published); their rows were observed on
the GitHub alert path, where the `0.8.3` alert moved `<0.8` (to `<0.9`), `*`, `0`, `^0` and `0.x`
and was dropped for `<=0.7` and `>=0.7.4 <0.9.0`. `latest` and a `$name` reference are skipped as
`unspecified-version`.

What it costs:

- The ordering is Renovate internals, not a documented contract, and the validator cannot see it
  break. Re-test on a Renovate major upgrade.
- A repo's own `packageRules` cannot undo it, for the same reason. An override major or 0.x minor
  that is really wanted is re-enabled under that repo's `npm.packageRules` (measured for a 0.x
  minor), or simply edited by hand.
- **The gap: no config can make the GitHub path offer the in-major fix.** While an alert for a
  *later* major of the same package is open, Renovate asks for that major's fix for the override
  too, so the override gets no PR at all — not even the in-major fix it may itself need. The
  Dependabot alert stays open and is the signal: fix the override by hand. Once only in-major
  alerts remain, the in-major security PR is raised as usual.
- **The same gap in 0.x, measured on both feeds.** GitHub: with the `0.7.5` and the `0.8.3` fflate
  alerts both open, an override at `^0.7.4` got no PR; with only the `0.7.5` one it got the
  `0.7.5` fix. OSV: one rule per advisory and the highest fix wins, so an override at axios
  `0.21.1` was asked for `0.33.0` and got no PR — not the in-minor `0.21.4` either, which the
  same override is offered as a routine patch with OSV switched off.
- The mislabelling is still there for what does get through: in the la-ruina shape the in-major
  update arrives labelled `major`, and in `…:manual` it waits on the dashboard like one. The 0.x
  version of that shape is an override at `^0.7.4` under a hoisted fflate `0.8.2`: the in-minor
  `0.7.5` arrives labelled `minor`, so `breaking-0x` and a PR of its own. Before the 0.x block
  the same override was moved to `^0.8.3` labelled *patch*, inside `npm non-major`, with
  `automerge: true` in `…:automerge`.
- An in-minor patch of a 0.x override is a patch like any other: in `…:automerge` it carries
  `automerge: true`.
- An override that mirrors a direct 0.x dependency is split from it. Measured 2026-10-03 with
  sharp under both `dependencies` and `overrides` and OSV switched off: at `^0.34.5` the
  `^0.35.5` PR moved the dependency alone, where before the 0.x block it moved both, and at
  `^0.34.4` `npm non-major` also moved the override alone, to `^0.34.5`. npm refuses either pair,
  a red PR: `npm install` with `EOVERRIDE`
  (`Override for sharp@^0.35.5 conflicts with direct dependency`), `npm ci` with a usage error
  that blames the lockfile. Written as `"sharp": "$sharp"` the override follows the dependency.
- An override written as a range, for a package with no top-level `node_modules/<name>` entry in
  the lockfile, has no version Renovate can check before the lookup. The OSV rule then attaches
  only afterwards and labels whatever the routine lookup chose, and with the second rule that is
  the in-minor patch: tmp `^0.0.30`, whose advisories are fixed in `0.2.4` and `0.2.6`, was raised
  as `^0.0.33` on the security lane (`renovate/npm-tmp-vulnerability`, no quarantine) although
  `0.0.33` fixes neither. Before the 0.x block the same lane carried `^0.2.7`. No 0.x override in
  yodidac, didacperezescrich, roma-aeterna or la-ruina is in that state today.
- An override written as `0`, `^0` or `0.x` names no minor and still moves inside 0.x, labelled
  `breaking-0x`. In the 0.0.x line every release may break, and the rule does not treat a patch
  as breaking: on the routine path an override at `^0.0.30` is still offered `0.0.33`.
- The line is read as the first number in the override's value (the first two for 0.x), so a range
  written only as an exclusive upper bound on the next line is not protected: for `<8` that
  number is 8, and an update to 8.x is not dropped (`<=7` is protected); `<0.8` and 0.8.x
  likewise.

## Grouping

`separateMajorMinor` is true and `separateMinorPatch` is false, so minor and patch travel together
and majors are always split out.

- Non-major, per manager: one PR each — `npm non-major`, `go non-major`, `cargo non-major`,
  `python non-major`, `github actions`, `docker non-major`.
- Digest-only refreshes get their own PRs (`github actions digests`, `docker digests`) so a
  mechanical SHA churn never hides a version change.
- Majors are ungrouped, labelled `major`, and quarantined 7 days.
- **0.x minors are ungrouped and labelled `breaking-0x`.** Under semver a `0.x` minor may break, and
  Renovate classifies it as `minor`. This matters here: most of the Rust crates in `logmole`,
  `stintlab`, `tablero` and `mcp-servers` are pre-1.0. The exception is an npm `overrides` entry:
  its 0.x minor is not proposed at all ([0.x overrides](#0x-overrides)).

`config:recommended` brings `group:monorepos`, which keeps things like the Astro or AWS SDK families
together across the grouping above.

### wrangler pinned in a workflow

krtffl.dev pins `wranglerVersion: "4.139.0"` as an input of `cloudflare/wrangler-action` in two
workflows. Renovate's `github-actions` manager extracts that as depName `wrangler` (depType
`uses-with`, npm datasource), and the generic rules treated it as one more CI action: grouped into
`github actions`, weekly, automerged in both automerge tiers. Two things are wrong with that:

- The step that uses it only runs on a push to `main`, so a pull request's green check never
  executes wrangler. Automerging on that check is merging blind — the docker argument again.
- wrangler 4 ships several releases a week (`4.139.0 → 4.143.0` when this was written), and every
  PR costs metered Actions minutes.

So `github-actions.json` gives it a group of its own, `wrangler workflow pin`: one PR, minor and
patch together, on the first Monday of the month, never automerged in any tier. The separate group
is required, not cosmetic — a branch takes its schedule from its first upgrade and automerges only
if every upgrade does, so inside `github actions` the rule would have stopped that whole group
automerging while its own monthly schedule was ignored.

Read from Renovate's source, not measured: the schedule only gates *opening* that PR — once open
it is still updated off-schedule (`updateNotScheduled` defaults to `true`) and, in both automerge
tiers, rebased only when it conflicts (`rebaseWhen: conflicted`, see below), each a CI run, so the
monthly cadence caps the cost only if the PR is merged promptly. The rule also has no
`matchUpdateTypes`, so it matches a wrangler major too: same group name, schedule and
no-automerge, in a PR of its own (`renovate/major-wrangler-workflow-pin` on Renovate `44.132.2`).

The rule is nested under the `github-actions` manager key, and has to be. `…:automerge` and
`…:automerge-ci` switch automerge on for every github-actions minor and patch, and their rules are
merged after the fragment's: as a top-level rule this one moved the schedule and left
`automerge: true`. Manager-level rules are evaluated after the whole top-level list. The side
effect is that a repo's own top-level `packageRules` cannot override it either; a repo that
disagrees says so under its own `github-actions.packageRules`.

The matcher is the manager plus `matchDepNames: ["wrangler"]`, and nothing wider:

- `wrangler` declared in a `package.json` (yodidac, la-ruina, didacperezescrich,
  posteguillo_imperator, portfolio-mailer) belongs to the `npm` manager and is untouched — still
  `cloudflare toolchain`, weekly, automerged as a devDependency where the tier allows it.
- `cloudflare/wrangler-action` itself, every other action and every other version passed as an
  action input keep their group, schedule and automerge.
- krtffl.dev is the only repo that pins `wranglerVersion` to a literal (all 41 repos checked on
  their default branch, 2026-10-02). posteguillo_imperator passes
  `${{ steps.wrangler.outputs.version }}`, which Renovate skips as an invalid value.

## Commit messages

`semanticCommits` is `enabled` explicitly rather than left on `auto`, because auto-detection samples
recent commits and would silently disable itself on the dormant repos.

`config:recommended` supplies `:semanticPrefixFixDepsChoreOthers`, giving `fix(deps):` for runtime
dependencies and `chore(deps):` for everything else. GitHub Actions updates are overridden to
`ci(deps):`.

## Automerge policy

Automerge is unsafe without a pull-request gate, and the failure mode is not the one people assume.
Renovate refuses to automerge until it sees a passing branch status. A commit with no check runs
returns combined state `pending` from GitHub — verified directly against
`repos/krtffl/logmole/commits/{sha}/status`, which returns `{"state":"pending","total_count":0}` —
and Renovate maps that to yellow. So a repo without PR CI does not silently automerge; it
accumulates branches that never merge. That is still a bad outcome, and it is why the tier is
assigned per repo rather than globally.

`ignoreTests` is `false` everywhere and must stay that way. Setting it to `true` is the one switch
that turns "no CI" from "stalls" into "merges blind".

Both automerge tiers rebase a PR only when it conflicts (`rebaseWhen: conflicted`, as `manual`
and `dormant` already did). With `behind-base-branch`, every merge to `main` rebased every open
Renovate PR and ran its full CI again: 228 workflow runs in 12-17 → 12-19, 1,420 minutes
([baseline](docs/baselines/2026-12-23-actions-minutes.md)). No repo requires an up-to-date
branch, so a behind PR still merges. The rebase only re-tested each PR against the newest `main`
before merging; now main CI, which re-tests the merged tree, catches an interaction between two
updates after the merge instead.

### Repos that MAY automerge

Preconditions, all three required:

1. a workflow with a `pull_request:` trigger, so a Renovate branch produces check runs;
2. that workflow runs a gate that a bad dependency would actually fail;
3. the gate is green on the default branch today, so a red PR means the update and not the backlog.

**Tier A — `…:automerge`** (real test suite, green today; didacperezescrich is the exception, see its row):

| Repo | Gate | HEAD checks |
| --- | --- | --- |
| `mojodojo` | `make format`, `make unit-test` | 6/6 pass |
| `torrons` | `go build`, `go vet`, `go test ./...` | 3/3 pass |
| `fontes-antiquae` | `cargo fmt`, `clippy -D warnings`, `cargo nextest`, `cargo-deny`, release build | 5/5 pass |
| `didacperezescrich` | lint, `astro check`, build, tests; deploy runs on push only (Tier A since 2026-08-14, its ADR-0016) | ci pass; `security` ✗ `deps · osv-scanner`, red since 2026-12-07: nothing automerges there until that finding is fixed |

**Tier A-narrow — `…:automerge-ci`** (build or lint gate, no tests, green today):

| Repo | Gate | HEAD checks |
| --- | --- | --- |
| `roma-aeterna` | `npm run check`, `docs:check-links`, `npm run build` | 3/3 pass |
| `krtffl.dev` | `hugo --gc --minify --printPathWarnings` | 3/3 pass |
| `torrons-infra` | `check-pins` (every `uses:` SHA-pinned), shell/Dockerfile lint | 2/2 pass |

Scope in Tier A: patch updates, lockfile maintenance, CI action versions and digests, and dev-only
npm/cargo dependencies. Scope in Tier A-narrow: CI actions and dev-only npm packages only.
Security fixes automerge on green in Tier A only (owner decision 2026-12-17, web-blueprint
STANDARDS §13; mechanism in `automerge.json`'s `vulnerabilityAlerts`). The forced
`vulnerabilityAlerts` object overrides every `automerge: false` packageRule for security PRs (0.x
minors, Actions, workflow-pinned wrangler, per-repo holds such as didacperezescrich's
`cloudflare/wrangler-action`). The one brake left: a fix that needs a major is opened as a
**draft** with a review request. GitHub refuses to merge a draft; marking it ready for review is
the approval, and the next Renovate run merges it once green, so review before un-drafting.
Tier A-narrow keeps every security fix for a human, because a build-only gate proves too little.
Excluded from both for routine updates, always: majors, 0.x minors, and **everything docker,
digests included** — no repo here builds its image on a `pull_request` (`mojodojo` and `casahouse`
both gate `build-and-push` on the push/tag event), so a green PR says nothing about a new base layer.
A wrangler version pinned in a workflow is excluded on the same grounds; see
[wrangler pinned in a workflow](#wrangler-pinned-in-a-workflow).

### Repos that MUST NOT automerge

**No `pull_request` trigger — 21 repos.** Renovate would open branches that never go green:

- `la-ruina` — `deploy.yml` is `push: [main]`, `data-refresh.yml` is a cron.
- `nadie-sabe-nada` — `rebuild.yml` is `push: [main]` + cron + dispatch.
- `llobrekatzen` — **archived**; Renovate cannot open a PR at all. Excluded from the rollout.
- `krtffl` — no workflows.
- The 17 with no CI whatsoever: `web-blueprint`, `portfolio-mailer`, `mojodojo.club`, `dotfiles`,
  `logmole`, `salesfly`, `mojodojo-vps`, `potatoblog`, `dx`, `checking-automata`, `poop`,
  `travelling-f1`, `javascript`, `go-mixtape-trading`, `remindf1`, `playground`, `gws`.
  (`gws` has `build.yaml`, but it triggers only on `push` to `main`.)

**PR CI exists but is failing on the default branch — 7 repos.** Automerge is meaningless while the
baseline is red: every Renovate PR inherits the failure, so nothing merges and the red signal stops
carrying information. These start on `…:manual` and get promoted once CI is green:

| Repo | HEAD checks | Gate it will have once fixed |
| --- | --- | --- |
| `casahouse` | 3 of 8 failing | lint, `tsc --noEmit`, `npm run test` → Tier A |
| `yodidac` | 1 of 4 failing | lint, build, unit + API + API-e2e tests → Tier A |
| `posteguillo_imperator` | 5 of 8 failing | `lint:tokens`, build → Tier A-narrow |
| `tablero` | 2 of 2 failing | fmt, clippy, `cargo test`, `cargo audit` → Tier A |
| `stintlab` | 2 of 2 failing | fmt, clippy, `cargo test`, wasm build → Tier A |
| `anomalog` | 3 of 3 failing | ruff, pytest, cargo fmt/clippy → Tier A |
| `mcp-servers` | 1 of 1 failing | fmt, clippy, `cargo test` → Tier A |

`tender` is parked (owner decision 2026-12-17) on `…:dormant`, security fixes only, until its
PR #16 lands; it returns to `…:manual` and this table when unparked.

**Excluded from the rollout entirely — 2 repos:** `Fast-F1` (a fork of an upstream project;
managing its dependencies means diverging from upstream) and `llobrekatzen` (archived).

### Hardening that would widen the policy

`platformAutomerge` is off because GitHub only offers native auto-merge when a PR is not already
mergeable — meaning at least one required check or review. The account is on GitHub Pro since
2026-12-02, so private repos can have rulesets too, but the only ruleset in use ("main: no
force-push, no deletion") requires no status check.

The win: any repo can now have a ruleset requiring its CI check on `main`. Add one, then flip `platformAutomerge` to
`true` for that repo and GitHub — not Renovate — enforces the gate.

Separately, `allow_auto_merge` is `false` on every repo checked; it must be turned on before native
auto-merge can ever be used.

## Validating a change to this repo

```sh
npx --yes --package renovate renovate-config-validator --strict
```

Run it from a directory containing the file renamed to `renovate.json`; the validator treats other
filenames as *global* config and applies a different, weaker ruleset. It catches unknown option
names, including inside `packageRules` — but it does **not** verify that a preset named in `extends`
exists, so a typo in `security:…` passes silently. `validate.py` in the phase-2 workspace checks
preset existence against the installed `renovate` package as a second pass.
