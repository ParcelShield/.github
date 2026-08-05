# Contributing to ParcelShield

## PR Title Format

All pull request titles must follow this format:

```
type(PROJ-1234): short description
```

**Examples:**
- `feat(DEV-1234): add carrier rate limiting`
- `fix(DEV-1100): resolve null ref in tracking lookup`
- `chore(DBA-1050): upgrade database tooling`
- `ci(DEV-1300): add staging deploy step`
- `docs(DEV-1400): update API onboarding guide`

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

### Jira Issue Requirement

Every PR must reference one verified Jira issue key such as `DEV-1234` or `DBA-1050`. Never convert a legacy `PAR-*` identifier into a Jira link unless that issue actually exists in Jira.

**Exemptions:** Dependabot/Renovate PRs are auto-exempt. Emergency hotfix exemptions must follow the current org ruleset and be logged for audit.

## Branch Naming

Start the branch name with the verified Jira key:

```
username/proj-1234-short-description
```

Or manually follow this pattern:

```
feat/dev-1234-add-rate-limiting
fix/dev-1100-null-ref-tracking
chore/dba-1050-upgrade-database-tooling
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
