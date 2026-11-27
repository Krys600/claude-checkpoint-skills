# Claude Code checkpoint skills

Three stack-agnostic Claude Code skills that run security, consistency and robustness checks while you develop, at three levels of depth.

| Skill | Scope | When to use |
|---|---|---|
| `checkpoint` | Current diff | After each step, before each commit |
| `checkpoint-feature` | Whole branch vs its base, plus independent review | Feature done, before merge |
| `checkpoint-release` | Whole repo and git history, go/no-go decision | Before tagging, deploying or publishing |

Each level runs the levels below it first.

## Principles

- **Evidence or it did not happen**: every result cites the command and its output; a missing tool is reported as `NOT CHECKED`, never as passed.
- **Report first, then fix**: issues outside the current task are listed with a proposed fix.
- **No global installs without asking**: uses tools already present, or throwaway containers with the code mounted read-only.
- **No-exec mode**: read-only manual review when requested or set in `.checkpoint.md`.
- **Stack detection**: the stack is detected from files present; no language is assumed.
- **Never ships by itself**: `checkpoint-release` stops at the report; it never tags, pushes or deploys.

## Install

Personal (all projects):

```bash
git clone https://github.com/Krys600/claude-checkpoint-skills.git
mkdir -p ~/.claude/skills
cp -r claude-checkpoint-skills/skills/* ~/.claude/skills/
```

Per project: copy `skills/*` into `<project>/.claude/skills/`.

Then ask Claude Code for `checkpoint`, `checkpoint-feature` or `checkpoint-release`, or let it trigger them from their descriptions.

## Optional project file: `.checkpoint.md`

Place it at the repository root to tune the checks:

```markdown
# Checkpoint settings

mode: exec            # or no-exec for read-only review

## Conventions
- Comments, identifiers and log messages in English
- Metric units only

## Exclude
- vendor/
- generated/

## Accepted risks
- MAJOR: container runs as root (needs raw sockets). Reason: ... Review: 2027-03-01
```

Accepted risks are not reported again until their review date has passed.

## Tools used when available

gitleaks, trufflehog, semgrep, bandit, ruff, mypy, shellcheck, shfmt, eslint, gosec, osv-scanner, pip-audit, npm audit, cargo audit, govulncheck, hadolint, trivy, checkov, syft.

## License

MIT
