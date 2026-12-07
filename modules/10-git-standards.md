# 10 — Git Standards

---

## 1. Purpose and Scope

This module defines version-control discipline across branching, staging, commit hygiene, diff inspection, integration, history preservation, and publication verification.

---

## 2. Core Principles

1. **Preserve user work and history.** Never run destructive commands that silently erase uncommitted edits or unbacked history.
2. **Stage intentionally.** Every commit should represent a coherent, reviewable unit of work—never an accidental sweep of unrelated or untracked files.
3. **Inspect the actual diff.** Never trust an editor summary, commit message, or AI report without reading the full diff.
4. **Verify every state transition separately.** Local commit ≠ remote push ≠ tagged release ≠ live deployment.

---

## 3. Branching and Workspace Hygiene

- **Protected Primary Branch (`main`):** Keep `main` clean, buildable, and verified. For multi-step features or risky refactors in Tier 2/3 projects, use short-lived feature/fix branches (`feat/<topic>`, `fix/<topic>`, `docs/<topic>`, `refactor/<topic>`).
- **Pre-Rewrite Safety Backups:** Before any history rewrite, filter, or high-risk migration, create an explicit preserved backup branch (for example, `backup-pre-<operation>`) pointing to the verified pre-change commit hash, and record both branch name and commit SHA.
- **Forbidden Unapproved Destructive Commands:** Do NOT run `git reset --hard`, `git clean -fd`, `git checkout --`, `git push --force` on shared branches, or equivalent destructive operations that discard user modifications unless explicitly authorized after inspecting what would be lost.

---

## 4. Commit and Staging Standards

### Recommended Commit Format (Conventional Commits)

Use concise, descriptive commit messages following `<type>(<optional-scope>): <imperative summary>`:

- `feat:` New capability or module behavior
- `fix:` Bug fix or defect remediation
- `docs:` Documentation, playbook modules, ADRs, changelogs
- `refactor:` Structural improvement without changing external behavior
- `test:` Adding or updating tests
- `chore:` Maintenance, version bumps, build/CI config

### Staging Discipline

- Inspect `git status` and `git diff` before staging so temporary files, secrets, local IDE state, or unrelated edits are excluded.
- Keep commits cohesive: avoid mixing an unrelated reformatting sweep with a security or business-logic change.
- For AI-assisted batches, stage only after verifying file contents and diff integrity—never auto-commit or auto-push without explicit release authorization.

---

## 5. Diff Review, Integration, and Publication Verification

### Full Diff Inspection Checklist

Before approving or merging any substantial batch:
1. Check `git status` for unexpected untracked, deleted, or renamed files.
2. Inspect `git diff` / `git diff --cached` line by line for accidental deletions, empty placeholder files, partial edits, leaked secrets, or out-of-scope modifications.
3. Verify that renames or rebranding changes updated all references consistently across code, configs, CI, and docs.

### Publication Verification

When authorized to push a branch or release:
- Verify **local `HEAD`**, **remote tracking branch (`origin/<branch>`)**, and **`git ls-remote origin refs/heads/<branch>`** match the exact intended commit SHA.
- Confirm the working tree is clean afterward.
- Never claim a commit is published based solely on `git commit` succeeding locally.

### Workflow Execution Discipline

- Avoid tight polling loops against remote CI or background tasks; rely on asynchronous notifications or bounded checks when needed.
- Remember that local CI workflow validation (e.g., `actionlint`) verifies YAML syntax and static schema only—not remote runner permissions, secrets, or job startup.

---

## 6. Common Mistakes and Anti-Patterns

- **Blind `git add .`:** Sweeping `.env` files, build artifacts, or scratch scripts into commit history.
- **Diff blindness:** Merging based on "looks good in summary" and missing dropped lines, half-finished edits, or broken imports.
- **Partial agent edits:** Leaving half of a rename or migration behind across uncommitted files or secondary directories.
- **Destructive recovery shortcuts:** Running `git reset --hard` or `git clean` when confused, wiping valuable uncommitted work.
- **Conflating commit with push:** Assuming remote `origin/main` reflects local changes before verifying `git ls-remote`.

---

## 7. Verification and Acceptance Criteria

Git discipline is satisfied when:

1. Working tree state is inspected before and after edits, preserving all pre-existing user changes.
2. Every commit is coherent, non-destructive, and backed by an inspected diff.
3. Risky history operations preserve an explicit backup branch and commit SHA.
4. Any publication claim verifies matching commit SHAs across `HEAD`, `origin/<branch>`, and `git ls-remote`.

---

## 8. Cross-References

- [04 — Repository Standard](./04-repository-standard.md) — Repository layout, `.gitignore`, and rebranding inventories.
- [09 — Documentation Standards](./09-documentation-standards.md) — Honest handoff and provenance reporting.
- [23 — Testing Strategy](./23-testing-strategy.md) — Pre-integration verification gates.
- [Independent Review & Handoff Prompt](../templates/independent-review-and-handoff-prompt.md)
