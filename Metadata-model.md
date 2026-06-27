# Metadata model

The repository uses JSON metadata to make legislation easier to validate, browse, and later search.

Schema file:

```text
metadata/schema.json
```

Act metadata files:

```text
metadata/acts/<slug>.json
```

## Core fields

Each act metadata file is expected to describe factual, source-backed data such as:

- title
- short title
- type
- number
- year
- domain
- status
- source URL
- official source
- last checked date
- tags

## v2 fields

The schema also supports optional richer fields, including:

- canonical citation
- issuer
- issuing body kind
- official detail URL
- publication medium
- issue date
- effective date
- version kind
- consolidated-as-of date
- article count
- annex count
- import method
- rights note

These fields should be filled only when they can be verified from official or primary sources.

## Relationship fields

The schema supports optional relationship fields:

- `related_acts`
- `implements`
- `amends`
- `amended_by`

Rules:

- Relationship fields use repository slugs, not free-form titles.
- Do not infer relationships from memory.
- If the relationship is uncertain, mark it TODO or leave it absent.
- JSON metadata remains the canonical machine-readable source.

## Validation

The repository includes validation scripts:

```sh
node scripts/validate-metadata.mjs
node scripts/check-markdown-hygiene.mjs
node scripts/check-metadata-parity.mjs
```

Pull requests should keep these checks green.
