# Il Banco – cassa per le serate a carte

App per segnare ricariche e calcolare chi paga chi. Funziona offline dopo la prima apertura.

## Pubblicarla (una volta sola, gratis)
**GitHub Pages:** crea un repo pubblico, carica tutti i file di questa cartella nella radice,
poi Settings → Pages → Branch `main` / root → Save. Dopo un minuto è su
`https://TUOUTENTE.github.io/NOMEREPO/`.
(In alternativa: trascina la cartella su app.netlify.com/drop.)

## Installarla sul telefono del banchiere (a casa, con internet)
- **iPhone:** apri il link in Safari → Condividi → "Aggiungi alla schermata Home".
- **Android:** apri il link in Chrome → menu ⋮ → "Installa app" / "Aggiungi a schermata Home".
Aprila una volta dall'icona: da quel momento va anche in modalità aereo.

## Note
- I dati stanno solo su quel telefono (memoria del browser). Non cancellare i dati di Safari/Chrome a metà serata.
- Se modifichi i file, cambia `VERSION` in `sw.js` così il telefono scarica la versione nuova.

## Funzioni
- Ricarica con un tocco sulla fiche, importo libero con "Altro".
- "Restituisce": chi ha ricaricato e poi recupera può rendere al banco fino alle ricariche ancora aperte.
- Uscita anticipata con saldo immediato, ingresso a partita in corso, annulla dell'ultima operazione.
- A fine serata: controllo che le fiches corrispondano a quanto entrato in cassa, saldi e pagamenti minimi.

Font: Gloock e Courier Prime (SIL Open Font License), inclusi in `fonts/` per l'uso offline.
