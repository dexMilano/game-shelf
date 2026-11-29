# BoardGame Shelf – Guida utente

BoardGame Shelf è la tua collezione di giochi da tavolo online. Si usa da browser, su telefono e su PC, e i dati sono salvati su Firebase: quello che inserisci da un dispositivo lo ritrovi sugli altri.

---

## 1. Panoramica della schermata

### Intestazione
| Elemento | A cosa serve |
|---|---|
| **BoardGame Shelf (N)** | Titolo e numero totale di giochi in collezione. Su telefono in verticale compare come "BG Shelf". |
| **Pallino Firebase** | Stato del collegamento al database: giallo = connessione in corso, verde = attivo, rosso = offline (sotto compare un messaggio che spiega la causa). |
| **⛶ (schermo intero)** | Mette l'app a tutto schermo per avere più spazio. |
| **CSV** | Esporta o importa la collezione. |
| **Preset** | Gestisce i filtri salvati (su telefono è nella barra in basso). |
| **+ Nuovo** | Aggiunge un gioco (su telefono: "+ Aggiungi" nella barra in basso). |

### Barra in basso (solo telefono)
**Filtri**, **Preset**, il pulsante tondo con il dado (**gioco a caso**) e **+ Aggiungi**.

### Telefono in orizzontale
Lo schermo basso mostra più informazioni insieme: le card si dispongono con la copertina a sinistra e i dati a destra, e compare il pulsante **Filtri** accanto alla scelta della vista.

---

## 2. Le due viste: Card e Lista

Con i pulsanti **Card / Lista** sopra l'elenco cambi la visualizzazione. La scelta viene ricordata dal browser.

### Vista Card
- **Copertina** con in alto i badge (stato, lingua, icone dei flag) e la stella dei preferiti.
- Sopra il titolo compare la **famiglia/serie** (in verde).
- In basso a destra sulla copertina: il badge **Da vendere** (se attivo) e il **Ripiano**.
- **Riquadro info**: giocatori (con il numero ideale tra parentesi), durata, peso, voto BGG e, a destra, l'icona arancione **BGG** che apre la pagina del gioco su BoardGameGeek in una nuova scheda.
- In fondo: numero di partite, **Voto** (media dei voti delle tue partite), **+ Partita** e **Modifica**.
- Toccando la card si apre la scheda di modifica.

### Vista Lista
Una riga per gioco: miniatura, titolo con la **famiglia** accanto, badge, giocatori, durata, peso, **Voto BGG con icona BGG** accanto, ripiano, **Voto** (con tra parentesi il numero di partite), stella, **+ Partita** e matita per modificare. Il badge "Da vendere" non compare in lista.

---

## 3. Stati e flag di un gioco

### Stato (campo "Stato / Proprietario")
| Stato | Significato |
|---|---|
| **Mio** | Lo possiedi. |
| **Amico** | È di un amico: compare il campo "Nome Amico". |
| **Prestato** | L'hai prestato a qualcuno. Quando lo selezioni l'app ti ricorda di scrivere nelle **Note** a chi l'hai prestato e quando. |
| **Wishlist** | Da acquistare. |
| **Venduto** | Non lo hai più. |

### Flag (si possono combinare liberamente)
| Flag | Icona | Uso |
|---|---|---|
| **Preferito** | ★ | Stella nella card/lista o nella scheda. |
| **Da vendere** | – | Giochi che pensi di vendere. |
| **Collaborativo** | 👥 | Giochi cooperativi. |
| **Serious** | 💼 | Giochi utilizzabili come *serious game* in azienda. |
| **Home made** | 🖨️ | Giochi stampati o autoprodotti. |

Le icone 👥, 💼 e 🖨️ compaiono anche come badge nelle card, nella lista e nel box del gioco a caso.

---

## 4. Aggiungere e modificare un gioco

Premi **+ Nuovo** (o **+ Aggiungi**) per un gioco nuovo, oppure tocca un gioco esistente per modificarlo. I campi con l'asterisco (*) sono obbligatori.

