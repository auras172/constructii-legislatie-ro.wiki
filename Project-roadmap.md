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
- Static website.
- Site CI and Vercel deployment.

## Phase 1 — Core construction acts

Goal: build a reliable source-backed base layer.

Done:

- Legea 50/1991 — full official-source text import.
- Legea 10/1995 — full official-source text import.
- Legea 350/2001 — full official-source text import from a 2016 Portal Legislativ snapshot; latest-version reconciliation remains open.
- Ordin MDRAP 839/2009 — full official-source text import (ORDIN + NORMA combined; NORMA actualizată la 05.10.2022).
- HG 343/2017 — full official-source text import; article heading/count convention needs a cleanup follow-up.
- Legea 372/2005 — full official-source text import for nZEB / building energy performance.
- Legea 307/2006 — full official-source text import for fire safety / apărarea împotriva incendiilor.
- OUG 195/2005 — full official-source text import for environmental protection.

Next priority candidates:

1. Resolve HG 343/2017 article heading/count ambiguity.
2. Enforce canonical PR Evidence Footer in PR template.
3. Reconcile Legea 350/2001 to the latest consolidated Portal Legislativ version.
4. P118 references, subject to rights/source review.
5. ISCIR prescriptions, metadata first.
6. ANRE authorization references, metadata first.

Each full-text import should include an import log.

## Phase 2 — Relationship graph

Goal: make the repository useful as a knowledge graph.

- Related acts — initial support added.
- Implementing acts — schema support added.
- Amending acts — schema support added.
- Stable anchor conventions.
- Provenance per relationship.

## Phase 3 — Public browsing

Goal: make the site useful for humans without becoming a legal advice product.

- Per-act pages.
- Provenance pages.
- Static search.
- Status badges: metadata-only vs imported text.
- Better issue/contribution links.

## Phase 4 — AI-ready infrastructure

Goal: make the dataset safe for search and RAG.

- Source-backed excerpts.
- Stable citations.
- Structured provenance.
- Verified Excerpts vs Generated Output boundary documented in README.
- Clear no-legal-advice boundaries.
- Redaction and copyright hygiene.

No chatbot should be added until the source/provenance layer is strong.
