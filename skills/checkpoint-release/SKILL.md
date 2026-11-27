---
name: checkpoint-release
description: Full pre-release audit of the whole repository: secrets in history, supply chain, images, versioning, rollback, go/no-go. Use before tagging, deploying or publishing.
---

# Checkpoint (release level)

The third and deepest level (`checkpoint`, `checkpoint-feature`, `checkpoint-release`). The core rules of the `checkpoint` skill apply: evidence for every result, `NOT CHECKED` rather than a silent pass, no global installs without asking, no-exec mode when requested, and project rules from `CLAUDE.md` / `.checkpoint.md`.

Scope: **the whole repository and its git history**, as it will be released.

This level takes longer. Set up a task list with one item per section below so progress is visible.

## Step 1: Run the feature level on the whole repo

Load `checkpoint-feature` and run it with the scope set to the entire repository (or everything since the previous release tag: `git describe --tags --abbrev=0`).

## Step 2: Release-level checks

**Secrets, including history**
- `gitleaks detect` (full history) or `trufflehog git file://.`.
- A secret found in history is a BLOCKER even if it was later deleted: it must be **revoked and rotated**, not just removed. Rewriting history is optional and comes after rotation.

**Supply chain**
- Full vulnerability scan of all dependencies, including transitive ones.
- License inventory; flag anything incompatible with the project's license or intended use.
- Generate an SBOM (`syft . -o spdx-json` or `trivy fs --format cyclonedx`) if the project is distributed.
- Lock files committed and consistent with manifests.
- CI workflows: third-party actions pinned by commit SHA, minimal token permissions, no secrets printed, no untrusted input interpolated into shell steps.
- Downloads in build scripts or Dockerfiles are checksum-verified.

**Built artifacts**
- Build from a clean checkout (`git clone` to a temp dir or `git stash -u` + clean build) to prove nothing depends on local state.
- Container images: `trivy image <image>` on the built image; check size, user, exposed ports, and that no build secrets, `.git`, `.env` or test data ended up inside (`.dockerignore` present and correct).
- Reproducibility: pinned toolchain and base image versions.

**Versioning and documentation**
- Version number consistent everywhere (manifest, code constant, image tag, docs) and follows the project's scheme (semver by default).
- CHANGELOG or release notes updated: new features, fixes, **breaking changes and migration steps**, security fixes.
- README install and usage instructions work as written for a new user.
- License file present.

**Operations**
- Upgrade path from the previous version tested or at least described: config changes, data or schema migrations.
- Rollback plan: how to return to the previous version, and whether data migrations are reversible. Backups taken before destructive migrations.
- Default configuration is secure (no default passwords, debug off, auth on, minimal exposure).
- Observability: errors are logged in a way someone can act on; health endpoints or checks exist for services.

**Final independent review**
Spawn a fresh subagent with only the release diff since the last tag, the changelog, and the project rules. Ask it to judge whether the release is safe to ship and to list anything that should block it. Merge its findings marked `[review]`.

## Step 3: Go/no-go report

```
CHECKPOINT release: <version> (<since tag X: N commits, M files>)
Decision: GO | GO WITH ACCEPTED RISKS | NO-GO

BLOCKER  ...
MAJOR    ...
MINOR    ...

Secrets (incl. history): ...
Vulnerabilities: <critical/high/medium/low>, fixable: ...
Licenses: ...
Artifacts: clean build <yes/no>, image scan ...
Version/changelog: ...
Rollback plan: ...
Checked:     ...
Not checked: ... (reason)
```

Decision rules:
- **NO-GO** if any BLOCKER remains.
- **GO WITH ACCEPTED RISKS** only if every remaining MAJOR is explicitly accepted by the user. Offer to record each one in `.checkpoint.md` under accepted risks with a reason and a review date.
- **GO** otherwise.

Never tag, push, publish or deploy as part of this skill. It ends with the report and the decision; the user decides what happens next.
