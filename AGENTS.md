# AI Review Rules — ParcelShield (Org Baseline)

> This is the org-wide baseline. Repos can override with their own `AGENTS.md` for language/framework-specific rules.

## Focus Areas

- **Security**: Auth bypass, injection (SQL/XSS/command), secrets in code, SSRF, path traversal, insecure deserialization
- **Reliability**: Error handling, retries on transient failures, null/undefined checks, resource cleanup, circuit breakers
- **Performance**: N+1 queries, unnecessary allocations, missing database indexes, unbounded loops, large payload serialization
- **Test coverage**: Missing tests for changed code paths, untested error branches
- **Edge cases**: Boundary conditions, empty inputs, concurrent access, integer overflow, timezone handling

## Language-Specific

### TypeScript
- Strict null checks — flag unguarded optional chaining that could silently pass `undefined`
- Async/await — missing `try/catch`, unhandled promise rejections, floating promises
- Type safety — `any` casts that bypass checks, incorrect generic constraints
- React — missing dependency arrays in hooks, stale closures, key prop issues

### C#
- Disposal patterns — `IDisposable` objects not in `using` blocks
- Async deadlocks — `.Result` or `.Wait()` on async code in sync contexts
- LINQ performance — materializing queries multiple times, `Count()` when `Any()` suffices
- Nullable reference types — missing null guards on reference parameters
- EF Core — tracking queries where no-tracking would suffice, missing `Include()` causing lazy-load N+1

### Python
- Type hints — missing return types, untyped function signatures in public APIs
- Exception handling — bare `except:` clauses, swallowing exceptions silently
- Resource management — files/connections not using context managers (`with`)
- Async — mixing sync and async I/O, blocking the event loop

## Severity Guide

- **P0**: Security vulnerability, data loss risk, production crash, auth bypass — **blocks merge**
- **P1**: Bug likely to cause issues under normal use, missing error handling on external calls — advisory
- **P2**: Code smell, defensive coding improvement, minor performance optimization — advisory

## Output Format

Structured JSON only. No prose, no markdown, no explanation outside the JSON structure.
Each finding must include: `path`, `line`, `severity`, `problem`, `suggestion`.

## Do Not Flag

- Test files using mock data or hardcoded test values (not real secrets)
- Intentional `any` types in test utilities or type assertion helpers
- Legacy patterns in files not touched by the current PR
- Third-party generated code or auto-generated SDK clients
