---
kind: harness
name: generic-mcp
binds_tools_via: mcp
notes_for_user: |
  Run a small MCP server that exposes serafina/ritual.list, serafina/memory.read,
  etc. The bundled agent declares the methods it expects; your MCP impl reads
  and writes state/*.json.
---

# Harness: Generic MCP Server

## What this enables

Any LLM client that speaks MCP (Claude Desktop, Cursor, Zed, custom
runtimes) can use Serafina's tools by pointing at an MCP server.

## Required methods

The MCP server should expose these methods (one per `tools/*.md`):

| Method                          | Maps to                                |
| ------------------------------- | -------------------------------------- |
| `serafina/memory.read`          | `tools/memory.read.md`                 |
| `serafina/memory.write`         | `tools/memory.write.md`                |
| `serafina/ritual.list`          | `tools/ritual.list.md`                 |
| `serafina/ritual.upsert`        | `tools/ritual.upsert.md`               |
| `serafina/conversation.list`    | `tools/conversation.list.md`           |
| `serafina/conversation.append`  | `tools/conversation.append.md`         |
| `serafina/journey.get-progress` | `tools/journey.get-progress.md`        |
| `serafina/journey.mark-complete`| `tools/journey.mark-complete.md`       |
| `serafina/breakthrough.save`    | `tools/breakthrough.save.md`           |
| `serafina/tts.speak`            | `tools/tts.speak.md`                   |

Each method's I/O matches the `input_schema` / `output_schema` declared in
the corresponding tool file.

## Reference implementation (sketch)

```python
# Sketch only — minimal MCP wrapper around state/
from mcp.server import Server
import json, pathlib

ROOT = pathlib.Path(".../serafina-agentic")
STATE = ROOT / "state"
server = Server("serafina")

@server.method("serafina/ritual.list")
def ritual_list(limit: int = 7):
    files = sorted(
        (STATE / "rituals").glob("*.json"),
        reverse=True,
    )[:limit]
    return [json.loads(f.read_text()) for f in files]

# ... and so on
```

## Why MCP

Once Serafina's tools are exposed via MCP, any compliant agent runtime
gets them for free — no further adapter needed.
