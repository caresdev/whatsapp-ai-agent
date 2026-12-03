# Changelog

A new release follows each project milestone.

## v0.1 (2026-12-03)

The infrastructure is live: n8n behind Traefik on a VPS, connected to the
WhatsApp Cloud API. The agent comes next, in Phase 2.

- The case study [README](README.md): the problem, the goal, the architecture,
  the lessons so far and the roadmap.
- Six [decision records](docs/decisions/), from choosing n8n over a custom
  service to letting Traefik own TLS.
- A [security record](docs/security.md) of the problems found so far and how
  they were fixed.
- A secret scan over the full history of this repo on every push and pull
  request.
