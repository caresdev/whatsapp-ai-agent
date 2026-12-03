# n8n over a custom Node service

**Date:** 2026-05 · **Status:** Accepted

**Decision:** Build the agent as n8n workflows rather than a custom backend
(Node + Express, FastAPI, etc.).

**Why:**

- Built-in nodes for WhatsApp, Google Sheets, the LLM providers and Qdrant
  remove a week of glue code.
- Hosting is one Docker container on a VPS, with no separate app server to
  operate.

**Tradeoffs accepted:**

- JSON workflow exports are noisier than code in PRs.
- Versioning prompts across files is awkward. The prompt lives in a file under
  version control as the source of truth, and is copied into the workflow on
  each edit.
- Heavy custom logic (multi-step state machines) gets clunky in n8n. If the
  order flow grows much more complex, a small companion service may be worth
  introducing.
