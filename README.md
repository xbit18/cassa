# Il Banco – cassa per le serate a carte

App per segnare ricariche e calcolare chi paga chi. Funziona offline dopo la prima apertura.

Pagina di presentazione da condividere: `info/` (online su `https://xbit18.github.io/cassa/info/`).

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
- All'inizio si imposta quanto vale una fiche, con quante si parte e quante ne dà una ricarica.
- Interruttore **Fiches / €** in alto: i conti si vedono in fiches o in euro, e si può cambiare in qualsiasi momento.
- Ricarica con un tocco sulla fiche, con il suono di un registratore di cassa. Con "⋯ Altro": ricarica di un altro importo, restituzione (fino alle ricariche ancora aperte) e uscita dal tavolo.
- Uscita anticipata con saldo immediato, ingresso a partita in corso, "Correggi" per togliere l'ultima operazione.
- A fine serata si scrive quante fiches ha ciascuno: l'app controlla che i conti tornino e dice chi paga chi, in euro.

Font: Gloock e Courier Prime (SIL Open Font License), inclusi in `fonts/` per l'uso offline.
