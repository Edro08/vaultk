# Agent Instructions — Vaultk

Vaultk es una aplicación Android para abrir y gestionar archivos KDBX.

Read the applicable specifications in `docs/specs/` and mockups in `docs/mockups/` (when present) before modifying code:
- `docs/specs/prd.md`: product scope, user stories, and acceptance criteria *(created in Product step)*.
- [`docs/specs/design.md`](docs/specs/design.md): UI design specification and references to interactive mockups in [`docs/mockups/index.html`](docs/mockups/index.html).
- [`docs/specs/architecture.md`](docs/specs/architecture.md): package boundaries, dependency direction, and composition rules.

## Context and Progress Tracking

Agents use `agents/context/` to maintain living project context and verification gates across sessions:
- [`agents/context/history.md`](agents/context/history.md): chronicle of project milestones, phases, and snapshots in reverse chronological order (most recent first).
- [`agents/context/fases.md`](agents/context/fases.md): implementation phases, roadmaps, and step-by-step checklists.
- `agents/context/code-review.md`: code & architecture review log and `Gate 3` consultant iterations (`STATUS: PASS | FAIL`) *(created/updated in Step 5)*.
- `agents/context/qa-report.md`: integration and E2E verification report (`STATUS: PASS | FAIL`) *(created in Step 6: QA)*.
- `agents/context/security-report.md`: security hardening and vulnerability audit report (`STATUS: PASS | FAIL`) *(created in Step 7: Security, when opted in)*.

## Repository Standards

- **Relative paths only**: All documentation links, scripts, and configs must remain path-agnostic from the repository root backwards.
- **Commit convention**: Every commit must start with the active branch name followed by `: ` (`<branch-name>: <change description>`).
- **Explicit Git consent**: Never run `git commit` or `git push` autonomously; follow the active Git skill (e.g., `edro-git`) when the user requests a commit.
