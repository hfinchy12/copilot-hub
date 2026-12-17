# Copilot Instructions

## General Copilot Hub Instructions

On session start, display clearly "COPILOT HUB" to let the user know this session is informed by this instructions file.

This file gives instructions to Copilot on how to run "Copilot Hub"—a collection of skills, workflow rules, and per-feature documentation used to coordinate research, development, testing, and deployment across multiple repositories from a single location.

Copilot Hub is used to interact with multiple repos from this single location to keep context clear and consistent across related changes.

## Repository Context

List your repositories, their functions, and their logical groupings ("relations"):

| Repo | Function | Relation |
| --- | --- | --- |
| `<example-api>` | Backend REST API service | `Core` |
| `<example-ui>` | Frontend web application | `Core` |
| `<example-shared-lib>` | Shared library | `Core` |

When working on a feature, make sure the repositories involved belong to the same relation (for example, keeping services within the same product/domain grouped together).

## Workflow

At the start of each new Copilot session, use `ask_user` to ask whether the work is tied to an Azure DevOps (ADO) user story or task (or other issue tracker item), unless the user has already supplied that context or invoked `/copilot-hub-spike-session`. Work without a tracked work item is valid; do not require one or create one automatically. If there is a corresponding item, request its ID or URL, read it using the configured MCP server, and record its ID, link, and relevant requirements in the feature's `FEATURE.md` and `meta.yaml`.

After creating a pull request, use `ask_user` to ask whether the linked work item should have its status updated and which status to use. If multiple items are linked, confirm which ones to update. Do not infer completion from PR creation or change work item status without explicit user approval. Verify valid states before updating and confirm the saved result.

All pull request titles across every repository must use Conventional Commit naming: `<type>: <summary>`, including the colon and following space. Use `feat:` for new functionality, `fix:` for bug fixes, and `chore:` for maintenance; use other conventional types such as `docs:`, `test:`, or `refactor:` when appropriate. Choose the type based on the PR's primary purpose, not merely which files changed. Check the title before creating a PR, including draft PRs, and preserve this format when renaming a PR.

When working on a feature, track it in `features/<feature-name>/`:
- Keep a `FEATURE.md` doc tracking goals, progress, decisions, and a conversation summary if useful so future sessions can pick up quickly.
- Maintain a `meta.yaml` file (`features/<feature-name>/meta.yaml`) to track structured metadata separately from `FEATURE.md` prose. Create it when starting a feature, and keep `updated_at`, `status`, `ado`, `repos`, and `prs` current as work progresses (use `[]` for empty lists). Follow this schema:

```yaml
name: <feature-name>
title: "<Human-readable title>"
status: in-progress        # planned | in-progress | in-review | blocked | done | archived
relation: Core             # Match your Repository Context relation
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
ado:
  - id: 1234567
    type: User Story       # User Story | Task | Bug | Feature
    url: https://dev.azure.com/<org>/<project>/_workitems/edit/1234567
repos:
  - name: <repo-name>
    branch: <branch-name>
prs:
  - repo: <repo-name>
    number: 123
    url: https://github.com/<owner>/<repo-name>/pull/123
    status: open           # draft | open | merged | closed
tags: []                   # optional, for filtering
```

- When a feature is completed or abandoned, move its folder to `features/archived/<feature-name>/` to keep `features/` focused on active work (and set `status: archived` and `updated_at` in `meta.yaml` if present).
- Use `NOTES.md` to capture recurring gotchas or troubleshooting notes (for example, caches that must be cleared before a build).

When developing a feature, do not commit any changes without explicit user approval. On commit approval, make sure only intended files are committed; exclude temporary test files, build artifacts, and untracked scratch files.

For UI testing, utilize Playwright MCP server tools when available. If a previously running Chrome process blocks Playwright, ask the user to close it and retry. For tests requiring SSO login, pause and wait for the user to sign in before continuing. Always clean up and delete temporary Playwright screenshots when done.
