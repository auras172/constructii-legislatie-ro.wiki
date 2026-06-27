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

### Română

Nu trebuie să știi Git, Markdown, JSON sau programare ca să contribui.

Poți ajuta foarte mult dacă lucrezi în construcții, proiectare, urbanism, juridic, administrație publică, instalații, autorizare sau conformitate.

Colaboratorii non-tehnici pot ajuta cu:

- găsirea linkurilor oficiale către acte, norme, ordine, proceduri sau ghiduri;
- confirmarea faptului că un act este relevant pentru construcții;
- verificarea dacă un act este în vigoare, abrogat sau parțial abrogat;
- raportarea actelor lipsă;
- identificarea legăturilor dintre acte;
- observarea titlurilor, datelor sau denumirilor de autorități depășite;
- propunerea unor explicații mai clare în limba română pentru documentația proiectului;
- verificarea faptului că textul importat păstrează numerotarea oficială a articolelor.

### Cum contribui dacă nu ești tehnic

Folosește cel mai simplu canal pentru tine:

1. Deschide un GitHub issue, dacă poți.
2. Dacă GitHub e incomod, trimite informația la **contact@radarmeseriasi.ro**.
3. Include linkul oficial, dacă îl ai.
4. Include data la care ai verificat sursa.
5. Spune clar ce crezi că trebuie adăugat sau corectat.
6. Un maintainer tehnic sau un contributor asistat de AI va transforma informația într-un pull request.

Format recomandat:

```text
Act / subiect:
Link oficial:
Data verificării:
Ce trebuie adăugat sau corectat:
De ce contează:
Nivel de încredere:
```

Dacă nu ești sigur, spune asta explicit. Incertitudinea este utilă când este vizibilă.

### Ce să NU trimiți

- Nu copia volume mari de text din baze de date comerciale.
- Nu copia comentarii, adnotări sau materiale de la edituri juridice plătite.
- Nu prezenta interpretări juridice ca fapt confirmat.
- Nu trimite date private, dosare de client, contracte, liste de CUI, date personale sau secrete.
- Nu te bloca în formatare. Sursa oficială și contextul sunt mai importante decât Markdown perfect.

### Responsabilitatea maintainerilor

Maintainerii și agenții AI sunt responsabili să transforme inputul non-tehnic în schimbări sigure pentru repository:

- intrări metadata-only când dreptul de reutilizare a textului nu este clar;
- import-log cu surse și dată;
- pull request-uri mici;
- validare prin scripturile repository-ului;
- marcaje explicite `TODO` sau `UNVERIFIED` când o afirmație nu poate fi confirmată.

Revizuirea umană rămâne obligatorie înainte de merge.

### English short version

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

Use the simplest channel available: open a GitHub issue or send the information to **contact@radarmeseriasi.ro** with the official source URL, date checked, what should be added or corrected, and your confidence level.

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
