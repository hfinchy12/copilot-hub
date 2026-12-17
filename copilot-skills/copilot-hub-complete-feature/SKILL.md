---
name: copilot-hub-complete-feature
description: Mark a Copilot Hub feature as complete (or abandoned), update its meta.yaml and FEATURE.md, and move its folder into features/archived/. Use for /copilot-hub-complete-feature or requests to complete or archive a feature.
---

# Copilot Hub Complete Feature

Close out a feature in `features/` and move it to `features/archived/`.

## Workflow

1. **Identify the feature**:
   - If the user did not name a feature, list the non-archived folders in `features/` and use `ask_user` to select which feature to archive, whether the outcome is `completed` or `abandoned`, and an optional closing note.
   - Verify `features/<feature-name>/` exists.
   - Verify `features/archived/<feature-name>/` does **not** already exist. If a folder with the same name already exists in `features/archived/`, stop and ask the user how to resolve the conflict rather than overwriting it.

2. **Update feature files before moving**:
   - **`meta.yaml`** (if present):
     - Set `status: archived`
     - Set `updated_at: <today YYYY-MM-DD>`
     - Update any `prs` entries if the user provided final PR states.
   - **`FEATURE.md`** (if present):
     - Record a concise archival/completion line with today's date (`YYYY-MM-DD`), outcome (`Completed` or `Abandoned`), and any closing note provided by the user.

3. **Move to archive**:
   - Ensure `features/archived/` exists.
   - Move `features/<feature-name>` to `features/archived/<feature-name>`.

4. **Check linked work items (approval required)**:
   - Check `meta.yaml` and `FEATURE.md` for any linked ADO user stories or tasks.
   - If one or more work items are linked, use `ask_user` to ask whether any of their statuses should be updated and to which state.
   - Never modify external work items without explicit user approval. If approved, verify valid states first, perform the update via the configured MCP server, and confirm the saved result.

5. **Confirm**:
   - Report the archived path (`features/archived/<feature-name>/`), any file updates made, and any work-item updates performed (or skipped).
