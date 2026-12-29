---
title: "DbForge — in avvio"
type: note
created: 2026-01-20
updated: 2026-12-28
---

# DbForge — in avvio

Repository in avvio del futuro modulo DbForge per Laraxot: allo stato attuale contiene solo documentazione (`docs/adr/`, `docs/contracts/`) e `.gitignore`. Nessun codice.

## Perché esiste

Il nome indica l’intenzione — strumenti per forgiare/gestire database nell’ecosistema Laraxot — ma scopo preciso e confini sono da definire negli ADR prima di scrivere codice: questo README dichiara onestamente lo stato scaffold.

## Cosa fa

- Documentazione ADR in `docs/adr/`.
- Contratti in `docs/contracts/`.
- Nient’altro: niente `app/`, niente `composer.json`, niente `module.json`.

## Confini — cosa non fa

- Non è installabile e non fornisce funzionalità.
- Non duplica strumenti esistenti finché gli ADR non fissano scopo e confini rispetto ai moduli Laraxot esistenti.

## Stack e requisiti

- Nessun requisito: solo documentazione Markdown.

## Installazione e uso

Nessuna installazione. Chi vuole contribuire parte dagli ADR in `docs/adr/` e dai contratti in `docs/contracts/`.

## Documentazione

ADR in `docs/adr/`, contratti in `docs/contracts/`.

## Sviluppo

- Branch di lavoro: `dev`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

Nessuna licenza dichiarata in root: da verificare prima di riuso o redistribuzione.
