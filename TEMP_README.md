# Verdikt (working name — rename before public repo)

A product research engine: paste or search a product, get its **lowest live price across retailers**, a **synthesized review verdict** pulled from Reddit, YouTube, and expert sources, and a **spec-normalized comparison** against competing products in the same category.

Reference model: Flash.co (flash.co) — AI shopping assistant, "add flash.co/ before any URL," synthesizes Reddit/YouTube/blog reviews into a "Flash Score," shows real-time lowest price. We are building a defensible version of the same category, not a clone — see `DECISIONS.md` ADR-001 for why the naive version (scrape everything) doesn't survive contact with 2026 platform policy.

## Read these in order

1. **`PROJECT_BIBLE.md`** — vision, constraints, non-goals. Read this first. It explains *why* the scope is narrower than "compare every product on the internet."
2. **`PRD.md`** — what the product actually does, for whom, and the scoring methodology spec.
3. **`ARCHITECTURE.md`** — system design, data sources, tech stack, cost model.
4. **`RULES.md`** — hard engineering and compliance rules. Non-negotiable.
5. **`DECISIONS.md`** — ADRs. The record of *why*, so decisions don't get silently re-litigated three months in.
6. **`TASKS.md`** — phased backlog. Start at Phase 0.
7. **`MEMORY.md`** — working state for whichever agent (human or AI) is executing the build. Update this every session.

## Status

**Planning phase.** No code has been written. Phase 0 (data-source validation spike) has not started. Do not skip to Phase 1.

## Stack (see ARCHITECTURE.md for rationale)

- Frontend: Next.js + Tailwind
- Backend/API: FastAPI (Python) — NLP/LLM-heavy workload favors Python
- DB: Postgres + pgvector
- Queue/scheduler: for scheduled ingestion jobs
- Cache: Redis
- LLM: Anthropic API for review synthesis and normalization
- Search: Postgres full-text or Meilisearch (defer Algolia — cost)

## Hard constraints (see RULES.md for full list)

- No unauthenticated scraping of any platform that prohibits it in its ToS.
- No score without a disclosed, versioned formula.
- No commercial data use without confirming the source's commercial license terms first — not after launch.
