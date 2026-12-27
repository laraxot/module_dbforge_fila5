# Manuale superadmin — DbForge (Modulo, tier C)

> **Stato evidenze:** pacchetto locale, zero GitHub/rete, nessuna app reale
> aperta in questa lane. **[DA VERIFICARE]** = da provare su census del repo +
> app seed running prima di affermarlo. Nessun ruolo e nessuna funzione sono
> dichiarati esistenti finché census (route/risorse/pagine/policy/seeder),
> etichetta UI esatta e screenshot reale non li provano. Superficie non
> trovata dal census = **ASSENTE motivata** (cosa cercato, dove, esito),
> mai sostituita da prototipo/mockup. Screenshot reali: **0** finora.

- **Pubblico:** superadmin — stato ruolo: **unico ruolo atteso** [DA VERIFICARE]
- **Prova richiesta per il ruolo:** superficie reale (panel/route/comandi esposti in UI) provata da census + app su DB sintetico usa-e-getta.
- **Ambito atteso dal nome/confine [DA VERIFICARE]:** solo superadmin atteso: operazioni DB, conferme azioni distruttive, backup prima; utente/admin ASSENTE attesi.
- **Mount noto:** `laravel/Modules/DbForge` (composizione locale; repo di destinazione
  da riverificare al landing, mai dedotto dal nome).
- **Lotto:** M-6 · **Screenshot minimi unità:** 2
  (vedi [checklist](checklist-screenshot.md))
- **Nota unità:** Pericoloso: solo DB sintetico usa-e-getta, mai dati veri. Prova negativa utente/admin obbligatoria come evidenza testuale nel manifest (PNG extra oltre il minimo ammesso, non conteggiato nel minimo).

## Census prima dei capitoli

Termini/superfici da cercare nel repo dell'unità (ricerca, non affermazione
che esistano): route/risorse Filament/pagine, policy e guard, operazioni esposte (schema/dati/backup/restore/migrazioni solo se provate), conferme distruttive, audit log, config senza segreti visibili. Registrare file:line per ogni superficie
trovata e l'esito negativo per quelle cercate e assenti. Vince il census:
capitolo senza superficie provata si cancella o diventa ASSENTE motivata.

## Capitoli condizionali (da confermare o cancellare col census)

1. Se il census prova una superficie superadmin: inventario delle operazioni esposte, una a una, con rischio (lettura/scrittura/distruttiva) dichiarato per ciascuna.
2. Per ogni operazione distruttiva provata: conferma richiesta (testo esatto), backup preventivo richiesto o no, reversibilità, audit registrato.
3. Prerequisito non negoziabile di ogni prova/cattura: DB sintetico usa-e-getta, mai dati veri, mai credenziali/segreti visibili in schermata o manifest.
4. Se nessuna UI esiste (solo codice/comandi): ASSENTE motivata con grep route/risorse = 0 registrato; i comandi CLI non si documentano come schermate.

## Struttura obbligatoria di ogni compito (compilare da app reale)

Per ogni compito confermato dal census, in quest'ordine; finché un campo
manca resta **[DA VERIFICARE]** e il compito non conta in Verificato:

1. **Obiettivo** in una riga, con le parole dell'utente (glossario semplice).
2. **Prerequisiti:** ruolo provato, permessi, dati seed necessari.
3. **Route reale:** [DA VERIFICARE: mai dedotta; da census route/Folio/Filament]
4. **Passi numerati** con **etichette UI esatte** lette sulla schermata reale
   (traduzioni reali; enum con label tradotte, mai valori grezzi).
5. **Risultato atteso** osservabile (stato, messaggio tradotto, record creato).
6. **Errori noti e rimedio:** validazione, permesso negato, link scaduto,
   conflitto, provati su app.
7. **Screenshot:** ID [checklist](checklist-screenshot.md) + alt text
   (>=20 caratteri, ruolo+schermata+stato) + didascalia (ruolo, route,
   viewport, data, «dati demo sintetici»).

## Permessi negativi da provare

- [ ] Utente e admin non-superadmin su route diretta: negati (403/404) senza leak di schema/dati; evidenza nel manifest.
- [ ] Operazione distruttiva senza conferma: deve essere impossibile o confermata esplicitamente [DA VERIFICARE su DB sintetico].
- [ ] Segreti/credenziali DB: mai visibili in UI, screenshot, manifest o manuali.
- [ ] Ruolo senza permesso: superficie non visibile **e** route diretta
      negata (403/404 senza leak di dati altrui).
- [ ] ID di altro utente/tenant, se applicabile: negato senza leak
      [DA VERIFICARE se applicabile].

## Confini brick (linkare, non copiare)

Core/piattaforma in **Xot**, code/job in **Job**, audit in **Activity**, identità/ruoli in **User**: linkare, non copiare. Nessuna procedura DB di altri brick va duplicata qui.

## Chiusura pagina

- [ ] Ogni [DA VERIFICARE] rimosso solo con evidenza (file:line census o
      screenshot app reale in [manifest](screenshots/README.md)).
- [ ] Ruolo senza superficie reale: questa pagina diventa **ASSENTE
      motivata** in poche righe (cosa cercato, dove, esito).
- [ ] 0 link relativi rotti; cap docs unità <=100 `.md` ricorsivi dopo il
      landing (conteggio registrato prima dello snapshot).
