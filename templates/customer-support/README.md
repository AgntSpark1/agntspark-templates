# Customer Support

Answers customer questions using a knowledge base, a keyword sentiment
check, and ticket creation. The language model decides when to call those
tools; the tools themselves are plain Python in [`tools.py`](tools.py).

| Tool | What it actually does |
|---|---|
| `search_knowledge_base` | If `KNOWLEDGE_BASE_URL` is set, POSTs `{"query", "max_results"}` to `<url>/search` and reads `{"results": [{"article_id", "title", "content"}]}`. Otherwise scores five built-in sample articles by shared keywords. |
| `analyze_sentiment` | Keyword and punctuation heuristic. Labels: positive, neutral, negative, frustrated. Not a sentiment model. |
| `create_ticket` | Builds a local ticket id (`TKT-` + 8 hex chars) and, if `TICKET_WEBHOOK_URL` is set, POSTs the ticket JSON there. Without the webhook, `delivered` is `false` and no team is notified. Tickets are not stored in this template. |

Works with no configuration beyond an LLM key: search then uses the sample
articles, and tickets stay in the conversation. Optional environment
variables are listed in [`agent.yaml`](agent.yaml). The platform does not
inject those variables from the manifest; set them in `deploy.env`.

Default model in the manifest: `gpt-4o` (OpenAI). The runtime needs
`OPENAI_API_KEY` unless you deploy with another model and that provider's
key.

## Limits

- Sample search is keyword overlap, not embeddings or a hosted help center.
- There is no customer database, CRM, or order lookup.
- Conversation history is the runtime's in-memory session, not a ticket
  store and not Redis.
- This template does not send email or open tickets in Zendesk/Jira unless
  you point `TICKET_WEBHOOK_URL` at a receiver you operate.

## Deploy

Pass `model` explicitly. The create-agent API defaults to `gpt-4o`, which
matches this template, but a different model needs that provider's key.

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "support",
    "model": "gpt-4o",
    "api_key": "'"$OPENAI_API_KEY"'",
    "deploy": {
      "image": "agntspark/template-customer-support:latest",
      "env": [
        {"key": "KNOWLEDGE_BASE_URL", "value": "https://kb.example.com"},
        {"key": "KNOWLEDGE_BASE_API_KEY", "value": "'"$KNOWLEDGE_BASE_API_KEY"'", "secret": true},
        {"key": "TICKET_WEBHOOK_URL", "value": "https://hooks.example.com/tickets", "secret": true}
      ]
    }
  }'
```

Omit the `env` array to run on the sample knowledge base with undelivered
tickets. The response's `url` is the agent. New agents are private: save
`access_key` from the create response (it is shown once). Any supported
model works if you pass the matching provider key as `api_key` (for example
`claude-sonnet-4-5` with an Anthropic key). The platform injects `LLM_MODEL`
from the `model` field, which overrides the manifest default.

## Talk to it

```bash
curl -X POST https://<your-agent>.run.agntspark.com/invoke \
  -H "Authorization: Bearer <access_key>" \
  -H 'content-type: application/json' \
  -d '{"input": "I was charged twice for my subscription this month."}'
```

Send the returned `session_id` with the next message to continue the
conversation.
