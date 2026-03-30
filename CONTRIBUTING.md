# Contributing to ParcelShield

## PR Title Format

All pull request titles must follow this format:

```
type(PAR-XXXX): short description
```

**Examples:**
- `feat(PAR-1234): add carrier rate limiting`
- `fix(PAR-1100): resolve null ref in tracking lookup`
- `chore(PAR-1050): upgrade SendGrid SDK to v4`
- `ci(PAR-1300): add staging deploy step`
- `docs(PAR-1400): update API onboarding guide`

### Valid Types

| Type | When to Use |
|------|-------------|
| `feat` | New functionality or capability |
| `fix` | Bug fix |
| `chore` | Dependencies, configs, refactoring, maintenance |
| `docs` | Documentation only |
| `ci` | CI/CD pipeline or workflow changes |
| `refactor` | Code restructuring with no behavior change |
| `test` | Adding or updating tests |

### Linear Ticket Requirement

Every PR must reference a Linear ticket (`PAR-XXXX`). This is validated automatically by the `_linear-check.yml` shared workflow.

**Exemptions:** Dependabot/Renovate PRs are auto-exempt. Emergency hotfixes can use `[skip-linear]` in the PR title (logged for audit).

## Branch Naming

Use Linear's **"Copy git branch name"** button on the issue, which generates:

```
username/par-XXXX-short-description
```

Or manually follow this pattern:

```
feat/par-1234-add-rate-limiting
fix/par-1100-null-ref-tracking
chore/par-1050-upgrade-sendgrid
```

## Pull Request Process

1. Create a feature branch from `main`
2. Make changes and commit
3. Open a PR targeting `main` — the org-wide PR template auto-fills
4. Automated CI runs (build, test, lint, security scan via `PR Validation Complete`)
5. CODEOWNERS are automatically assigned as reviewers (where configured)
6. Address all review feedback — all conversations must be resolved
7. Get at least 1 approval
8. Merge (squash preferred for clean history)

## Code Review Guidelines

- All PRs require at least 1 approval
- Stale reviews are dismissed when new commits are pushed
- All conversations must be resolved before merging
- CI must pass the `PR Validation Complete` status check
- AI review bot findings at P0 severity block merge; P1/P2 are advisory

## Secrets and Security

- Never commit secrets, tokens, API keys, or connection strings
- Use Azure Key Vault or GitHub Secrets for sensitive values
- Datadog SAST scans run on every PR via shared workflows
- If a secret is accidentally committed, rotate it immediately and notify DevOps
