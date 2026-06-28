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
- A small static website for browsing - https://constructii-legislatie-mr0fgj81f-auras172s-org.vercel.app/about/

## Current status

- Eight full official-source text imports:
  - Legea 50/1991
  - Legea 10/1995
  - Legea 350/2001 (2016 snapshot; newer Portal Legislativ versions exist and reconciliation is a follow-up)
  - Ordin MDRAP 839/2009
  - HG 343/2017
  - Legea 372/2005
  - Legea 307/2006
  - OUG 195/2005
- Metadata schema includes v2 fields and relationship fields between acts.
- Import logs record source/provenance for full-text imports.
- Static website is built with Next.js and deployed through Vercel.
- CI validates metadata, Markdown hygiene, metadata/frontmatter parity, and site build.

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
