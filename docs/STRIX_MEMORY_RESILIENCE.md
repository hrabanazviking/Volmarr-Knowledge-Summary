# Strix memory resilience: Volmarr-Knowledge-Summary

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

- **Head:** `d4bc7e1ed7efbcc9009cd76e8211068eb448fd06`.
- **Evidence and scope:** Runtime. README ingestion architecture; src/search.py prior same-head review.
- **Recommendation / acceptance:** Partition crawler, dedup/DAG, embeddings and search into bounded stages. Stream JSONL through an incremental persistent index rather than keeping every concept live; build index generations beside current and swap atomically. Force a killed importer or 10× corpus; search current generation remains available and peak memory scales with configured window.
