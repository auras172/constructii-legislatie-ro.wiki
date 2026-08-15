# constructii-legislatie-ro Wiki

**Open-source, versioned construction legislation for Romania — structured for humans, Git, search, and AI.**

This wiki is the public orientation layer for [`constructii-legislatie-ro`](https://github.com/auras172/constructii-legislatie-ro), an open technical index for Romanian construction-related legislation.

The repository is not a legal advice service and is not an official government source. Always verify against official sources such as [legislatie.just.ro](https://legislatie.just.ro), Monitorul Oficial, and the relevant authorities.

## What this project is

The project keeps construction-related Romanian legal references in a Git-friendly format:

- Markdown files for acts and documentation.
- JSON metadata for machine-readable indexing.
- Import logs for provenance.
- Git history for diffs and review.
- Citation engine with canonical `#art-N`, `#pct-N`, and `#anexa-N` anchors for articles, technical provisions, and annexes.
- Auto-detected cross-reference graph between acts.
- A small static website for browsing.

## Current status (2026-08-15)

- **200 acts tracked** — 50 full official-source text imports + 150 metadata-only entries.
- **11,906 canonical anchors** across all full-text acts (`#art-N`, `#pct-N`, and `#anexa-N` formats, linkable directly).
- **Citation index** in `citations/citation-index.json` — every article mapped to its anchor and line number.
- **Knowledge graph** in `graph/` — 200 nodes, 375 confirmed edges, 0 needs_review edges.
- **Changelog** auto-generated from git history in `CHANGELOG.md` and `reports/changelog.json`.
- **Repository health dashboard** in `reports/repository-health.md` — score 100/100, 0 warnings.
- **OCKI layer** — repository specification, knowledge graph specification, relationship specification, AI Contract, repository manifest, and bootstrap template are now in the repo.
- **Machine-readable entry point** — `ocki-manifest.json` records 200 acts total, 50 full-text imports, and 150 metadata-only entries.
- Metadata schema v2 with relationship fields between acts.
- Import logs record source/provenance for all imports.
- CI validates metadata, Markdown hygiene, metadata/frontmatter parity, official text integrity, source URL availability, citation anchors, manifest generation, and health report.

## Start here

- [[Tracked acts]]
- [[Project status]]
- [[Metadata model]]
- [[Contribution guide]]
- [[Contribution guide#non-technical-contributors|Non-technical contributors]]
- [[Project roadmap]]
- [[Website]]
- [[Disclaimer]]

## Why Git matters

Legislation changes over time. Git helps make those changes inspectable:

- small commits show exactly what changed;
- pull requests allow source-backed review;
- metadata can be validated automatically;
- history preserves when a source was checked;
- structured files can later power search, RAG, citation tools, and compliance workflows.

## Contact

To contribute, open a GitHub issue or contact: **contact@radarmeseriasi.ro**
