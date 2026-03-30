# Claude Code — ParcelShield Org Standards

> This is the org-wide baseline. Repos can add their own `CLAUDE.md` for project-specific context.

## PR Conventions

### Title Format
```
type(PAR-XXXX): short description
```

Valid types: `feat`, `fix`, `chore`, `docs`, `ci`, `refactor`, `test`

Examples:
- `feat(PAR-1234): add carrier rate limiting to gateway`
- `fix(PAR-1100): resolve null reference in tracking lookup`
- `chore(PAR-1050): upgrade SendGrid SDK to v4`

### Branch Naming
Use Linear's "Copy git branch name" format:
```
username/par-XXXX-short-description
```

### PR Description
Use the org PR template (auto-populated). Always fill in:
- Summary (what + why)
- Linear ticket number
- Test plan

## Commit Standards

- Use conventional commit format in commit messages
- Keep commits atomic — one logical change per commit
- Co-author line is added automatically

## Before Committing

- Run tests locally (`npm test`, `dotnet test`, or `pytest` depending on the project)
- Ensure no secrets, tokens, or credentials are in the code
- Check that linting passes (`npm run lint` where applicable)

## Key Architecture Context

- **Microservices**: ~30+ services replicated across dev/test/stage/prod
- **Languages**: TypeScript (frontend + some backend), C# (.NET backend + Functions), Python (data science)
- **CI/CD**: GitHub Actions with shared reusable workflows from `shared-workflows` repo
- **Auth**: Auth0 | **Feature flags**: LaunchDarkly | **Email**: SendGrid
- **Carriers**: EasyPost | **Address validation**: SmartyStreets
- **Monitoring**: Datadog (APM, logs, monitors) + Azure App Insights
- **IaC**: OpenTofu (early stage)
- **Secrets**: Azure Key Vault (never hardcode)

## What Not to Do

- Never hardcode secrets, connection strings, or API keys
- Never push directly to `main` — always use a PR
- Never bypass CI checks without DevOps approval
- Never commit `.env` files, `appsettings.Development.json` with real values, or `local.settings.json`

## References

- [CONTRIBUTING.md](./CONTRIBUTING.md) — full PR process, branching, code review guidelines
- [AGENTS.md](./AGENTS.md) — AI review rules and severity definitions