| Campo | Note |
|---|---|
| **Titolo** * | Il nome del gioco. |
| **Stato / Proprietario** * | Vedi sezione 3. |
| **Ripiano (8 alto – 1 basso)** | Dove si trova il gioco nello scaffale. L'elenco è in ordine inverso: 8 in alto, 1 in basso, come sullo scaffale reale. |
| **Nome Amico** | Compare solo se lo stato è Amico. |
| **Giocatori Min / Max** * | Intervallo di giocatori. |
| **Ideale in** | Numero ideale di giocatori (es. `4` oppure `3-4`). Compare tra parentesi vicino ai giocatori. |
| **Durata (minuti)**, **Complessità (1-5)**, **Rating BGG** | Dati del gioco. |
| **Temi** e **Serie (Family)** | Separa più valori con la virgola. Il campo suggerisce i valori già usati. La **serie** compare sopra il titolo nelle card e accanto al titolo nella lista; entrambi servono per i filtri. |
| **Lingua** | ITA (predefinita) o ENG. |
| **N. voti BGG** | Numero di voti su BGG, vedi sezione 5. |
| **ID BGG** | Il numero del gioco su BGG (es. `266192`). Puoi anche incollare l'indirizzo completo della pagina BGG: l'app estrae da sola il numero. Appena c'è un ID valido compare **Apri ↗**, che apre la pagina in una nuova scheda. |
| **URL Immagine Copertina** | Il link a un'immagine (di solito quella di BGG). L'immagine non viene caricata sul database: si salva solo il link. |
| **Posizione in card** | Centro, Alto o Basso: decide quale parte dell'immagine si vede nella vista card. Si imposta gioco per gioco. |
| **Flag** | Da vendere, Collaborativo, Serious, Home made. |
| **Partite** | Visibile se il gioco ha partite: numero e voto medio, con il link **Vedi / modifica partite** (sezione 6). |
| **Note personali** | Testo libero. |

La stella accanto al titolo della scheda segna il gioco come preferito. **Rimuovi** elimina il gioco con una conferma in due passaggi: il primo tocco chiede "Confermi? Clicca di nuovo", il secondo elimina (se non confermi entro pochi secondi il pulsante torna normale).

---

## 5. Voto BGG e affidabilità

Accanto al voto BGG compare, se hai inserito il **numero di voti**, un **riquadro con bordo sempre più spesso**: più voti ha il gioco su BGG, più il voto è affidabile.

| Numero di voti | Bordo | Affidabilità |
|---|---|---|
| meno di 250 | sottilissimo | molto bassa |
| 250 – 1000 | sottile | bassa |
| 1000 – 5000 | medio | media |
| 5000 – 10000 | spesso | alta |
| oltre 10000 | molto spesso | molto alta |

Passando il mouse sul riquadro vedi il numero esatto di voti e il livello. Se il numero di voti manca, il voto compare senza riquadro.

---

## 6. Registrare e gestire le partite

### Registrare una partita
Dalla card o dalla lista premi **+ Partita**.

| Campo | Note |
|---|---|
| **Data** * | Selettore di calendario; di default è **oggi**. Cliccando sul campo si apre il calendario. |
| **Quanti eravate al tavolo?** * | Scrivi il numero oppure usa i pulsanti **+1 … +6**, che si **sommano** (per 8 giocatori: +6 poi +2). **C** azzera. |
| **Piacevolezza (1–10)** * | Il voto alla partita; sono ammessi anche i mezzi punti (es. 7.5). |
| **Durata partita (minuti)** | Facoltativa. |
| **Commento** | Facoltativo: come è andata, chi ha vinto, regole della casa… |

La **media dei voti** delle partite diventa il **Voto** del gioco in card e lista, e si può usare per ordinare.

### Vedere, modificare o eliminare le partite
Nella scheda del gioco, sotto i flag, trovi **Partite: N | Voto: x/10** e il link **Vedi / modifica partite ›**. Si apre l'elenco, dalla più recente, con data, giocatori, voto, durata e commento.
- **Modifica**: riapre la scheda partita già compilata.
- **Elimina**: primo tocco = "Confermi?", secondo tocco = eliminata.
- **+ Partita**: aggiunge una nuova partita dallo stesso elenco.

