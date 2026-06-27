# Project roadmap

This roadmap summarizes the current direction of `constructii-legislatie-ro`.

## Phase 0 — Foundation

Status: mostly complete.

- Repository structure.
- README, disclaimer, contribution rules.
- Metadata schema.
- AGENTS.md and AI contributor workflow.
- Initial official-source import.
- Import logs.
- Validation scripts.
- Static website.
- Site CI and Vercel deployment.

## Phase 1 — Core construction acts

Goal: build a reliable source-backed base layer.

Priority candidates:

1. Legea 10/1995
2. Legea 350/2001
3. Ordin MDRAP 839/2009
4. HG 343/2017
5. P118 references, subject to rights/source review
6. ISCIR prescriptions, metadata first
7. ANRE authorization references, metadata first

Each full-text import should include an import log.

## Phase 2 — Relationship graph

Goal: make the repository useful as a knowledge graph.

- Related acts.
- Implementing acts.
- Amending acts.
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
- Clear no-legal-advice boundaries.
- Redaction and copyright hygiene.

No chatbot should be added until the source/provenance layer is strong.
