# dependabot-action-maintenance

Reusable GitHub Actions workflows for maintaining Dependabot PRs in custom
GitHub Action repositories:

- Rebuild committed `dist` files for npm/pnpm dependency updates.
- Keep PRs current through Dependabot rebase/recreate commands.
- Enable eligible auto-merge without bypassing repository protection rules.

The shared implementation consists of:

- `.github/workflows/reusable-dependabot-dist.yml`: read-only bundle preparation.
- `.github/workflows/reusable-dependabot-maintenance.yml`: trusted publication
  and maintenance using a repository-scoped GitHub App token and a separate
  user PAT for Dependabot commands.
- `.github/dependabot-maintenance/`: controller, PowerShell artifact validator,
  tests, and setup documentation.

Consumers keep two thin caller workflows in their own repositories. Pin both
reusable workflows and the maintenance `implementation-ref` to the same reviewed
commit, and set `implementation-repository` to
`flcdrg/dependabot-action-maintenance`.

See the [setup, security, reuse, and verification guide](.github/dependabot-maintenance/README.md).
