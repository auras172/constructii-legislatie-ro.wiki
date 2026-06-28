# Project status

Last updated: 2026-06-28.

This page summarizes what has been completed so far in `constructii-legislatie-ro`.

The GitHub repository remains the source of truth. This wiki is a human-readable project overview.

## Current repository state

- Public repository: `auras172/constructii-legislatie-ro`
- Public wiki: enabled and populated.
- Static website: Next.js App Router under `site/`.
- Validation: metadata, Markdown hygiene, metadata/frontmatter parity, site build, CodeQL, Vercel preview.
- License model: MIT for original project structure/code/docs; imported official text has source-specific provenance and reuse notes.
- Disclaimer: not legal advice and not an official government source.

## Completed milestones

### Repository foundation

- Initial repository structure.
- README, disclaimer, contribution rules, code of conduct.
- MIT license.
- Metadata schema.
- Source tracking notes.
- Examples and templates.
- AGENTS.md for human + AI contributor rules.
- PROMPTS.md for reusable AI-assisted contribution prompts.
- AI contributor onboarding documentation.

### Official text and metadata

- Legea 50/1991 imported as full official-source Markdown text.
- Legea 10/1995 imported as full official-source Markdown text.
- Legea 350/2001 imported as full official-source Markdown text from a 2016 Portal Legislativ snapshot.
- Ordin MDRAP 839/2009 imported as full official-source Markdown text (ORDIN + NORMA combined; NORMA actualizată la 05.10.2022).
- HG 343/2017 imported as full official-source Markdown text.
- Legea 372/2005 imported as full official-source Markdown text for nZEB / building energy performance.
- Legea 307/2006 imported as full official-source Markdown text for fire safety / apărarea împotriva incendiilor.
- OUG 195/2005 imported as full official-source Markdown text for environmental protection.
- Import logs added for all full-text imports.
- Metadata schema expanded with v2 fields.
- Relationship fields added:
  - `related_acts`
  - `implements`
  - `amends`
  - `amended_by`

### Provenance and validation

- `COPYRIGHT_NOTES.md` added.
- PR template added with source/provenance checklist.
- Anchor convention documented.
- Metadata model documented.
- Repository `INDEX.md` added as the central legislation status matrix for humans and AI agents.
- README documents the Verified Excerpts vs Generated Output boundary for future search/RAG workflows.
- Validation scripts added:
  - `validate-metadata.mjs`
  - `check-markdown-hygiene.mjs`
  - `check-metadata-parity.mjs`
- CI validates metadata/frontmatter parity.

### Website

- Static Next.js site added under `site/`.
- Romanian UI.
- Per-act pages.
- Provenance pages.
- Static search with Pagefind.
- Relationship display on per-act pages.
- Vercel configuration.
- Vercel Web Analytics.
- Site build workflow.
- GitHub and MIT license visual links on the public site.

### Community and collaboration

- Wiki populated.
- Non-technical contributor workflow documented in Romanian and English.
- GitHub Discussions welcome thread updated with non-technical contribution instructions.
- Public project positioning clarified: infrastructure for humans, Git, search, and AI.

## Recent PR history

- #2 — Legea 50/1991 metadata.
- #3 — Official text reuse policy.
- #4 — Legea 50/1991 full official-source import.
- #5 — Project infrastructure roadmap and validation.
- #10 — AI contributor guide.
- #24 — Open-source agent rules.
- #25 — Static Next.js site.
- #26 — Metadata and contribution infrastructure consolidation.
- #27 — Vercel Web Analytics.
- #28 — Per-act pages, provenance, search, site CI.
- #29 — Metadata/frontmatter parity check.
- #31 — Act relationship graph and four metadata-only acts.
- #33 — Legea 10/1995 full official-source import.
- #34 — Legea 350/2001 full official-source import.
- #35 — Ordin MDRAP 839/2009 full official-source import.
- #36 — HG 343/2017 full official-source import.
- #38 — Legea 372/2005 full official-source import.
- #47 — Legea 307/2006 full official-source import.
- #48 — OUG 195/2005 full official-source import.
- #50 — Verified Excerpts vs Generated Output README boundary.
- #51 — GitHub and MIT visual links on the public site.
- #61 — Normativ P 118-2025 metadata entry.
- #63 — Mc 001-2022 metadata entry.
- #64 — Normativ P 130-2025 metadata entry.
- #66 — Repository `INDEX.md` and legislation status matrix.
- #67 — MDLPA construction regulations backlog research.

## Current tracked acts

Summary: **13 full-text imports + 3 metadata-only entries**.

Full-text imports:

- Legea 50/1991
- Legea 10/1995
- Legea 350/2001
- Ordin MDRAP 839/2009
- HG 343/2017
- Legea 372/2005
- Legea 307/2006
- OUG 195/2005
- Legea 292/2018
- Legea 319/2006
- HG 300/2006
- Legea 481/2004
- OUG 21/2004

Metadata-only entries:

- Normativ P 118-2025
- Mc 001-2022
- Normativ P 130-2025

Important caveats:

- Legea 350/2001 was imported from the Portal Legislativ 2016 snapshot. The import log records that newer portal versions exist up to 2026. A follow-up should reconcile the repository text with the latest consolidated version.
- Ordin MDRAP 839/2009 comprises two separate Portal Legislativ documents (ORDIN + NORMA) combined into one Markdown file. The NORMA is actualizată la 05.10.2022; amendments after that date are not reflected. Source: Portal Legislativ `/DetaliiDocument/156617` (ORDIN A) and `/DetaliiDocument/259096` (NORMA A).
- HG 343/2017 has a semantic article count caveat: metadata records 43 articles (3 HG + 40 Regulament), while Markdown heading-based consumers may see 44 headings because one nested replacement heading appears inside `Articolul I`.
- Legea 372/2005 metadata records `consolidated_as_of: 2024-07-25` and `domain: nzeb`; Portal Legislativ remains the official source.
- Legea 307/2006 metadata records `consolidated_as_of: 2026-03-13` and `domain: incendiu`; Portal Legislativ remains the official source.
- OUG 195/2005 metadata records `consolidated_as_of: 2022-04-07` and `domain: mediu`; Portal Legislativ remains the official source.
- Legea 292/2018 metadata notes an unidentified 13.03.2026 modifying act in inline annotations.
- OUG 21/2004 has two annexes recorded as abrogated.
- Normativ P 130-2025 records an `effective_date` before `publication_date`, matching the MDLPA table; keep this caveat until source updates clarify it.

## Next practical steps

Recommended next PRs:

1. Resolve the HG 343/2017 article heading/count ambiguity.
2. Reconcile Legea 350/2001 to the latest consolidated Portal Legislativ version.
3. Add automated checks for `OFFICIAL_TEXT_START` / `OFFICIAL_TEXT_END` and import-log presence.
4. Improve site badges for `text complet` vs `metadata-only`.
5. Import P 100-1/2013 metadata (Cod seismic clădiri noi).
6. Import NP 007-2025 metadata (cod structuri cadre beton armat).
7. Import NP 133-2022 Vol. I-III metadata (apă-canal).

## Guardrails

- Do not import unofficial text.
- Do not copy commercial legal database content.
- Do not add legal interpretation as fact.
- Do not add a chatbot until source/provenance and citation discipline are stronger.
- Keep one act or one infrastructure change per pull request.
