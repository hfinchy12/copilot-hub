---
name: copilot-hub-spike-session
description: Start a lightweight Copilot Hub spike session for quick ad-hoc work that does not belong to a tracked feature (such as checking ADO, quick bug investigations, or one-off questions). Use for /copilot-hub-spike-session or requests for a quick/ad-hoc spike session.
---

# Copilot Hub Spike Session

Run a lightweight, ad-hoc session for quick work that does **not** belong to a tracked feature (for example: checking ADO, investigating a bug, answering a codebase question, or one-off maintenance).

## Session Behavior

- **Skip feature overhead**:
  - Do **not** prompt the user to link a work item (unless they explicitly bring one up).
  - Do **not** create a `features/<name>/` folder, `FEATURE.md`, `meta.yaml`, or `NOTES.md`.
- **Keep Copilot Hub safety rules active**:
  - Respect repository relations from `AGENTS.md` when inspecting or editing code.
  - Never commit changes without explicit user approval.
  - If a PR is ever created, use Conventional Commit titles (`<type>: <summary>`).
  - Never modify external work item states without explicit user approval.
  - Clean up any temporary Playwright screenshots if Playwright is used.

## Escalating to a Feature

- If the spike grows into multi-step implementation work that warrants tracking, briefly offer to promote it into a tracked feature using `/copilot-hub-new-feature`—do not create feature files automatically without approval.

## On Invocation

Acknowledge concisely that spike mode is active (no feature folder or work-item tracking) and proceed directly with the user's request, or wait for their task if none was included.
