---
kind: harness
name: droid
binds_tools_via: filesystem
notes_for_user: |
  Place the bundled file at .factory/droids/serafina.md or load via
  AGENTS.md convention. Tools bind via filesystem.
---

# Harness: Droid (Factory)

## Install

```bash
bin/serafina bundle agent --out .factory/droids/serafina.md
```

Or use the multi-skill install:

```bash
mkdir -p .factory/droids
for skill in soul-interview sacred-emergence oracle-conversation \
             daily-ritual journey-status admin-petra; do
  bin/serafina bundle skill $skill --out .factory/droids/serafina-$skill.md
done
```

Each becomes a callable subagent.

## State binding

Droid has full filesystem tools. Tools in `tools/*.md` map to file
operations under `state/`.
