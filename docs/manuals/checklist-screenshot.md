# Checklist screenshot app reale — DbForge (Modulo, tier C)

> **Stato evidenze:** pacchetto locale, zero GitHub/rete, nessuna app reale
> aperta in questa lane. **[DA VERIFICARE]** = da provare su census del repo +
> app seed running prima di affermarlo. Nessun ruolo e nessuna funzione sono
> dichiarati esistenti finché census (route/risorse/pagine/policy/seeder),
> etichetta UI esatta e screenshot reale non li provano. Superficie non
> trovata dal census = **ASSENTE motivata** (cosa cercato, dove, esito),
> mai sostituita da prototipo/mockup. Screenshot reali: **0** finora.

## Gate cattura (PASS/FAIL, evidenza per immagine)

- [ ] App reale running da repo censito: commit SHA, branch, URL locale,
      versioni PHP/Laravel/Filament nel [manifest](screenshots/README.md).
- [ ] Seed demo deterministico e sintetico, reset+seed rieseguibile:
      DB sintetico usa-e-getta dedicato, tabelle/dati fittizi, reset completo rieseguibile, 0 dati veri e 0 credenziali reali; **0 dati personali reali, 0 segreti/token, 0 URL con
      credenziali**.
- [ ] Un utente seed per ruolo provato, login provato, sessioni separate;
      ruolo ASSENTE motivata non si cattura e non si inventa.
- [ ] Viewport fissi: desktop **1440×900 @1x**, mobile **390×844 @2x**
      (PNG 780px); pagina intera o viewport dichiarato; mai ritaglio che
      nasconde errori.
- [ ] **Overflow orizzontale misurato = 0px** (`scrollWidth - clientWidth`)
      registrato per cattura; >0 = FAIL: fix UI alla fonte + ricattura.
- [ ] Route reale registrata (mai inventata) + ruolo + data + commit nel
      manifest; schermata inesistente = ASSENTE con evidenza census.
- [ ] Nome file semantico `<ruolo>-<schermata>-<viewport>.png`, niente date.
- [ ] Controllo visivo 100% dei PNG: dati personali 0, segreti 0, testi
      tagliati 0, stato UI quello dichiarato.
- [ ] Script di cattura versionato e riproducibile; ricattura da zero
      possibile.
- **Nota unità:** Pericoloso: solo DB sintetico usa-e-getta, mai dati veri. Prova negativa utente/admin obbligatoria come evidenza testuale nel manifest (PNG extra oltre il minimo ammesso, non conteggiato nel minimo).

## Catture attese: 2 PNG minimi (0 fatte)

| ID | Ruolo | Schermata attesa | Viewport | Route reale | Fatto |
|---|---|---|---|---|---|
| DB-01 | superadmin | superficie principale su DB sintetico [DA VERIFICARE] | desktop 1440×900 @1x | [DA VERIFICARE] | [ ] |
| DB-02 | superadmin | conferma azione distruttiva, oppure ASSENTE motivata se nessuna UI [DA VERIFICARE] | desktop 1440×900 @1x | [DA VERIFICARE] | [ ] |

Chiusura: ogni riga catturata **oppure ASSENTE motivata** da evidenza
census; inserite nei manuali con alt+didascalia; hash SHA-256 nel manifest
ricalcolato in QA (mismatch = FAIL); cambio UI sulla schermata =>
ricattura obbligatoria.
