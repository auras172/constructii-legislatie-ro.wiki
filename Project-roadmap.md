# Project roadmap

This roadmap summarizes the current direction of `constructii-legislatie-ro`.

## Phase 0 — Foundation

Status: complete for MVP.

- Repository structure.
- README, disclaimer, contribution rules.
- Metadata schema.
- AGENTS.md and AI contributor workflow.
- Initial official-source imports.
- Import logs.
- Validation scripts.
- Machine-readable repository manifest.
- Static website.
- Site CI and Vercel deployment.

## Phase 1 — Core construction acts

Goal: build a reliable source-backed base layer.

Done:

- Legea 50/1991 — full official-source text import.
- Legea 10/1995 — full official-source text import.
- Legea 350/2001 — full official-source text import reconciled to the latest Portal Legislativ consolidated source checked in PR #218.
- Ordin MDRAP 839/2009 — full official-source text import (ORDIN + NORMA combined; NORMA actualizată la 05.10.2022).
- HG 343/2017 — full official-source text import; article heading/count convention needs a cleanup follow-up.
- Legea 372/2005 — full official-source text import for nZEB / building energy performance.
- Legea 307/2006 — full official-source text import for fire safety / apărarea împotriva incendiilor.
- OUG 195/2005 — full official-source text import for environmental protection.
- Legea 292/2018 — full official-source text import for environmental impact assessment.
- Legea 319/2006 — full official-source text import for SSM.
- HG 300/2006 — full official-source text import for temporary/mobile construction sites.
- Legea 481/2004 — full official-source text import for civil protection.
- OUG 21/2004 — full official-source text import for emergency management.
- Legea 141/2026 — metadata-only entry for accelerating public construction investments.
- OUG 31/2025 — metadata-only entry for simplifying procedures in urbanism and construction; amends Legea 350/2001 and Legea 50/1991.
- P 118-1/2025 — metadata-only entry for fire safety construction norm.
- P 118/2-2013 — metadata-only entry for fire-safety extinguishing installations.
- P 118/3-2015 — metadata-only entry for fire detection, signaling, and warning installations.
- NP 086-2005 — metadata-only historical predecessor abrogated by P 118/2-2013.
- P 130-2025 — metadata-only entry for in-use construction monitoring.
- RTC 3-2022 — metadata-only ghid for nZEB / construction energy performance technical solutions.
- Mc 001-2022 — metadata-only entry for building energy performance calculation.
- CR 6-2013 — metadata-only entry for masonry structure design.
- ANRE Track A — Ordin 66/2023 and Ordin 65/2024 metadata-only entries.
- ANRE Track B — Ordin 59/2013 readiness document and metadata-only entry; Ordin 17/2022, Ordin 81/2022, Ordin 133/2022, Ordin 4/2023, Ordin 70/2023, Ordin 20/2025, Ordin 15/2026, Ordin 53/2024, Ordin 60/2024, Ordin 160/2020, Ordin 68/2020, Ordin 22/2020, and Ordin 16/2021 amendment metadata imported; HG 90/2008 imported as effective-date dependency.
- Fire authorization methodology — HG 571/2016 and Ordin MAI 180/2022 metadata-only entries imported.
- ISCIR starter coverage — PT A1-2010, PT R1-2010, PT R2-2010, PT R3-2010, PT R8-2010, PT CR4-2009, PT CR8-2009, PT C1-2010, PT C4-2010, PT C6-2010, PT C7-2010, PT C8-2010, PT C9-2010, PT C10-2010 metadata-only entries.
- NE 012 concrete norm series — NE 012/1-2007, NE 012/2-2010, NE 012/1-2022, NE 012/2-2022 metadata-only entries.
- ISC governance — OG 63/2001 and HG 525/2013 metadata-only entries.

Next priority candidates:

