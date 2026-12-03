# Knowledge base re-indexed wholesale on change

**Date:** 2026-05 · **Status:** Accepted, applies from Phase 4

**Decision:** When Qdrant is added in Phase 4, the `ingest-knowledge` workflow
will drop and rebuild the collection on each run rather than doing incremental
upserts.

**Why:**

- Knowledge files change rarely (weekly at most) and the corpus is small,
  about five files and well under 100 chunks in total. Re-embedding all of it
  costs cents.
- Incremental sync would require tracking content hashes, deletions and
  chunk-level identity: complexity that buys nothing at this scale.

**Re-evaluate when:** the corpus grows past about 500 chunks, or a full
re-index costs more than about $1 per cycle.
