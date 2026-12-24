# Project status

Last updated: 2026-12-24 (repository snapshot `origin/main@89e28ea`).

This page summarizes what has been completed so far in `constructii-legislatie-ro`.

The GitHub repository remains the source of truth. This wiki is a human-readable project overview.

## Current repository state

- Public repository: `auras172/constructii-legislatie-ro`
- Public wiki: enabled and populated.
- Static website: Next.js App Router under `site/`.
- Validation: metadata, Markdown hygiene, metadata/frontmatter parity, official text integrity, citation anchors, health report, changelog, CodeQL, Vercel preview.
- License model: MIT for original project structure/code/docs; imported official text has source-specific provenance and reuse notes.
- Disclaimer: not legal advice and not an official government source.

## Completed milestones

### Repository foundation

- Initial repository structure, README, disclaimer, contribution rules, code of conduct, MIT license.
- Metadata schema v2 with relationship fields.
- Source tracking notes.
- AGENTS.md for human + AI contributor rules.
- PROMPTS.md for reusable AI-assisted contribution prompts.
- PR template with mandatory 6-field Evidence Footer.

### Historical corpus examples

The following full-text and metadata-only examples describe the 2026-08-30 snapshot, not the current corpus. The inventory refresh is pending in [PR #660](https://github.com/auras172/constructii-legislatie-ro/pull/660); until it merges, use `metadata/acts/*.json` and the manifest at the pinned main snapshot for current per-act state.

Full-text imports:

| Act | Domain | Articles |
|-----|--------|----------|
| Legea 50/1991 | autorizatii | 64 |
| Legea 10/1995 | calitate | 44 |
| Legea 350/2001 | urbanism | 68 |
| Ordin MDRAP 839/2009 | autorizatii | 85 |
| HG 343/2017 | receptie | 43 |
| Legea 372/2005 | energetic/nZEB | 43 |
| Legea 307/2006 | incendiu | 58 |
| OUG 195/2005 | mediu | 105 |
| Legea 292/2018 | mediu | 34 |
| Legea 319/2006 | munca | 53 |
| HG 300/2006 | munca | 73 |
| Legea 481/2004 | incendiu | 82 |
| OUG 21/2004 | incendiu | 47 |
| Ghid RTC 13-2024 | calitate beton | 2 |

Metadata-only entries:

- Normativ P 118-1/2025 (securitate incendiu — 698 pag., metadata only)
- Normativ P 118/2-2013 (instalații de stingere incendiu, metadata only)
- Normativ P 118/3-2015 (instalații de detectare, semnalizare și avertizare incendiu, metadata only)
- Legea 141/2026 (accelerarea implementării investițiilor publice în domeniul construcțiilor, metadata only)
- OUG 31/2025 (simplificarea procedurilor în urbanism și construcții; modifică Legea 350/2001 și Legea 50/1991, metadata only)
- NP 086-2005 (instalații automate de stingere incendiu, metadata only; abrogat de P 118/2-2013)
- Mc 001-2022 (performanță energetică clădiri / nZEB)
- RTC 3-2022 (ghid nZEB / soluții tehnice pentru performanță energetică, metadata only)
- RTC 7-2022 (ghid pentru prevenirea și controlul radonului în clădiri noi, metadata only)
- RTC 8-2022 (ghid BIM pentru managementul și monitorizarea informațiilor, metadata only)
- Normativ P 130-2025 (urmărire comportare exploatare)
- Normativ P 100-1/2013 (Cod de proiectare seismică — clădiri noi)
- NP 133-2022 (alimentare apă și canalizare, 3 volume — Vol. I–III; în vigoare feb. 2023)
- NP 007-2025 (cod proiectare structuri beton armat cadre; în vigoare 01.01.2026)
- P 100-3/2019 (evaluarea seismică a clădirilor existente)
- I 9-2022 (instalații sanitare)
- NP 005-2022 (construcții din lemn)
- I 7-2011 (instalații electrice)
- NP 051-2012 (accesibilitate)
- CR 2-1-1.1/2022 (beton)
- CR 6-2013 (structuri din zidărie)
- NP 015-2022 (spitale)
- ISCIR PT A1-2010, PT R1-2010, PT R2-2010, PT R3-2010, PT R8-2010, PT CR4-2009, PT CR8-2009, PT C1-2010, PT C4-2010, PT C6-2010, PT C7-2010, PT C8-2010, PT C9-2010, PT C10-2010
- ANRE Ordin 66/2023, Ordin 59/2013, Ordin 17/2022, Ordin 81/2022, Ordin 133/2022, Ordin 4/2023, Ordin 70/2023, Ordin 20/2025, Ordin 15/2026, Ordin 53/2024, Ordin 60/2024, Ordin 65/2024, Ordin 160/2020, Ordin 68/2020, Ordin 22/2020, Ordin 16/2021, HG 90/2008
- NE 012 series — NE 012/1-2007, NE 012/2-2010, NE 012/1-2022, NE 012/2-2022 metadata-only entries (historical and active concrete norms).
- ISC governance — OG 63/2001 and HG 525/2013 metadata-only entries.

### Citation engine

- **6,681 canonical `{#art-N}`, `{#pct-N}`, and `{#anexa-N}` anchors** across 71 full-text acts in the current repository snapshot.
- Every anchor is within `OFFICIAL_TEXT_START` / `OFFICIAL_TEXT_END` blocks only.
- `citations/citation-index.json` — machine-readable registry: slug → article/provision/annex → anchor + line number.
- CI validates anchor presence, format, and no duplicates on every push.
- Enables: `legi/lege-50-1991.md#art-7` as a stable deep link.

### Recent deliveries

Current merged metadata deliveries include PRs #508–#521: Legea 255/2010, Legea 98/2016, HG 395/2016, Legea 114/1996, Legea 196/2018, Legea 152/1998, Legea 121/2014, Legea 33/1994, Ordinul MDRT 1530/2012 / CR 0-2012, Ordinul MDRT 1655/2012 / CR 1-1-3/2012, Ordinul MDRT 1751/2012 / CR 1-1-4/2012, Ordinul MDRT 2690/2010 / NP 122:2010, Ordinul MTCT 2055/2005 / C 107-2005 și Ordinul MDRT 2513/2010.

- #477 — HG 808/2005 full-text.
- #478 — HG 862/2016 full-text.
- #479 — HG 90/2008 full-text.
- #480 — HG 1236/2012 full-text.
- #481 — HG 272/1994 full-text.
- #482 — HG 172/2024 full-text.
- #483 — GM 010-2000 full-text.
- #484 — RTC 11-2022 full-text.
- #485 — RTC 6-2022 full-text.
- #486 — RTC 7-2022 full-text.
- #487 — Ordin MDLPA 2719/2024 metadata-only.

- #388 — HG 571/2016 full-text.
- #392 — P 118-1/2025 full-text from Portal Legislativ HTML.
- #399 — NP 022-2021 full-text with `pct-*` anchors.
- #401 — P 118/3-2015 full-text with `pct-*` and `anexa-*` anchors.
- #404 — P 118/2-2013 full-text with `pct-*` and `anexa-*` anchors.

PR #407 for NP 074-2022 is merged and included in the current `main` snapshot.

### Current milestone

- The repository passed the 100-act milestone after the metadata-only imports through PR #299.
- PR #301 added the full official text for Ordin ANRE 59/2013; PR #308 added RTC 8-2022; PR #310 added the full official text for RTC 13-2024; PR #311 added RTC 7-2022.
- Current corpus: **300 acts, 71 full-text, 229 metadata-only**.
- Current graph: **300 nodes, 576 confirmed edges, 48 auto-detected references, 0 unresolved**.
- Current health: **100/100, 0 warnings**.
- Recorded metadata statuses: **202 unknown, 80 active, 16 repealed, 2 partially repealed**. These values are not an independent legal-validity audit.
- Health measures technical repository integrity, not legal validity.

### Cross-reference graph

- `scripts/detect-cross-references.mjs` scans official text for act references (Legea/HG/OUG/Ordin patterns).
- **314 auto-detected references** are recorded in the current manifest.
- **81 resolved cross-references** are recorded in the current manifest; the remainder stay outside the confirmed graph until explicitly verified.
- Top cited: `lege-50-1991` (19×), `lege-10-1995` (8×), `lege-350-2001` (6×).
- Output: `cross-references/relationships-auto.json` (aggregated) + `cross-references/relationships-diff.md` (diff vs existing `related_acts`).
- Relationship graph review completed in PR #101 and PR #104; subsequent metadata imports keep `graph/graph.json` current.
- Current graph snapshot at legal `origin/main` `89e28ea`: **300 nodes, 576 confirmed edges, 48 auto-detected references, 0 unresolved**.

### Changelog

- `scripts/generate-changelog.mjs` reads `git log HEAD`, classifies commits by type.
- Generates `CHANGELOG.md` (✅ full-text / 📋 metadata-only badges) and `reports/changelog.json`.
- Integrated into CI — regenerated on every push.

### Repository health dashboard

- `scripts/repository-health-report.mjs` generates `reports/repository-health.md` and `reports/repository-health.json`.
- **Health score: 100 / 100**.
- Current warnings: **0**.
- Covers: coverage matrix, statistics, import-log presence, parity checks.

### Provenance and validation

- `COPYRIGHT_NOTES.md`, `INDEX.md` (legislation status matrix for humans and AI agents).
- `ocki-manifest.json` added as the machine-readable repository entry point.
- Manifest generator added and guarded so counts are derived from `acts[]` and validated before write.
- Validation scripts: `validate-metadata.mjs`, `check-markdown-hygiene.mjs`, `check-metadata-parity.mjs`, `check-official-text-integrity.mjs`, `validate-citation-anchors.mjs`, `generate-manifest.mjs`.
- Import logs are generated for the current full-text and metadata-only corpus; the manifest currently reports 71 full-text acts and 229 metadata-only acts.
- `scripts/audit-source-url.mjs` added as a safe source-audit helper; it verifies official URL availability and hashes fetched bodies without importing legal text.
- `scripts/hash-official-text.mjs` and the extended official text integrity checker validate recorded hashes for all 71 imported official-text blocks.
- Anchor convention documented in `docs/anchor-convention.md`.
- Metadata model documented.
- README documents the Verified Excerpts vs Generated Output boundary for future search/RAG workflows.
- Manifest validation added to CI.

### OCKI and AI-native repository layer

- OCKI Repository Specification v1 added.
- Knowledge Graph Specification added.
- Relationship Type Specification added.
- AI Contract v1 added.
- Repository Bootstrap Template added under `templates/repository-template/`.
- Repository Manifest records the current counts: 300 acts total, 71 full-text, 229 metadata-only.

### Website

- Static Next.js site under `site/`.
- Romanian UI, per-act pages, provenance pages, static Pagefind search.
- Vercel deployment, Vercel Web Analytics, CI site build workflow.

## Recent PR history (since June 2026)

- #61 — Normativ P 118-2025 metadata entry.
- #63 — Mc 001-2022 metadata entry.
- #64 — Normativ P 130-2025 metadata entry.
- #66 — Repository `INDEX.md` and legislation status matrix.
- #67 — MDLPA construction regulations backlog research.
- #68 / #70 — P 118-1/2025 indicativ fix (P 118-2025 → P 118-1/2025 per DOCX heading).
- #71 — Official text integrity checker CI script.
- #74 — Repository health dashboard.
- #75 — Citation engine: 799 `{#art-N}` anchors + citation index.
- #76 / #77 / #79 — Changelog generator (HEAD fix for CI shallow checkouts).
- #78 — Cross-reference auto-detector: 272 references, 42 resolved.
- #81 — OCKI Repository Specification v1.
- #85 — Knowledge Graph Specification.
- #86 — Relationship Type Specification.
- #87 — AI Contract v1.
- #89 — Repository Manifest / machine-readable repo entry point.
- #88 — Repository Bootstrap Template.
- #90 — Fix stale INDEX.md anchor note (anchors present since PR #75).
- #91 — OCKI README rewrite, repository Open Graph image, health report refresh.
- #92 — Resolve HG 343/2017 article heading/count ambiguity (Closes #45).
- #93 — Document P 130-2025 effective_date anomaly as official-source anomaly (Closes #73).
- #94 — Metadata-only entry: Normativ P 100-1/2013 (Cod de proiectare seismică).
- #95 — Metadata-only: NP 133-2022 (alimentare apă și canalizare, 3 volume).
- #97 — Metadata-only: NP 007-2025 (cod proiectare structuri beton armat cadre; în vigoare 01.01.2026).
- #101 / #104 — Promote reviewed graph edges; graph now fully reviewed (43 confirmed, 0 needs_review).
- #126 — Metadata-only: Ordin ANRE 66/2023 (autorizare electricieni).
- #127 — Readiness report: ANRE Track B / Ordin 59/2013 racordare.
- #128 — Metadata-only: Ordin ANRE 59/2013 (racordare utilizatori la rețele electrice).
- #129 — Metadata-only: Ordin ANRE 65/2024 amendment to Ordin 66/2023.
- #130 — Editorial hygiene: normalize Ordin ANRE 65/2024 diacritics.
- #131 — Metadata-only: Legea 64/2008 as ISCIR legal basis.
- #133 — Documentation-only: ANRE Track B readiness follow-up.
- #134 — Metadata-only: ISCIR PT C 1-2010 (cazane, supraîncălzitoare, economizoare independente).
- #135 — Metadata-only: ISCIR PT C 4-2010 (recipiente metalice stabile sub presiune).
- #138 — Metadata-only: CR 6-2013 (cod de proiectare pentru structuri din zidărie).
- #139 — Metadata-only: P 118/2-2013 (instalații de stingere incendiu).
- #140 — Metadata-only: P 118/3-2015 (instalații de detectare, semnalizare și avertizare incendiu).
- #141 — Fix P 118-1/2025 import-log provenance alignment.
- #142 — Promote Legea 307/2006 citations to P 118-1/2025 and P 118/3-2015 into graph metadata.
- #144 — Metadata-only: NE 012/1-2007 (producerea betonului, istoric, abrogat).
- #145 — Metadata-only: NE 012/2-2010 (executarea lucrărilor din beton, istoric, abrogat).
- #146 — Metadata-only: NE 012/1-2022 (succesor activ NE 012/1-2007).
- #147 — Metadata-only: NE 012/2-2022 (succesor activ NE 012/2-2010).
- #148 — Metadata-only: OG 63/2001 (înființarea ISC; relație confirmată cu Legea 10/1995).
- #150 — Metadata-only: HG 525/2013 (atribuții, structură și posturi ISC; relație confirmată cu OG 63/2001).
- #152 — Source URL audit helper for safe provenance checks without text import.
- #153 — Source audit workflow documentation.
- #155 — Metadata-only: Ordin ANRE 60/2024 amendment to Ordin ANRE 59/2013.
- #156 — Metadata-only: ISCIR PT C6-2010.
- #157 — Promote Ordin ANRE 59/2013 citation to Normativ I7-2011.
- #158 — Metadata-only: NP 086-2005 and P 118/2-2013 abrogation relationship.
- #161 — GitHub Action: source URL audit workflow for metadata PRs.
- #163 — Fix metadata: link P 118/3-2015 to Legea 307/2006.
- #164 — Fix metadata: link Legea 64/2008 to ISCIR prescriptions; health 100/100.
- #166 — Metadata-only: Ordin ANRE 53/2024 amendment to Ordin ANRE 59/2013.
- #167 — Metadata-only: ISCIR PT C7-2010.
- #169 — Metadata-only: ISCIR PT C8-2010.
- #170 — Integrity infrastructure: official text hash mechanism.
- #171 — Metadata-only: HG 90/2008 effective-date dependency for Ordin ANRE 59/2013.
- #173 — Documentation/status refresh after HG 90/2008 import.
- #174 — Integrity: backfill recorded official-text hashes for all 13 full-text imports.
- #175 — Metadata-only: ISCIR PT C9-2010.
- #176 — Metadata-only: ISCIR PT C10-2010.
- #177 — Documentation/status refresh after PT C9/PT C10 imports.
- #179 — Metadata-only: ISCIR PT R1-2010.
- #180 — Metadata-only: ISCIR PT R3-2010.
- #181 — Metadata-only: ISCIR PT R8-2010.
- #182 — Documentation/status refresh after PT R8 import.
- #183 — Metadata-only: Ordin ANRE 17/2022 amendment to Ordin ANRE 59/2013.
- #184 — Metadata-only: Ordin ANRE 133/2022 amendment to Ordin ANRE 59/2013.
- #185 — Metadata-only: Ordin ANRE 81/2022 amendment to Ordin ANRE 59/2013.
- #186 — Documentation/status refresh after ANRE 2022 imports.
- #187 — Import-log documentation: Rectificare ANRE 17/2022 recorded as non-material correction.
- #192 — Metadata-only: RTC 3-2022 and source-audit fallback hardening for MDLPA runner reachability.
- #194 — Metadata-only: Ordin ANRE 4/2023 amendment to Ordin ANRE 59/2013.
- #200 — Metadata-only: Ordin ANRE 70/2023 amendment to Ordin ANRE 59/2013; official Portal Legislativ link availability issue documented explicitly.
- #201 — Documentation/status refresh after Ordin ANRE 70/2023 import.
- #202 — Metadata-only: Ordin ANRE 20/2025 amendment to Ordin ANRE 59/2013.
- #203 — Documentation/status refresh after Ordin ANRE 20/2025 import.
- #204 — Metadata-only: Ordin ANRE 15/2026 amendment to Ordin ANRE 59/2013 and Ordin ANRE 53/2024.
- #205 — Metadata-only: Ordin ANRE 160/2020 amendment to Ordin ANRE 59/2013.
- #206 — Metadata-only: Ordin ANRE 68/2020 amendment to Ordin ANRE 59/2013.
- #207 — Metadata-only: Ordin ANRE 22/2020 amendment to Ordin ANRE 59/2013.
- #208 — Metadata-only: Ordin ANRE 16/2021 amendment to Ordin ANRE 59/2013.
- #209 — Documentation-only: Mermaid graph overview.
- #210 — Fix Ordin ANRE 16/2021 and Ordin ANRE 59/2013 check-date provenance.
- #211 — Fix Ordin ANRE 59/2013 Markdown frontmatter check date.
- #212 — Metadata-only: Legea 141/2026 for accelerating public construction investments.
- #213 — Documentation/status refresh after Legea 141/2026 import.
- #215 — Clarify Legea 141/2026 provenance, effective date, and manifest counts.
- #217 — Add E-monitor provenance for Legea 141/2026.
- #218 — Reconcile Legea 350/2001 to the latest Portal Legislativ consolidated source.
- #219 — Site badges for full-text vs metadata-only acts.
- #220 — Refresh cross-reference artifacts after the Legea 350/2001 reconciliation.
- #223 — Resolve the Legea 10/1995 → HG 525/2013 graph edge and return graph to 0 pending.
- #265 — Metadata-only: Ordin MAI 180/2022 fire authorization methodology.
- #266 — Metadata-only: OUG 31/2025, amending Legea 350/2001 and Legea 50/1991.

## Next practical steps

1. Continue ISCIR expansion only with source-backed candidates beyond the completed Ordin 663/2010 PT C package.
2. Keep graph exports synced after metadata relationship changes.
3. Keep `ocki-manifest.json` and generated reports synced after each import.
4. Continue source-backed relationship promotion after focused audits.
5. Continue MDLPA metadata-only expansion from the remaining backlog.
6. Improve contributor-facing docs and good-first issue hygiene.

## Guardrails

- Do not import unofficial text.
- Do not copy commercial legal database content.
- Do not add legal interpretation as fact.
- Do not apply date corrections without official M.Of. source.
- Keep one act or one infrastructure change per pull request.
