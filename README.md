# AgntSpark Templates

Official agent templates for the AgntSpark platform. Each template is a
directory — a manifest, tool functions and a README — loaded by
[agntspark-core](https://github.com/AgntSpark1/agntspark-core)'s agent
runtime. When the platform hosts that image, the agent gets an HTTPS URL.

This repository currently ships **two** templates:

| Template | What it does | Default model |
|---|---|---|
| [customer-support](templates/customer-support/) | Keyword search over a sample knowledge base (or your search endpoint), keyword sentiment, tickets posted to an optional webhook | `gpt-4o` |
| [code-reviewer](templates/code-reviewer/) | Fetches a GitHub pull request diff and runs regex security/bug/quality checks; also scans pasted code | `claude-sonnet-4-5` |

The model in `agent.yaml` is the default when the runtime starts with no
`LLM_MODEL`. On the platform, `POST /v1/agents` defaults `model` to `gpt-4o`
and injects that as `LLM_MODEL`, which overrides the template. Pass the
model you want (and that provider's key as `api_key`). Supported providers
are OpenAI, Anthropic and Google; the provider is inferred from the model
name (`claude-*` → Anthropic, `gemini-*` → Google, otherwise OpenAI).

These templates do not add platform features. Tool calling, multi-step
turns, session memory and the `/health` + `/invoke` HTTP contract come from
the runtime. Knowledge-base search, tickets, GitHub fetches and code checks
are functions in each template's `tools.py`.

## Deploy a template

The platform builds `agntspark/template-<name>:latest` on the host from this
repository. Those tags are local to the host; this repo does not publish
them to a container registry.

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "support",
    "model": "gpt-4o",
    "api_key": "'"$OPENAI_API_KEY"'",
    "deploy": {"image": "agntspark/template-customer-support:latest"}
  }'
```

The response's `url` is the agent, and `access_key` is its first access key
(new agents are private; the key is only returned here). Talk to it:

```bash
curl -X POST https://<your-agent>.run.agntspark.com/invoke \
  -H "Authorization: Bearer <access_key>" \
  -H 'content-type: application/json' -d '{"input": "How do I reset my password?"}'
```

Send the returned `session_id` with the next message to continue the
conversation. History is kept in memory on the replica that served the
request (up to 50 messages, 200 sessions). It is not shared across replicas
and is lost when the container restarts.

Optional template settings (`KNOWLEDGE_BASE_URL`, `TICKET_WEBHOOK_URL`,
`GITHUB_TOKEN`, …) are **not** read from `agent.yaml` at deploy time. Pass
them in `deploy.env`:

```json
{"key": "GITHUB_TOKEN", "value": "…", "secret": true}
```

## How templates run

Every hosted agent speaks runtime contract v1 — `GET /health`,
`POST /invoke {"input", "session_id"?}` — served by agntspark-core's
`agntspark/agent-runtime` image (see its README for the full contract). A
template adds only what makes the agent useful:

```
templates/<name>/
├── agent.yaml         # prompt, default model, tools, env vars (template.schema.json)
├── tools.py           # tool functions: called with keyword args, return text/JSON
├── requirements.txt   # extra pip packages, if any
└── README.md
```

The runtime reads `agent.yaml` from `AGNTSPARK_TEMPLATE_DIR`, imports each
tool as `module:function` from a `.py` file next to the manifest, and
appends the tool list plus a JSON tool-call convention to the system
prompt. `Agent.run` follows at most five tool rounds per user turn.
`template.schema.json` is used by this repo's tests; the runtime itself
does not validate against it.

The [`Dockerfile`](Dockerfile) builds `agntspark/template-<name>` on top of
the runtime image by copying the directory to `/template`. Both current
templates use only the Python standard library.

## What the runtime provides vs what a template provides

| Capability | Where it lives |
|---|---|
| HTTPS URL, private access keys, rate limits | Platform (gateway / ingress), not this repo |
| `GET /health`, `POST /invoke`, `GET /` | agntspark-core runtime |
| LLM calls (OpenAI / Anthropic / Google), BYOK env keys | Runtime; you supply `api_key` at deploy |
| Multi-turn tool use (JSON convention, max 5 rounds) | Runtime `Agent.run` |
| Conversation memory | Runtime in-memory `ConversationMemory`; not Redis |
| Template tools | This repo's `tools.py` files |

Neither template implements file upload, sandboxed code execution, a
workflow engine, multi-agent collaboration, or long-term / cross-session
memory.

## Develop

```bash
pip install "agntspark-core[llm,server] @ git+https://github.com/AgntSpark1/agntspark-core.git" \
  jsonschema pyyaml pytest
pytest

# Run a template locally (customer-support defaults to OpenAI)
AGNTSPARK_TEMPLATE_DIR=templates/customer-support OPENAI_API_KEY=... \
  python -m agntspark_core serve --port 8080

# code-reviewer defaults to Anthropic
AGNTSPARK_TEMPLATE_DIR=templates/code-reviewer ANTHROPIC_API_KEY=... \
  python -m agntspark_core serve --port 8080

# Build images (runtime image first, from an agntspark-core checkout)
docker build -t agntspark/agent-runtime:latest ../agntspark-core
docker build --build-arg TEMPLATE=customer-support -t agntspark/template-customer-support:latest .
```

Local `/invoke` does not require an access key; private-agent auth is
enforced by the platform in front of the container.

## Adding a template

1. Create `templates/<name>/` with `agent.yaml`, `tools.py`, `requirements.txt`
   and `README.md`; `name` in the manifest must match the directory.
2. Keep tools deterministic and safe to call repeatedly; return JSON strings
   and report failures in the result instead of raising.
3. Add offline tests for the tools in `tests/`.
4. `pytest` must pass; CI also builds every template image.

The earlier data-analyst, content-generator and research-assistant drafts
predate the runtime contract and were removed; they remain in git history
(commit `8ac5cad`) for porting. Those drafts called placeholder localhost
services and were not hostable on the current runtime.

## License

MIT — © 2026 AgntSpark LLC
