# Contribution guide

This project welcomes developers, engineers, architects, legal researchers, AI builders, and public-sector specialists.

Contact: **contact@radarmeseriasi.ro**

## Core rules

- One issue = one pull request.
- One act per file.
- Cite an official or primary source.
- Record the access date.
- Keep changes small.
- Do not invent legal text.
- Do not present interpretation as fact.
- Do not mass-import unverified content.

## Good first contributions

Good first tasks include:

- verifying official source URLs;
- adding metadata-only entries;
- improving import logs;
- correcting metadata typos;
- improving documentation;
- adding source-backed relationships between acts;
- improving website display without changing legal text.

## Non-technical contributors

See the dedicated [[Non-technical contributors]] page for the Romanian guide and English summary.

## AI-assisted contributions

AI agents can help, but they must follow repository rules:

- read `README.md`, `CONTRIBUTING.md`, `AGENTS.md`, and `PROMPTS.md`;
- preserve legal numbering;
- keep PRs scoped;
- cite sources;
- stop when requirements are ambiguous;
- never fabricate articles, dates, or legal claims.

Human review is required before merge.

## Pull request checklist

Before opening a PR, run:

```sh
git diff --check
node scripts/validate-metadata.mjs
node scripts/check-markdown-hygiene.mjs
node scripts/check-metadata-parity.mjs
```

If the site is affected:

```sh
cd site
npm ci
npm run build
```

## Source evidence

Every meaningful legal-data change should include:

- official source URL;
- access date;
- what changed;
- whether the change is metadata-only or full-text;
- known limitations.
