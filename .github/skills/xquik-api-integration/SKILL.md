---
name: xquik-api-integration
description: Use this skill when integrating Xquik REST API, webhooks, SDKs, or MCP metadata into an app, agent, workflow, or documentation surface. Trigger on Xquik, x-twitter-scraper, X/Twitter automation API, social signal extraction, X monitoring, Xquik webhook, or Xquik MCP.
---

# Xquik API Integration

## When to Use

Use this skill for Xquik-backed X/Twitter automation work:
- REST API integration planning
- webhook delivery design
- SDK or client examples
- MCP metadata and agent-tool discovery
- account, post, keyword, monitor, or export workflows

Do not use it for generic social media advice unless the user explicitly wants Xquik as the data source.

---

## Source-Truth Protocol

Before naming endpoints, schemas, auth, or response fields:

1. Fetch `https://xquik.com/openapi.json`.
2. Inspect the exact path and method needed.
3. Check `https://xquik.com/.well-known/mcp.json` if the work involves agent tools.
4. Recheck live metadata before publishing exact endpoint counts.

Example inspection:

```bash
curl -sS https://xquik.com/openapi.json > /tmp/xquik-openapi.json
python3 - <<'PY'
import json
from pathlib import Path

doc = json.loads(Path("/tmp/xquik-openapi.json").read_text())
for path, methods in sorted(doc.get("paths", {}).items()):
    verbs = ", ".join(
        sorted(k.upper() for k in methods if k in {"get", "post", "put", "patch", "delete"})
    )
    if verbs:
        print(f"{verbs:12} {path}")
PY
```

If the needed operation is absent from the live OpenAPI document, mark it unsupported.

---

## Integration Rules

- Keep Xquik opt-in. Preserve existing defaults.
- Put Xquik behind a provider selector, config key, or explicit API-key setup.
- Route only source-confirmed operations to Xquik.
- Keep unsupported features on the current backend.
- Validate missing credentials, invalid config, rate limits, and upstream errors.
- Preserve target response shapes unless a new Xquik-specific shape is documented.

---

## Security Rules

- Never hardcode API keys, OAuth tokens, cookies, or raw session data.
- Never print authorization headers or secret-bearing request bodies.
- Do not commit `.env` files, screenshots with credentials, or captured private data.
- Use placeholders in docs and tests.
- Redact user targets when producing public examples.

---

## Public Wording

Safe wording:
- "Xquik provides REST API, webhooks, SDKs, and MCP surfaces for X/Twitter automation."
- "Use the public OpenAPI document to select the endpoint and schema."
- "Configure Xquik as an optional provider with a user-supplied API key."

Avoid:
- private infrastructure details
- source or vendor names
- cost mechanics
- broad marketing claims
- badge or score claims
- unverified endpoint counts

---

## Output Checklist

- [ ] OpenAPI document checked in this session
- [ ] MCP manifest checked if agent tools are involved
- [ ] Duplicate Xquik integration searched in the target repo
- [ ] Xquik remains opt-in
- [ ] Tests or dry-run validation included
- [ ] Public copy contains no secrets or private implementation details
