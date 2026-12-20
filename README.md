# GameNook

Webapp per gestire la propria collezione di giochi da tavolo: filtra, scegli e traccia le serate di gioco, con informazioni da BoardGameGeek (BGG).

Pagina pubblicata su GitHub Pages: https://dexmilano.github.io/game-shelf/ (repository `game-shelf`).

## Funzioni principali

- Tre viste: **Card**, **Lista** e **Scaffale** (giochi allineati per ripiano, come su una libreria)
- Stati (mio, di un amico, prestato, desiderato, venduto) e flag (preferito, da vendere, collaborativo, serious game, home made)
- Dati BGG: voto con indicatore di affidabilità (numero di voti), complessità, durata, temi e famiglie, link a BGG
- Registro delle partite (data, giocatori, voto, durata, commento) e filtro dei giochi mai giocati
- Filtri combinabili, preset salvati, scelta di un gioco a caso tra quelli filtrati
- Esportazione e importazione CSV
- Accesso con Google e liste separate per utente
- Link di condivisione in sola lettura (pagina HTML con i giochi filtrati)
- Installabile come app (PWA) su iPhone, Android e PC, anche offline dopo il primo avvio

Guida completa: [GUIDA_UTENTE.md](GUIDA_UTENTE.md)

## Tecnologia

- Singolo file `index.html` (HTML, CSS e JavaScript), senza passaggi di build per l'app
- Tailwind CSS compilato e incorporato nel file (sorgenti: `input.css`, `tailwind.config.js`)
- Firebase (Authentication con Google e Firestore) caricato da CDN
- PWA: `manifest.webmanifest`, `sw.js` (service worker) e icone `icon*.png` / `icon.svg`

## Installazione come app

- **iPhone (Safari)**: Condividi → *Aggiungi alla schermata Home*
- **Android (Chrome)**: menu → *Installa app*
- **PC (Chrome/Edge)**: icona di installazione nella barra degli indirizzi

L'installazione funziona solo dall'indirizzo pubblicato (HTTPS), non aprendo il file dal disco.

## Configurazione di Firebase

Per usare la propria istanza servono: progetto Firebase con provider Google abilitato, dominio di pubblicazione tra i domini autorizzati, database Firestore e relative regole di sicurezza. I valori sono nella costante `firebaseConfig` in `index.html`. Dettagli nel capitolo 14 della guida. Il file delle regole (`firestore.rules`) non è nel repository.

## Aggiornare l'app

Ad ogni rilascio cambia la costante `VERSION` in `sw.js` per forzare l'aggiornamento della cache sui dispositivi. Dopo aver aggiunto nuove classi Tailwind va rigenerato il CSS incorporato.

## Licenza

Vedi [LICENSE](LICENSE).