---

## 7. Filtri

Sono nel pannello a sinistra (PC) o si aprono con **Filtri** (telefono). Il contatore "Giochi trovati" mostra quanti giochi corrispondono. **Reset** azzera tutto. Su telefono premi **Mostra risultati** per chiudere il pannello.

| Filtro | Cosa fa |
|---|---|
| **Cerca titolo** | Cerca mentre scrivi. |
| **Mostra solo** | Pulsanti on/off: **★ Preferiti**, **Da vendere**, **👥 Collaborativi**, **💼 Serious game**, **🎯 Da giocare**, **🖨️ Home made**. Se non ne attivi nessuno vedi tutti i giochi. |
| **Proprietà** | Tutti, Solo miei, Amico, Prestati, Wishlist, Venduti. |
| **Giocatori al tavolo** | Mostra i giochi adatti a quel numero. |
| **Durata max** | Cursore: sposta a destra per togliere il limite. |
| **Complessità BGG** | Leggero (1.0–2.0), Medio (2.1–3.2), Cinghiale (3.3–5.0). |
| **Tema** e **Serie** | Elenchi creati dai dati dei tuoi giochi. |
| **Ordina per** | Voto ufficiale BGG (predefinito), media voto del tuo gruppo, partite giocate, più leggero, più complesso, più breve, titolo A-Z. |

**🎯 Da giocare** mostra i giochi che **non hanno nessuna partita registrata**: ideale per scegliere cosa provare.

---

## 8. Preset dei filtri

Un preset è un insieme di filtri salvato con un nome (es. "Serata 4 persone", "Filler veloce"). Viene salvato su Firebase, quindi lo ritrovi su ogni dispositivo.

- **Salvare**: imposta i filtri, premi **Salva Filtri Correnti** (o **Preset**), scrivi il nome e conferma.
- **Applicare**: scegli il preset dal menu nel pannello filtri oppure premi **Applica** nella finestra Preset.
- **Eliminare**: la **×** accanto al preset.

Il preset memorizza giocatori, durata, complessità, proprietà, i flag attivi (preferiti, da vendere, collaborativo, serious, da giocare, home made), tema, serie e ordinamento.

---

## 9. Gioco a caso

Il pulsante **Pesca un Gioco a Caso** (o il dado nella barra in basso) sceglie un gioco **tra quelli del filtro corrente**: sei tu a decidere i filtri giusti (per esempio "Solo miei" e 4 giocatori). Con "Tutti i giochi" possono uscire anche giochi di amici, in wishlist o venduti.

La finestra **"Potremmo giocare a..."** mostra: titolo con la stella se è preferito, copertina, badge, famiglia, temi, giocatori, durata, peso, voto BGG, ripiano e il link **BGG**.

- **Rilancia**: estrae un altro gioco (evita il precedente se ce ne sono altri).
- **Apri scheda**: apre la scheda di modifica del gioco estratto.
- **Chiudi**.

---

## 10. Esportare e importare in CSV

Dal pulsante **CSV** scarichi tutta la collezione (indipendentemente dai filtri) o importi un file. Il file si apre con Excel o con un foglio di calcolo.

### Formato
Separatore **virgola** `,`; i testi sono sempre tra virgolette `"`; i numeri sono senza virgolette e con il **punto** decimale. In importazione sono accettati anche i file con `;` e con tabulazione.

### Colonne
`titolo, proprieta, nome_amico, lingua, da_vendere, collaborativo, serious_game, home_made, id_bgg, voti_bgg, giocatori_min, giocatori_max, ideale, ripiano, durata_min, complessita, rating_bgg, temi, serie, url_immagine, posizione_immagine, note, preferito, partite`

| Colonna | Valori |
|---|---|
| `proprieta` | mio, amico, prestato, wishlist, venduto |
| `lingua` | ITA, ENG |
| `da_vendere`, `collaborativo`, `serious_game`, `home_made`, `preferito` | si / no |
| `temi`, `serie` | più valori separati da `|` |
| `posizione_immagine` | alto, centro, basso |
| `partite` | elenco separato da `;`, ogni partita nel formato `data:giocatori:voto:commento:durata` (il commento è codificato, per esempio gli spazi diventano `%20`; commento e durata sono facoltativi) |

