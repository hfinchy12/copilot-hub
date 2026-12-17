# Copilot Hub

A lightweight workspace template for managing multi-repository development with GitHub Copilot CLI—combining global workflow rules (`AGENTS.md`), structured per-feature tracking (`features/`), and reusable skills (`copilot-skills/`).

## Structure

```text
copilot-hub/
├── AGENTS.md                 # Global Copilot CLI instructions and workflow rules
├── copilot-skills/           # Custom skills registered via `copilot skill add`
│   ├── ado-check/            # Read-only Azure DevOps sprint story snapshot (template)
│   ├── copilot-hub-statuses/ # Table of active (non-archived) features
│   ├── copilot-hub-new-feature/      # Scaffold a new feature folder + meta.yaml + FEATURE.md
│   ├── copilot-hub-complete-feature/ # Mark a feature done/abandoned and archive it
│   └── copilot-hub-spike-session/    # Lightweight ad-hoc session without feature overhead
└── features/                 # Local feature folders (gitignored)
    └── archived/             # Completed/abandoned features (gitignored)
```

## Quick Start

1. Customize `AGENTS.md` with your repository table, relations, and (optionally) Azure DevOps organization.
2. Register `copilot-skills/` once with Copilot CLI:
   ```bash
   copilot skill add /path/to/copilot-hub/copilot-skills
   ```
3. Verify skills loaded cleanly:
   ```bash
   copilot skill list
   ```
4. Launch `copilot` from the `copilot-hub/` directory and use slash commands like `/copilot-hub-new-feature`, `/copilot-hub-statuses`, `/copilot-hub-complete-feature`, or `/copilot-hub-spike-session`.
