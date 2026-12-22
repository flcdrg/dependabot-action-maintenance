# Repository guidance

## Architecture

This repository provides reusable GitHub Actions workflows; consuming
repositories supply thin caller workflows and repository-specific settings.

- `reusable-dependabot-dist.yml` runs on a caller's `pull_request` event with
  read-only permissions. For Dependabot npm/pnpm PRs it builds the exact PR
  head and uploads the complete dist directory as an artifact named for the
  head SHA and run attempt. GitHub Actions updates do not build a bundle.
- `reusable-dependabot-maintenance.yml` runs trusted controller code from the
  configured implementation repository/ref. It discovers PRs, verifies
  provenance and metadata, reconciles npm PR branches, publishes validated
  artifacts, and enables eligible auto-merge. The caller triggers it from
  preparation completion, default-branch pushes, schedule, or manual dispatch.
- The GitHub App token publishes dist commits and enables auto-merge; a separate
  user PAT posts Dependabot rebase/recreate commands. Never expose either
  credential to the preparation job or execute PR code in the privileged job.

See `.github/dependabot-maintenance/README.md` for setup, workflow inputs, and
rollout requirements. Consumers must pin both reusable workflows and
`implementation-ref` to the same reviewed revision.

## Validation

The controller uses Node's built-in test runner; its tests mock GitHub APIs and
some use temporary Git repositories. The artifact tests require PowerShell 7.4+
and Pester 6; `-CI` writes `testResults.xml` in the working directory.
The `Tests` workflow runs both suites on pull requests, pushes to `main`, and
manual dispatch.

```bash
# Controller suite; use the name pattern to select one test.
node --test .github/dependabot-maintenance/controller.test.cjs
node --test --test-name-pattern='reconciliation uses the current base tip' .github/dependabot-maintenance/controller.test.cjs

# Artifact validator suite; FullNameFilter uses wildcard matching.
pwsh -NoProfile -NonInteractive -Command 'Invoke-Pester -Path .github/dependabot-maintenance/validate-artifact.Tests.ps1 -CI'
pwsh -NoProfile -NonInteractive -Command "Invoke-Pester -Path .github/dependabot-maintenance/validate-artifact.Tests.ps1 -FullNameFilter '*extracts sorted nested and hidden files with exact binary bytes' -CI"

# Workflow lint.
actionlint .github/workflows/*.yml
```

Offline tests do not establish live Dependabot command acceptance or GitHub
workflow triggering; use the disposable-repository checks in the setup guide
when validating a rollout.

## Cross-file invariants

- Treat artifacts and PR content as untrusted. Match preparation workflow,
  repository, PR, attempt, and live head; verify bot authors and GitHub
  signatures before publication. The PowerShell validator enforces ZIP path,
  type, integrity, and size limits before extraction.
- Publish a complete dist-tree replacement without running PR code, Git hooks,
  or filters. Preserve the `[dependabot skip]` commit marker and run trailer;
  use `expectedHeadOid` and recheck the live head to avoid overwriting changes.
- Reconciliation compares against the live base-branch tip and deduplicates
  commands by head/base revision and PAT identity. Keep the 15-minute grace
  period, bounded retries, and confirmed-failure requirement for recreation.
- Metadata for non-PR events uses an API-derived temporary event and the pinned
  `dependabot/fetch-metadata` implementation in a trusted Node subprocess.
  Keep signature verification enabled. Auto-merge retains caller policy,
  checks the expected head, and must not bypass branch protection.
