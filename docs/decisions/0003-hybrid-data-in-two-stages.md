# Hybrid data layer, shipped in two stages

**Date:** 2026-05 · **Status:** Accepted

**Decision:** The agent will use a hybrid data layer, Google Sheets for
structured data plus Qdrant for semantic search, rolled out in two stages:

- **Stage 1 (Phases 1–3, current):** Google Sheets only. A single tool for
  the menu, prices, availability, business settings and the order log.
- **Stage 2 (Phase 4):** Qdrant joins as a second tool, for semantic search
  over unstructured prose: product stories, FAQ, policies, ingredient details.

**Why hybrid is the destination, not Sheets only:** prose answers such as
ingredient stories, allergen nuance, edge-case delivery policies and "why is
it like that" backstory don't fit cleanly in a spreadsheet cell, and the
corpus grows past what the model can hold in context. Retrieval handles a
different query shape: open-ended phrasing where the answer is a paragraph,
not a value.

**Why hybrid is the destination, not retrieval only:** retrieval is *less*
reliable than direct Sheets reads for structured questions like "how much does
this cost?". Similarity search may retrieve four chunks and miss the one with
the price, while direct row access deterministically sees every item. Each
tool does what it does best.

**Why Sheets first instead of full hybrid on day one:**

- It de-risks the launch. The conversational logic, the ordering flow and the
  WhatsApp integration get validated before retrieval-quality bugs enter the
  debugging surface.
- The first 15 to 20 menu items fit comfortably in the model's context, so
  Sheets alone achieves 100% recall on structured questions. Customers don't
  notice the second tool is missing yet.
- Adding Qdrant later is purely additive: a new tool node in the workflow, a
  new ingestion sub-workflow and a small prompt update. The existing agent
  needs no refactor.