1. Resolve HG 343/2017 article heading/count ambiguity.
2. Add automated checks for `OFFICIAL_TEXT_START` / `OFFICIAL_TEXT_END` and import-log presence.
3. Keep `ocki-manifest.json` and generated reports synced after each import.
4. Continue source-backed metadata-only expansion from the MDLPA backlog.
5. Continue source-backed relationship promotion after focused audits.
6. P 100-1/2013 — DONE.
7. NP 007-2025 — DONE.
8. NP 133-2022 Vol. I-III — DONE.
9. CR 6-2013 — DONE.
10. P 118/2-2013 — DONE.
11. P 118/3-2015 — DONE.
12. ISCIR starter prescriptions — DONE for PT A1/PT R1/PT R2/PT R3/PT R8/PT CR4/PT CR8/PT C1/PT C4/PT C6/PT C7/PT C8/PT C9/PT C10; Ordin 663/2010 PT C package coverage is complete for tracked entries, and tracked Ordin 1404/2010 PT R package entries now include PT R1, PT R2, PT R3, and PT R8.
13. ANRE authorization/racordare — DONE for Ordin 66/2023, Ordin 65/2024, Ordin 59/2013, Ordin 17/2022, Ordin 81/2022, Ordin 133/2022, Ordin 4/2023, Ordin 70/2023, Ordin 20/2025, Ordin 15/2026, Ordin 53/2024, Ordin 60/2024, Ordin 160/2020, Ordin 68/2020, Ordin 22/2020, Ordin 16/2021, HG 90/2008; continue only with source-backed amendments.
14. NE 012 concrete norm series — DONE for 2007/2010 historical entries and 2022 active successors.
15. ISC governance starters — DONE for OG 63/2001 and HG 525/2013.
16. NP 086-2005 — DONE as historical predecessor for P 118/2-2013.
17. RTC 3-2022 — DONE as metadata-only ghid with MDLPA / Monitorul Oficial provenance.
18. 100-act milestone — DONE after the metadata-only imports through PR #299; status refreshes continued through PRs #302, #304, #310, #311, and subsequent imports through PR #374.

Each full-text import should include an import log.

## Current snapshot (2026-08-23)

- 256 acts tracked
- 50 full-text imports
- 206 metadata-only entries
- 480 confirmed graph relationships
- Health 100/100, 0 warnings, 0 needs_review
- The original 20-candidate queue from issue #544 has been reconciled; future candidates require fresh research and slug deduplication.

- 256 acts tracked: 50 full-text and 206 metadata-only.
- 256 graph nodes, 480 confirmed relationships, 0 `needs_review`.
- Health 100/100; continue source-backed imports one focused PR at a time.

## Phase 2 — Relationship graph

Goal: make the repository useful as a knowledge graph.

- Related acts — initial support added.
- Implementing acts — schema support added.
- Amending acts — schema support added.
- Stable anchor conventions.
- Provenance per relationship.
- Graph review complete as of PR #104; current generated graph at legal `origin/main` `346f048`: 237 nodes, 432 confirmed edges, 0 needs_review edges.

## Phase 3 — Public browsing

Goal: make the site useful for humans without becoming a legal advice product.

- Per-act pages.
- Provenance pages.
- Static search.
- Status badges: metadata-only vs imported text added in PR #219.
- Better issue/contribution links.

## Phase 4 — AI-ready infrastructure

Goal: make the dataset safe for search and RAG.

- Source-backed excerpts.
- Stable citations.
- Structured provenance.
- Official-text block hash mechanism added; recorded hashes for the 13 existing full-text imports are backfilled and validated.
- Verified Excerpts vs Generated Output boundary documented in README.
- Central `INDEX.md` status matrix added for humans and AI agents.
- `ocki-manifest.json` added as a machine-readable entry point.
- OCKI Repository Specification v1 added.
- Knowledge Graph Specification added.
- Relationship Type Specification added.
- AI Contract v1 added.
- Repository Bootstrap Template added for future legal/knowledge-base repositories.
- MDLPA construction regulations backlog mapped for next metadata-only imports.
- Clear no-legal-advice boundaries.
- Redaction and copyright hygiene.

No chatbot should be added until the source/provenance layer is strong.