### Importare
1. Premi **CSV → scegli il file**. Serve almeno la colonna `titolo`.
2. L'app mostra un'anteprima: giochi nuovi, già presenti (stesso titolo), righe scartate.
3. Se ci sono giochi già presenti scegli **Salta** (non toccarli) oppure **Aggiorna con i dati del file**.
4. Premi **Importa**.

Consigli: il modo più semplice è partire da un **export** o dal **modello vuoto** (link nella finestra CSV). Le colonne facoltative vengono scritte solo se presenti nel file, quindi un file più corto non cancella i dati che già hai.

---

## 11. Alcune note utili

- **Immagini**: sono solo link. Il browser le conserva nella sua cache, ma se il sito che le ospita cambia o toglie un'immagine, questa sparisce. L'app non le carica su Firebase.
- **Importazione automatica da BGG**: è stata nascosta. Si usa invece il campo ID BGG per il collegamento alla pagina.
- **Liste separate**: ogni utente accede con il proprio account Google e vede solo la propria collezione (sezione 12).
- **Notifiche**: i messaggi (salvato, errore, ecc.) compaiono in alto per qualche secondo.
- **Versione vecchia sul telefono?** Ricarica la pagina forzando la cache oppure aprila in una scheda anonima.
- **Firebase offline**: se il pallino è rosso, leggi il messaggio sotto l'intestazione. Spiega la causa probabile, come regole di sicurezza scadute, database non trovato o rete bloccata.

---

## 12. Accesso e liste personali

All'apertura l'app chiede di **accedere con Google**. Ogni utente ha la sua collezione, i suoi preset e i suoi link condivisi: nessuno vede i dati degli altri.

- **Account**: tocca il cerchio con la tua foto (o l'iniziale) nell'intestazione. Trovi nome ed email, **Importa dati dal vecchio archivio** ed **Esci**.
- **Primo accesso**: se nel vecchio archivio condiviso (prima del login) ci sono giochi e preset, l'app propone di **copiarli nel tuo account**. L'operazione si può ripetere dal menu Account e non duplica nulla.
- **Sessione**: il browser ricorda l'accesso; con **Esci** torni alla schermata di login.

---

## 13. Condividere la lista in sola lettura

Il pulsante **Condividi** (accanto a Card/Lista) crea un link a una **pagina web statica** con la lista **che stai vedendo in quel momento**, cioè con i filtri e l'ordinamento attivi.

1. Imposta i filtri (per esempio "Solo miei" e "Collaborativi").
2. Premi **Condividi**, scrivi il titolo della pagina e premi **Genera link**.
3. **Copia link** e invialo a chi vuoi.

Chi apre il link vede la lista (con cerca per titolo e scelta Card/Lista) senza dover accedere, ma **non può modificare nulla**. Nella pagina **non** compaiono le tue note, i nomi degli amici e i commenti delle partite.

- La pagina è una **fotografia**: non cambia quando modifichi i giochi. Per aggiornarla premi **Aggiorna con la vista attuale** vicino al link: il link resta lo stesso.
- **Revoca** (in due passaggi) elimina il link: la pagina smette di funzionare.
- Chiunque abbia il link può vederla, quindi condividilo solo con persone di cui ti fidi.

---

## 14. Configurazione di Firebase (una tantum, per chi gestisce il progetto)

1. **Authentication → Sign-in method**: abilita **Google**.
2. **Authentication → Settings → Authorized domains**: aggiungi `dexmilano.github.io` (o il dominio dove pubblichi l'app).
3. **Firestore Database**: seleziona il database `game-shelf`, apri **Rules** e incolla il contenuto del file `firestore.rules` (tenuto solo in locale, non nel repository), sostituendo `LA_TUA_EMAIL@gmail.com` con la tua email Google. Premi **Publish**.
4. Apri l'app, accedi con Google e conferma la copia dei dati dal vecchio archivio.
5. A copia fatta puoi togliere dal file delle regole le sezioni `games` e `presets` del vecchio archivio.
