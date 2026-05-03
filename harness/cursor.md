---
kind: harness
name: cursor
binds_tools_via: filesystem
notes_for_user: |
  Open the serafina-agentic folder in Cursor. AGENTS.md will be loaded
  automatically. Tools bind via filesystem.
---

# Harness: Cursor

## Install

Open `serafina-agentic/` as a Cursor workspace. The AGENTS.md convention is
honored automatically.

For maximum portability:

```bash
bin/serafina bundle agent --out .cursor/rules/serafina.md
```

This places the bundled agent into `.cursor/rules/` so it's always loaded.

## State binding

Cursor's filesystem tools bind directly to `state/`. No adapter needed.

## Provider

Cursor uses its own model provider. The `bin/serafina eval` command can
still validate fixtures against any local provider you configure.
