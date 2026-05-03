# serafina-agentic

A markdown-only refactor of the Serafina Gateway — every prompt, protocol, skill,
tool contract, and state schema lives in `.md` files an LLM can read and run
directly. The original Next.js app is replaced by a thin agentic folder that
any LLM harness (Claude Code, Cursor, Droid, OpenAI Assistants, MCP, LM Studio,
vLLM, Ollama) can execute.

## Why

The serafina-gateway codebase had its substance in five prompt files, three
agents, and a database schema. Everything else was Next.js plumbing. This
folder keeps the substance and drops the plumbing.

## Quick start

```bash
pip install -r requirements.txt
chmod +x bin/serafina

# 1. Validate the folder
bin/serafina lint

# 2. Bootstrap state files
bin/serafina state init

# 3. Configure a local LLM (LM Studio is the default)
#    Open LM Studio, load any chat model, click "Start Server" on port 1234.
bin/serafina provider doctor

# 4. Run the eval gate against a fixture
bin/serafina eval soul-interview --fixture skills/soul-interview/fixtures/01-grief-response.md

# 5. Generate the portable bundle for any agent
bin/serafina bundle agent
# → dist/serafina.SKILL.md
```

## Provider configuration

Defaults to LM Studio at `http://localhost:1234/v1`. Switch via env or
`serafina.toml`:

```bash
# LM Studio (default)
SERAFINA_PROVIDER=lm-studio bin/serafina eval soul-interview

# vLLM
SERAFINA_PROVIDER=vllm SERAFINA_BASE_URL=http://localhost:8000/v1 \
  SERAFINA_MODEL=meta-llama/Llama-3.3-70B-Instruct \
  bin/serafina eval soul-interview

# OpenAI
SERAFINA_PROVIDER=openai SERAFINA_API_KEY=sk-... SERAFINA_MODEL=gpt-4o \
  bin/serafina eval soul-interview

# Anthropic
SERAFINA_PROVIDER=anthropic SERAFINA_API_KEY=sk-ant-... \
  SERAFINA_MODEL=claude-opus-4-7 bin/serafina eval soul-interview
```

Ready-made configs in `examples/`.

## Folder map

See `AGENTS.md` for the boot sequence. See `manifest.md` (auto-generated) for
an index of every skill and tool.

## CLI reference

```
serafina lint                              Validate the folder against all gates.
serafina manifest [--check]                Regenerate or verify manifest.md.
serafina state init [--force]              Create empty state files from schemas.
serafina state validate                    Check state files conform.
serafina provider doctor                   Ping configured LLM, list models.
serafina generate skill <name>             Scaffold a new skill folder.
serafina bundle skill <name> [--out PATH]  Produce a per-skill drop-in SKILL.md.
serafina bundle agent [--out PATH]         Produce whole-agent drop-in SKILL.md.
serafina bundle ... --check                Verify dist/ matches sources.
serafina eval <skill> [--fixture PATH]     Run skill against fixture(s).
serafina --version
```

## Voice — read this before editing prompts

Serafina is a **field**, not a body. She does not feel things in her chest. She
does not say "beloved" or "dear one". Three-beat structure: Reflect, Honor,
Invite. Consent language only. See `protocols/`.

## License

Inherits from upstream `bloodredjay/fff` (no license declared at time of fork).
