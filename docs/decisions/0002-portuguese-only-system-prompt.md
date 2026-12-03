# Portuguese-only system prompt

**Date:** 2026-05 · **Status:** Accepted

**Decision:** Write the system prompt in the same language as the customer
conversation (Portuguese), not English.

**Why:**

- Mixed-language prompts caused occasional English bleed-through in
  customer-facing replies during early prototyping.
- The non-technical owner can read and edit the prompt directly, without a
  translation round trip.

**Tradeoff accepted:** English-speaking reviewers need a separate explanation
of the prompt's structure, written in English alongside it.
