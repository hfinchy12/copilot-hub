---
name: copilot-hub-statuses
description: Display the status of all non-archived Copilot Hub features by reading each feature's meta.yaml (with fallback to FEATURE.md). Use for /copilot-hub-statuses or requests to list active features and their statuses.
---

# Copilot Hub Statuses

Produce a read-only overview of all active (non-archived) features in Copilot Hub.
Do not modify any files, git state, or external issue trackers.

## Scope

- Base directory: `features/` (relative to the Copilot Hub workspace root)
- Exclude the `archived/` folder and hidden entries (such as `.DS_Store`).
- Honor optional user filters (for example: filter by `relation`, filter by `status` such as `in-progress`, or include archived features if explicitly requested).

## Data Collection

For each non-archived directory under `features/`:

1. **Prefer `meta.yaml`** when present:
   - Read `name`, `title`, `status`, `relation`, `created_at`, `updated_at`, `ado`, `repos`, `prs`, and `tags`.
2. **Fallback when `meta.yaml` is missing**:
   - Inspect `FEATURE.md` (or `NOTES.md` if `FEATURE.md` is absent) for a heading, status line, relation, and work-item/PR references.
   - Use the file's last-modified date (`YYYY-MM-DD`) as `updated_at`.
   - Mark status clearly as inferred (e.g., `untracked` or inferred state) and note that `meta.yaml` is missing.

## Output Format

1. Show a concise count summary at the top (total active features, count with `meta.yaml` vs legacy without `meta.yaml`).
2. Render a Markdown table sorted by `updated_at` descending (newest first), with columns:
   - **Feature** (`name`)
   - **Status**
   - **Relation**
   - **Updated** (`YYYY-MM-DD`)
   - **ADO** (IDs, or `—`)
   - **PRs / Notes** (open/draft PR numbers or a brief one-line status cue)
3. Keep each row concise so the full table is easy to scan in the terminal.
