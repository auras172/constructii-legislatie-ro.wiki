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

You do not need to know Git, Markdown, JSON, or programming to contribute.

Non-technical collaborators can help with:

- finding official source links;
- confirming whether a law, norm, order, procedure, or guide is relevant;
- checking whether an act is still active, repealed, or partially repealed;
- reporting missing acts;
- identifying relationships between acts;
- noticing outdated titles, dates, or authority names;
- suggesting clearer Romanian explanations for documentation pages;
- reviewing whether imported text preserves official numbering.

## How non-technical collaboration works

Use the simplest channel available:

1. Open a GitHub issue if you can.
2. If GitHub is uncomfortable, send the information to **contact@radarmeseriasi.ro**.
3. Include the official source link whenever possible.
4. Include the date when you checked the source.
5. Describe what you believe should be added or corrected.
6. A technical maintainer or AI-assisted contributor can turn the information into a pull request.

Recommended format:

```text
Act / topic:
Official source URL:
Date checked:
What should be added or corrected:
Why it matters:
Confidence:
```

If you are unsure, say so. Uncertainty is useful when it is visible.

## What non-technical contributors should not do

- Do not paste large amounts of text from commercial databases.
- Do not copy commentary, annotations, or paid legal publisher material.
- Do not present legal interpretation as confirmed fact.
- Do not send private data, client files, contracts, CUI lists, personal data, or secrets.
- Do not worry about formatting. Source evidence matters more than perfect Markdown.

## Maintainer responsibility

Maintainers and AI agents are responsible for converting non-technical input into repository-safe changes:

- metadata-only entries when text reuse is unclear;
- source-backed import logs;
- small pull requests;
- validation through repository scripts;
- explicit TODO or UNVERIFIED markers when claims cannot be confirmed.

Human review remains required before merge.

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
