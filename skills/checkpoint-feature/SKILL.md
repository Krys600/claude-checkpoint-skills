---
name: checkpoint-feature
description: Feature-level security, consistency and robustness check of a whole branch against its base, with independent review. Use when a feature is done or before a merge.
---

# Checkpoint (feature level)

The second of three levels (`checkpoint`, `checkpoint-feature`, `checkpoint-release`). The core rules of the `checkpoint` skill apply here too: evidence for every result, `NOT CHECKED` rather than a silent pass, no global installs without asking, no-exec mode when requested, and project rules from `CLAUDE.md` / `.checkpoint.md`.

## Step 1: Scope

- Find the base: `git merge-base HEAD origin/main` (or `main`, `master`, or the branch the user names).
- Scope = `git diff <base>...HEAD` plus uncommitted changes.
- No git: the whole feature as the user describes it.

## Step 2: Run the quick level on the full scope

Load the `checkpoint` skill and run all its checks, but on **every file in the feature scope**, not only the latest diff.

## Step 3: Feature-level checks

**Tests**
- Run the full test suite, not only fast tests.
- New code paths, including the main error paths, have tests. List the untested ones.
- If there is no test suite, propose a minimal smoke test and say what it would cover.

**Static analysis (SAST)**
- `semgrep scan --config auto` (or the stack tool: bandit, gosec, eslint security plugins) on the scope.
- Review input handling end to end: where untrusted data enters, how it is validated, where it is used.

**Dependencies** (if any manifest or lock file changed)
- Known vulnerabilities: `osv-scanner`, `pip-audit`, `npm audit`, `cargo audit`, `govulncheck`, or `trivy fs`.
- New dependencies: is it needed, maintained, reasonably popular, and is its license compatible? Is the version pinned, and is the lock file updated?

**Containers and infrastructure** (if present in scope)
- `hadolint` on Dockerfiles; `trivy config` or `checkov` on Dockerfiles, compose, Kubernetes, Terraform.
- Base images pinned (tag at minimum, digest ideally), no `:latest`.
- Non-root user, no `privileged`, minimal capabilities, read-only filesystem where possible.
- Only needed ports published; internal services on internal networks.
- Healthcheck present; restart policy set; secrets passed by env file or secret, not baked into the image.

**Robustness**
- Error handling: no swallowed exceptions, clear messages, non-zero exit codes on failure.
- Network and I/O: timeouts set, retries bounded, behavior when a service is down.
- Idempotence: running twice is safe; partial failure leaves a recoverable state.
- Edge cases: empty input, very large files, names with spaces or special characters, missing permissions, full disk.
- Concurrency: locks or atomic writes where two runs could overlap.

**Consistency with the rest of the project**
- Docs match the code: README, `--help` output, config examples, `.env.example`, comments on changed functions.
- Every new setting or env var is documented with its default.
- Backward compatibility: changed config keys, file formats, CLI flags, APIs or schemas have a migration or a clear note.
- No duplicated logic that already exists elsewhere in the project.
- Logs: useful levels, no secrets or personal data, consistent format.

## Step 4: Independent review

Spawn a subagent that has **not** seen the development work. Give it only:
- the diff (`git diff <base>...HEAD`),
- the stated goal of the feature,
- the project rules from `CLAUDE.md` / `.checkpoint.md`.

Ask it to look for security issues, logic errors, missed edge cases and mismatches between goal and implementation, and to return findings in the report format below. Merge its findings into the report, marking them `[review]`. If no subagent tool is available, say so under Not checked.

## Step 5: Report

```
CHECKPOINT feature: <branch> vs <base> (<N files, +X/-Y>)
Verdict: PASS | PASS WITH WARNINGS | BLOCKED

BLOCKER  path:line  <issue>  -> <fix>
MAJOR    ...
MINOR    ...

Tests:       <passed/failed/skipped>, untested paths: ...
Dependencies: <new/updated>, vulnerabilities: ...
Checked:     ...
Not checked: ... (reason)
```

Severity and verdict rules are the same as in `checkpoint`. A failing test or a known vulnerability with a fix available in a direct dependency is at least MAJOR; an exploitable one is a BLOCKER.
