# Security scanning for the site repos

Decided 2026-12-02 by the owner: the private site repos get **self-run, free scanners in CI**
instead of paid GitHub Secret Protection / Code Security. Canonical files live here and are
copied **verbatim** into each repo:

| Here | In each repo |
| --- | --- |
| `security/security.yml` | `.github/workflows/security.yml` |
| `security/gitleaks.toml` | `.gitleaks.toml` |

Change them here first, then copy to every repo in the same round. A repo that needs an extra
allowlist entry gets it here, for everyone, with its reason.

## What runs

| Job | Tool | Blocks on | When |
| --- | --- | --- | --- |
| `secrets · gitleaks` | gitleaks (default ruleset + `gitleaks.toml`) | any finding | PR (PR commits only), push to main (pushed commits), weekly Monday + manual (full history, all refs) |
| `deps · osv-scanner` | OSV-Scanner, every lockfile, recursive | any known vulnerability | same triggers |
| `code · semgrep` | Semgrep CE, `p/default` rule pack | ERROR-severity findings; everything else is listed, not blocking | same triggers |

Data leaving the runner: OSV-Scanner sends package names and versions to `api.osv.dev`;
Semgrep downloads its rule pack from `semgrep.dev` with `--metrics=off`. No source code leaves.

## Why it is built this way

- **No `uses: docker://`.** Every repo's CI rejects a `uses:` not pinned to a 40-hex commit SHA
  (`CI_SHA_PINS`), and an image digest is not one. gitleaks and OSV-Scanner run from a
  `docker run` step with a `tag@sha256:` image; the `# renovate:` comment above each is read by
  the custom regex manager in `github-actions.json`. Semgrep runs as the job container, which
  Renovate's github-actions manager tracks natively.
- **Two Semgrep passes.** `p/default` includes audit rules (e.g. `detect-non-literal-regexp`) that
  fire on build scripts over our own data. They are worth reading, not worth a red check.
- **The allowlist only holds public-by-design values**: the Cloudflare Web Analytics beacon token,
  IndexNow keys, and hyphenated content slugs in `key:`/`translationKey:` fields. A real secret is
  rotated, never allowlisted.
- **Not required checks.** Private repos on this account cannot have branch protection or
  rulesets, so a red scan is a signal on the PR, not a merge block.

## First results (2026-12-02)

- gitleaks, full available history, all six repos: every hit was a public-by-design value
  (beacon token, IndexNow key, content slugs). Zero real secrets. Note: the local run used
  shallow clones; the first scheduled CI run covers full history.
- OSV-Scanner on la-ruina after its dependency PR: 575 packages, no issues.
- Semgrep on la-ruina: 3 ERROR (`run-shell-injection`: `${{ github.* }}` interpolated into
  `run:` in the "report failure" steps of ci.yml, data-refresh.yml, deploy.yml) and 3 WARNING
  (`detect-non-literal-regexp` in build scripts).
