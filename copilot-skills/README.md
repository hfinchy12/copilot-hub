# Copilot Skills

This directory is the single source of truth for Copilot Hub skills.

## Creating a Skill

1. Create a folder for the skill with a `SKILL.md` file:
   ```text
   copilot-skills/<skill-name>/SKILL.md
   ```
2. Add YAML frontmatter followed by the skill instructions:
   ```markdown
   ---
   name: my-skill
   description: Short description of what the skill does and when Copilot should use it.
   ---

   # My Skill

   Write the step-by-step instructions here.
   ```
   - `name` defaults to the folder name and becomes the slash command (`/<name>`).
   - `description` is how Copilot decides when to invoke the skill—include what it does and trigger phrases.
   - Optional frontmatter flags:
     - `disable-model-invocation: true` — prevents Copilot from auto-invoking the skill (slash command only).
     - `user-invocable: false` — hides the slash command (model-invoked only).

## Registering This Directory (Recommended)

Register `copilot-skills/` once so Copilot CLI loads all skills in this folder live (no copying required):

```bash
copilot skill add /path/to/copilot-hub/copilot-skills
```

After this one-time registration, any new `<skill-name>/SKILL.md` added under `copilot-skills/` is discovered automatically on the next session.

## Adding a Single Skill to Personal Skills

If you instead want to copy an individual skill into `~/.copilot/skills/<name>/SKILL.md`:

```bash
copilot skill add ./copilot-skills/<skill-name>/SKILL.md
```

> **Note on precedence:** Personal skills (`~/.copilot/skills/`) take precedence over registered custom directories (`skillDirectories`). Avoid keeping a copy in `~/.copilot/skills/` for a skill already loaded from `copilot-skills/`, or edits here will be shadowed.

## Verifying and Managing Skills

```bash
copilot skill list                  # List loaded skills and check for load errors
copilot skill enable <name>         # Enable a disabled skill
copilot skill disable <name>        # Disable a skill
copilot skill remove <name-or-dir>  # Remove a personal/project skill or unregister a directory
```
