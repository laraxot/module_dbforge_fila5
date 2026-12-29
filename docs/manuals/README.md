---
title: "Manuale del modulo DbForge"
type: manual
tags: [manuale, dbforge, scaffold]
created: 2026-12-25
updated: 2026-12-25
issues: ["quaeris-tv/base_quaeris_fila5#1334"]
---

# Manuale del modulo DbForge

## A chi serve

A chi trova «DbForge» nell'elenco dei moduli e si chiede cosa faccia. Risposta breve: oggi
**niente che si possa usare**. Non c'è nulla da mostrare all'amministratore, quindi questo
manuale non ha schermate.

## Cosa c'è davvero (verificato il 2026-12-25 sul commit `2ba7073c4` di `dev`)

- La cartella `laravel/Modules/DbForge/` contiene solo `README.md`, `.gitignore`,
  `.gitattributes` e `docs/` (indici ADR e contratti vuoti: «Nessun ADR registrato»,
  «Nessun contratto registrato»).
- Nessun `module.json`, `composer.json`, `app/`, `routes/`, `lang/`, `config/`: niente
  pannello, pagine, risorse Filament, comandi artisan o configurazione.
- `php artisan route:list --except-vendor | grep -i dbforge` non restituisce nessuna rotta.

## Dove compare il nome

Il nome compare solo fuori dal modulo, come segnaposto:

- `laravel/modules_statuses.json`: `"DbForge": true`;
- `Modules/Xot/app/Adapters/Filament/PanelModuleAdapter.php`: icona `heroicon-o-circle-stack`,
  gruppo `system`, ordine 180;
- `Modules/Xot/app/Filament/Widgets/ModulesOverviewWidget.php`: descrizione «Strumenti database»
  (testo in `Modules/Xot/lang/it/widgets.php`);
- `Modules/Xot/app/Console/Commands/ViewDatabaseConfigCommand.php`: il commento lo dice copia di
  `Modules\DbForge\Console\Commands\ViewDatabaseConfigCommand`, classe che in questo repository
  **non esiste**. Il comando funzionante è quello di Xot. Stessa cosa per
  `ParsePrintPageStringCommand`, dichiarato mirror di una classe DbForge inesistente.

## Prima di aggiungere funzioni

Il [README del modulo](../../README.md) chiede di fissare scopo e confini negli ADR
(`docs/adr/`) prima di scrivere codice, per non duplicare strumenti già presenti in Xot.
Quando il modulo avrà un pannello, questo manuale andrà riscritto con schermate reali.
