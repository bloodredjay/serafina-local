---
kind: tool
name: memory.read
description: Read a named slice of persisted state for the current user.
input_schema:
  type: object
  required: [key]
  properties:
    key:
      type: string
      description: One of the state names declared in state/*.schema.md.
output_schema:
  type: object
  description: Whatever JSON the matching state file contains, or null if absent.
bindings:
  filesystem: |
    Resolve `key` to state/<key>.json (or state/<key>/ for folder-storage).
    Read and parse JSON. Return null if the path does not exist.
  mcp: serafina/memory.read
  stub: null
---

# memory.read

Generic getter. Prefer the specific tools (`ritual.list`, `conversation.list`,
etc.) when they exist — those return narrower, easier-to-use shapes.

## Example

Input:
```json
{ "key": "blueprint" }
```

Output:
```json
{ "origin": "...", "message": "...", "audience": "..." }
```
