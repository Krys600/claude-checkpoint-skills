---
name: checkpoint
description: Quick security and consistency check on the current diff. Use after each development step, before a commit, or when the user says checkpoint.
---

# Checkpoint (quick level)

A fast check on **what changed since the last checkpoint**. Aim for one to three minutes. It is the first of three levels:

| Level | Skill | Scope | When |
|---|---|---|---|
| Quick | `checkpoint` | Current diff | Each step, before each commit |
| Feature | `checkpoint-feature` | Whole branch or feature against its base | Feature done, before merge |
| Release | `checkpoint-release` | Whole repository and its history | Before tagging, deploying or publishing |

If the user asks for a deeper check, switch to the matching skill. Each deeper level runs the levels below it first.

## Core rules (all levels)

1. **Evidence or it did not happen.** Every "OK" cites the command and its relevant output. If a tool is missing or a check was skipped, report it as `NOT CHECKED`, never as passed.
2. **Report first, then fix.** Fix issues inside the current task's scope directly. For anything else, list it and propose the fix.
3. **Install nothing globally without asking.** Use tools already present. Otherwise, offer to run them as throwaway containers with the code mounted read-only, for example `docker run --rm -v "$PWD":/src:ro <official-image> ...`. If neither works, do a manual review and say so.
4. **No-exec mode.** If the user asks for it, or `.checkpoint.md` sets `mode: no-exec`, run no tools. Read the code and produce the same report, marking each item `REVIEWED (manual)`.
5. **Stack-agnostic.** Detect the stack from the files present (see below). Never assume a language.
6. **Project rules.** Read `CLAUDE.md` and `.checkpoint.md` at the repo root if they exist. `.checkpoint.md` can hold project conventions, paths to exclude, and accepted risks (each with a reason and a review date). Do not report accepted risks again unless their review date has passed.

## Step 1: Scope

- Git repo: `git status --porcelain` and `git diff HEAD --stat` (staged, unstaged and untracked files).
- No git: the files created or modified in this session.
- Skip generated, vendored and lock files for review, but keep lock files for the dependency check.

## Step 2: Detect the stack

| Marker | Lint / format / types | Security |
|---|---|---|
| `*.py`, `pyproject.toml`, `requirements*.txt` | ruff, mypy | bandit |
| `*.sh`, shebang `bash`/`sh` | shellcheck, shfmt -d | (patterns below) |
| `package.json`, `*.ts`, `*.js` | eslint, tsc --noEmit, prettier --check | npm audit (feature level) |
| `go.mod` | go vet, gofmt -l | gosec |
| `Cargo.toml` | cargo clippy, cargo fmt --check | cargo audit (feature level) |
| `Dockerfile`, `Containerfile` | hadolint | (feature level) |
| `compose*.yml`, `docker-compose*.yml` | `docker compose config -q` | (patterns below) |
| `*.yml`, `*.yaml`, `*.json`, `*.toml` | Syntax parse | (patterns below) |
| Anything else | Read and review manually | Patterns below |

Run linters on **changed files only** at this level.

## Step 3: Checks

**Secrets**
- `gitleaks protect --staged` or `gitleaks detect --no-git --source <changed files>` if available.
- Otherwise, grep the diff for: `password=`, `passwd`, `secret`, `token`, `api[_-]?key`, `BEGIN .*PRIVATE KEY`, `AKIA[0-9A-Z]{16}`, `ghp_`, `xox[bp]-`, `sk-`, long base64 or hex strings next to an `=`.
- Check that `.env` and similar files are in `.gitignore` and that a sanitized `.env.example` exists when env vars are used.

**Dangerous patterns in the diff**
- Code execution: `eval`, `exec`, `shell=True`, `os.system`, backticks or `$(...)` around user input, `curl ... | sh`.
- Injection: SQL, shell or path built by string concatenation from input, missing path normalization (`../`).
- TLS and auth turned off: `verify=False`, `curl -k`, `--insecure`, `InsecureSkipVerify`, `NODE_TLS_REJECT_UNAUTHORIZED=0`.
- Permissions: `chmod 777`, `privileged: true`, running as root without need, `0.0.0.0` binds or published ports that are not needed.
- Destructive commands: `rm -rf` with an unquoted or possibly empty variable, missing `set -euo pipefail` in new bash scripts.
- Unsafe deserialization: `pickle.loads`, `yaml.load` without SafeLoader, and similar.
- Secrets or personal data written to logs.

**Consistency**
- Linter, formatter and type checker on changed files.
- Fast tests that cover the changed area, if a test suite exists.
- Leftovers: debug prints, commented-out blocks, new TODO/FIXME, temporary files, hardcoded local paths.
- Naming and style match the surrounding code.
- Project conventions from `CLAUDE.md` / `.checkpoint.md` (for example: comments, logs and identifiers in English; metric units).
- Config files parse and every referenced file, variable or service exists.

## Step 4: Report

Use this format, keeping it short when everything is clean:

```
CHECKPOINT quick: <scope, e.g. 4 files, +120/-30>
Verdict: PASS | PASS WITH WARNINGS | BLOCKED

BLOCKER  path/file.ext:42  <issue>  -> <proposed fix>
MAJOR    ...
MINOR    ...

Checked:     <check> (<tool/command>) ...
Not checked: <check> (<reason>) ...
```

Severity:
- **BLOCKER**: exposed secret, exploitable injection, data loss risk, broken build or failing tests. Do not commit until fixed.
- **MAJOR**: real security or robustness weakness, missing error handling on a likely path, docs now wrong.
- **MINOR**: style, naming, small cleanup.
- **INFO**: note for later, no action needed.

The verdict is BLOCKED if any BLOCKER remains, PASS WITH WARNINGS if any MAJOR remains, otherwise PASS.
