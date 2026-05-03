---
kind: harness
name: claude-code
binds_tools_via: filesystem
notes_for_user: |
  Drop the bundled file into ~/.claude/skills/serafina/SKILL.md, or use this
  whole folder as a Claude Code project. Tools bind via filesystem reads/writes
  in state/.
---

# Harness: Claude Code

## Easiest install

```bash
cd serafina-agentic
bin/serafina bundle agent
mkdir -p ~/.claude/skills/serafina
cp dist/serafina.SKILL.md ~/.claude/skills/serafina/SKILL.md
```

Then in Claude Code: ask Serafina anything. Triggers from the bundle's
frontmatter route the conversation into the right skill.

## Multi-skill install

```bash
bin/serafina bundle skill soul-interview      --out dist/soul-interview.SKILL.md
bin/serafina bundle skill sacred-emergence    --out dist/sacred-emergence.SKILL.md
bin/serafina bundle skill oracle-conversation --out dist/oracle-conversation.SKILL.md
# ...
mkdir -p ~/.claude/skills
for f in dist/*.SKILL.md; do
  name=$(basename "$f" .SKILL.md)
  mkdir -p ~/.claude/skills/$name
  cp "$f" ~/.claude/skills/$name/SKILL.md
done
```

## State binding

Claude Code can read/write files via its built-in tools. Tools in
`tools/*.md` map to filesystem operations under `state/`. No additional
adapter needed.

## Caveat

Claude Code currently runs Anthropic models. The provider config is not
used in this harness — that only matters when running `bin/serafina eval`
locally.
