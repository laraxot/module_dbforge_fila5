---
title: "Manuale DbForge"
type: manuals-index
status: active
module: DbForge
audience: utente, amministratore, super-admin, agente AI
created: 2026-12-26
updated: 2026-12-29
issues: [1337, 1290]
qmd: "manuale dbforge indice ingresso pannello ruoli menu problemi"
---

# Manuale DbForge

DbForge è un **contenitore vuoto**: non c'è niente da usare.

## In breve

- **Stato**: la cartella contiene solo `README.md` e `docs/`: nessun `module.json`, nessun codice, nessun pannello
- **Perché lo vedi**: il nome compare in `laravel/modules_statuses.json` e nell'elenco dei moduli di Xot
- **Per chi**: sviluppatori

## Cosa vuoi fare?

| Voglio… | Vai a |
|---|---|
| Capire dove compare il nome | [Dettagli tecnici](README.md) |
| Leggere la dichiarazione per l'utente | [Manuale utente](manuale-utente.md) |
| Leggere la configurazione del database | usa il comando di Xot citato nei dettagli tecnici |

## Prima di aggiungere funzioni

Fissa scopo e confini in un ADR, per non duplicare strumenti già presenti in Xot.

## Limiti e stato delle prove

- Nessuna schermata e nessuna prova per ruolo: non ci sono pagine. Lo dichiara anche [screenshots.json](screenshots.json).

## Dove guardare nel codice

Percorsi dalla radice del repository, utili anche agli agenti AI.

- `laravel/modules_statuses.json`: `DbForge` risulta attivo pur senza codice
- `laravel/Modules/Xot/app/Adapters/Filament/PanelModuleAdapter.php`: nome e icona nel menu dei moduli

## PDF derivato

`manuale-utente.pdf` in questa cartella e' rigenerato il 2026-12-28 da `manuale-utente.md` con `bin/build-manuals-pdf.py` (base dev bbcd609096, sha256 fonte: d87684a28527c527c39e87cdbd8620f7178c225a26e1c22eed6ff075d3b5de00); la fonte canonica resta il Markdown.

## Pagine confluite qui

Il 2026-12-29 (#1314) sono state tolte le pagine modello tornate con la sincronizzazione dei moduli (nessuna schermata, ruoli di altri progetti): elenco e testi in `docs/qualita/audits/documenti-consolidati-nelle-raccolte.csv`.

---

[Tutti i manuali](../../../../../docs/manuals/index.md) · [Regole dei file Markdown](../../../../../docs/agenti-e-operazioni/rules/convenzione-file-md-rule.md)
