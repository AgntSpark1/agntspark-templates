# Code Reviewer

Reviews a GitHub pull request or a pasted snippet. [`tools.py`](tools.py)
fetches the diff (when asked) and runs regular-expression checks; the
language model writes the review. The agent does **not** post comments,
approve, or request changes on GitHub.

| Tool | What it actually does |
|---|---|
| `review_pull_request` | `GET`s `https://api.github.com/repos/{owner}/{name}/pulls/{n}` for metadata and the unified diff. Parses added lines, runs the checks below, and returns title, description, file stats, findings, source files with no matching test-file change, and the first 60,000 characters of the diff. `repo` must be `owner/name` (a leading `https://github.com/` is stripped; a full `/pull/123` URL is rejected). |
| `scan_code` | The same checks on a pasted snippet. Default filename `snippet.py`. |

The checks are regex heuristics (`eval`/`exec`, `shell=True`, hardcoded
secrets, SQL string building, `verify=False`, bare `except`, …). They are
not a compiler, type checker, or SAST product. The system prompt tells the
model to confirm each finding against the code.

`GITHUB_TOKEN` is optional. Public repositories work without it, at
GitHub's lower anonymous rate limit. Private repositories need a token
with read access to pull requests. Pass the token in `deploy.env`; listing
it in `agent.yaml` does not inject it.

Default model in the manifest: `claude-sonnet-4-5` (Anthropic). Local runs
need `ANTHROPIC_API_KEY` unless you set another model. On the platform,
`POST /v1/agents` defaults `model` to `gpt-4o`, and that value overrides
the manifest — pass `"model": "claude-sonnet-4-5"` (or another model) and
the matching provider key.

## Limits

- No clone of the repository, no execution of the code under review, and
  no dependency lockfile audit.
- Findings only look at **added** lines in the diff (or the pasted
  snippet). Deleted lines are counted, not scanned.
- Markdown, JSON and similar non-code paths are skipped during PR scans.
- "Source files without test changes" is a filename heuristic, not
  coverage analysis.
- Conversation history is the runtime's in-memory session.

## Deploy

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "reviewer",
    "model": "claude-sonnet-4-5",
    "api_key": "'"$ANTHROPIC_API_KEY"'",
    "deploy": {
      "image": "agntspark/template-code-reviewer:latest",
      "env": [{"key": "GITHUB_TOKEN", "value": "'"$GITHUB_TOKEN"'", "secret": true}]
    }
  }'
```

New agents are private: save `access_key` from the create response (it is
shown once). Omit `GITHUB_TOKEN` if you only review public repositories.

## Talk to it

```bash
curl -X POST https://<your-agent>.run.agntspark.com/invoke \
  -H "Authorization: Bearer <access_key>" \
  -H 'content-type: application/json' \
  -d '{"input": "Review octocat/Hello-World pull request 1"}'
```

A GitHub URL in the user message is fine: the model is instructed to call
`review_pull_request` with `owner/name` and the number. Send the returned
`session_id` with the next message to continue the conversation.
