# Website

The repository includes a small static website under:

```text
site/
```

Public deployment: <https://constructii-legislatie-ro.vercel.app/>

It is built with Next.js App Router and static export.

## Pages

Current site scope:

- homepage;
- legislation index;
- per-act pages;
- provenance pages;
- static search;
- contributor guide;
- about/disclaimer page.
- visual GitHub links and MIT license link.

## Design constraints

The website must remain:

- static;
- no database;
- no authentication;
- no chatbot;
- no legal advice;
- source-linked;
- clear that official sources remain authoritative.

## Build command

```sh
cd site
npm ci
npm run build
```

## Deployment

The repository includes Vercel configuration and a site build workflow.

Deployment should serve the static site output from `site/out`.

## Content policy

The site can display metadata, source links, relationship links, and provenance summaries.

It should not silently present imported legal text as official truth. Official sources remain authoritative.
