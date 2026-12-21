# Contributing to ARA 2829 — Heritage Guide · Old Maps

Thanks for helping this local-first, trilingual history & heritage agent.

## Ground rules
- **Local-first**: no accounts, trackers, external APIs or network calls; works offline from disk.
- **i18n parity**: every string in English, Português (PT-BR) and Español; update all three READMEs and `docs/guide.md` together.
- **Inclusive interpretation**: name missing voices, cite repository + shelfmark, and note accessibility.

## Develop & test
```sh
node tests/run.mjs
```
Must pass before a PR; CI runs the same command.

## Pull requests
One topic per PR; state languages touched and how you verified EN/PT/ES.

## Português
Mantenha local-first, paridade EN/PT/ES e rode `node tests/run.mjs` antes do PR; inclua vozes ausentes e acessibilidade.

## Español
Mantén local-first, paridad EN/PT/ES y ejecuta `node tests/run.mjs` antes del PR; incluye voces ausentes y accesibilidad.
