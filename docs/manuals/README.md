# Manuali — DbForge (Modulo, tier C)

> **Stato evidenze:** pacchetto locale, zero GitHub/rete, nessuna app reale
> aperta in questa lane. **[DA VERIFICARE]** = da provare su census del repo +
> app seed running prima di affermarlo. Nessun ruolo e nessuna funzione sono
> dichiarati esistenti finché census (route/risorse/pagine/policy/seeder),
> etichetta UI esatta e screenshot reale non li provano. Superficie non
> trovata dal census = **ASSENTE motivata** (cosa cercato, dove, esito),
> mai sostituita da prototipo/mockup. Screenshot reali: **0** finora.

- **Responsabilita' attesa:** Strumenti di amministrazione e manutenzione del database (responsabilità da nome/confine nel README base locale) [DA VERIFICARE sulle superfici reali].
- **Ambito atteso [DA VERIFICARE]:** solo superadmin atteso: operazioni DB, conferme azioni distruttive, backup prima; utente/admin ASSENTE attesi.
- **Mount noto:** `laravel/Modules/DbForge` · **Lotto:** M-6 ·
  **Pagine:** 6 · **Screenshot app reale minimi:** 2 (fatti: 0)
- **Stato census manuals:** assenti al census locale 2026-12-26 pm
  [DA VERIFICARE di nuovo al landing: mai sovrascrivere manuals esistenti
  piu' ricchi; se esistono, fusione, non affiancamento].
- **Sviluppo di repo:** 0% finché non landato · **Verificato:** 0%
  (screenshot app reale 0/2)
- **Nota unità:** Pericoloso: solo DB sintetico usa-e-getta, mai dati veri. Prova negativa utente/admin obbligatoria come evidenza testuale nel manifest (PNG extra oltre il minimo ammesso, non conteggiato nel minimo).

| Pagina | Pubblico | Stato |
|---|---|---|
| [Manuale utente](manuale-utente.md) | ASSENTE atteso [DA VERIFICARE] | bozza condizionale |
| [Manuale admin](manuale-admin.md) | ASSENTE atteso [DA VERIFICARE] | bozza condizionale |
| [Manuale superadmin](manuale-superadmin.md) | unico ruolo atteso [DA VERIFICARE] | bozza condizionale |
| [Checklist screenshot](checklist-screenshot.md) | chi cattura su app seed | 2 catture attese, 0 fatte |
| [Manifest screenshot](screenshots/README.md) | tutti | vuoto: nessun PNG app reale |

## Ruoli: solo provati o DA VERIFICARE

Nessun ruolo utente/admin/superadmin è provato per questa unità dalle
evidenze locali: la tabella sopra dichiara l'atteso dal nome/confine.
Il census (route, risorse Filament, pagine Folio/Volt, policy, seeder)
conferma, corregge o dichiara ASSENTE motivata ciascun ruolo.

## Confini brick

Core/piattaforma in **Xot**, code/job in **Job**, audit in **Activity**, identità/ruoli in **User**: linkare, non copiare. Nessuna procedura DB di altri brick va duplicata qui.

## Landing (1 snapshot per repo)

1. Riverificare repo di destinazione, branch e assenza/presenza di
   `docs/manuals/` esistenti; se esistono piu' ricchi, fondere.
2. Contare i `.md` ricorsivi in `docs/` dell'unità: conteggio attuale
   [DA VERIFICARE] + 6 <= 100, altrimenti consolidamento BMAD/second
   brain in `docs/wiki/` prima o nello stesso snapshot, senza perdere
   conoscenza.
3. Un solo snapshot con i 6 file di questo pacchetto; read-back e QA
   link 0 rotti dopo il landing.
4. Screenshot reali in lotto separato o stesso lotto solo da app seed
   running: mai mockup/prototipo come app reale.

Regole: un capitolo = un compito; passi numerati con etichette UI esatte;
ogni immagine con alt + didascalia; segreti/dati personali reali mai nei
manuali o nelle catture.
