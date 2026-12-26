# GameNook – Guida utente

GameNook è la tua collezione di giochi da tavolo online. Si usa da browser, su telefono e su PC, e i dati sono salvati su Firebase: quello che inserisci da un dispositivo lo ritrovi sugli altri.

---

## 1. Panoramica della schermata

### Intestazione
| Elemento | A cosa serve |
|---|---|
| **Cerchio account** | A sinistra dell'icona dell'app: foto (o iniziale) dell'utente, apre il menu Account. |
| **GameNook (N)** | Titolo e numero totale di giochi in collezione.  |
| **Pallino Firebase** | Stato del collegamento al database: giallo = connessione in corso, verde = attivo, rosso = offline (sotto compare un messaggio che spiega la causa). |
| **⛶ (schermo intero)** | Mette l'app a tutto schermo. Su iPhone Safari non lo permette: installa l'app come descritto nel capitolo 15. |
| **+ Nuovo** | Aggiunge un gioco (su telefono: "+ Aggiungi" nella barra in basso). |

### Telefono: pulsanti principali
In alto, accanto al nome, c'è il pulsante verde **+** per aggiungere un gioco. In basso a destra c'è il pulsante flottante con l'icona dell'app: **pesca un gioco a caso** tra quelli filtrati. I filtri si aprono toccando **▼ filtrati (N)** nella barra dei risultati.

### Barra dei risultati
Resta fissa in alto mentre scorri la lista. Mostra **Giochi filtrati (numero)** con l'icona filtro (toccala per aprire i filtri), l'icona **Ordina** (⇅: voto BGG, voto mio, più giocato, più leggero, più complesso, più breve, titolo A-Z; la scelta viene ricordata), il pulsante **Condividi** (icona) e le tre viste **Card / Lista / Scaffale** (icone).

### CSV
L'esportazione/importazione CSV è nel menu **Account** (cerchio in alto a sinistra) → **Esporta / Importa CSV**.

### Telefono in orizzontale
Lo schermo basso mostra più informazioni insieme: le card si dispongono con la copertina a sinistra e i dati a destra, e compare il pulsante **Filtri** accanto alla scelta della vista.

---

## 2. Le tre viste: Card, Lista e Scaffale

Con i pulsanti **Card / Lista / Scaffale** sopra l'elenco cambi la visualizzazione. La scelta viene ricordata dal browser. Il titolo della finestra del browser è "GameNook - ...".

### Vista Scaffale
Mostra i giochi **filtrati** come su una libreria: una riga per ogni **ripiano**, nell'ordine che hai scelto (dall'alto verso il basso). Ogni gioco è un "dorso" stretto con il **titolo in verticale**, la stella dei preferiti, il voto BGG con link a BGG, il numero di giocatori e la durata. Se un ripiano contiene molti giochi, la riga **scorre orizzontalmente**. Toccando un dorso si apre la solita scheda di modifica. I giochi **senza ripiano** finiscono in fondo, nello spazio **Altrove** (sfondo viola tratteggiato), che compare solo se ce ne sono.

### Il mio scaffale (ripiani personali)
Ogni utente ha il suo scaffale. Da **Account → Gestisci scaffale**, dal pulsante **Gestisci scaffale** in cima alla vista Scaffale o dal link **gestisci** accanto al ripiano nella scheda del gioco puoi:
- **rinominare** i ripiani (es. "Alto - famiglia");
- **riordinarli** con le frecce ▲▼ (il primo è in alto);
- **aggiungerne** fino a un massimo di **10**;
- **eliminarli**: i giochi del ripiano eliminato non si perdono, finiscono in "Altrove".

Al primo accesso di un nuovo utente la finestra si apre da sola con 2 ripiani già pronti ("Ripiano 1" e "Ripiano 2"). Chi usava già i ripiani 1–8 li ritrova identici (nomi "Ripiano 1" … "Ripiano 8"). Per togliere il ripiano a un singolo gioco scegli **Non indicato** nella sua scheda.

---

## 3. Stati e flag di un gioco

### Stato (campo "Stato / Proprietario")
| Stato | Significato |
|---|---|
| **Mio** | Lo possiedi. |
| **Amico** | È di un amico: devi indicare il nome (obbligatorio); in lista e card compare solo il nome. |
| **Prestato** | L'hai prestato a qualcuno. Devi indicare a chi (obbligatorio): compare come "Prestato: nome". |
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
| **Ripiano** | Dove si trova il gioco nello scaffale. L'elenco mostra i **tuoi ripiani** (dall'alto verso il basso); "Non indicato" lo manda in "Altrove". Il link **gestisci** apre la finestra "Il mio scaffale". |
| **Nome Amico / Prestato a** | Compare se lo stato è Amico o Prestato ed è obbligatorio. |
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

**Cerca per titolo**: il campo di ricerca è sempre in homepage, nella barra sotto le icone delle viste (Card, Lista, Scaffale). La lista si restringe mentre scrivi; la **×** accanto lo svuota. Non fa parte delle viste salvate.

Gli altri filtri sono nel pannello a sinistra (PC) o si aprono toccando **filtrati (N)** (telefono); in alto ci sono **Reset**, **Filtra** e la **×** per chiudere. Il contatore "Giochi trovati" mostra quanti giochi corrispondono. **Reset** azzera tutto. Su telefono premi **Mostra risultati** per chiudere il pannello.

| Filtro | Cosa fa |
|---|---|
| **Mostra solo** | Pulsanti on/off: **★ Preferiti**, **Da vendere**, **👥 Collaborativi**, **💼 Serious game**, **🎯 Da giocare**, **🖨️ Home made**. Se non ne attivi nessuno vedi tutti i giochi. |
| **Proprietà** | Tutti, Solo miei, Amico, Prestati, Wishlist, Venduti. |
| **Giocatori al tavolo** | Mostra i giochi adatti a quel numero. |
| **Durata max** | Cursore: sposta a destra per togliere il limite. |
| **Complessità BGG** | Leggero (1.0–2.0), Medio (2.1–3.2), Complesso (3.3–5.0). Il pulsante **≤** a sinistra del menu estende il filtro anche ai livelli inferiori (es. Medio con ≤ acceso = fino a 3.2). |
| **Tema** e **Serie** | Elenchi creati dai dati dei tuoi giochi. |

**🎯 Da giocare** mostra i giochi che **non hanno nessuna partita registrata**: ideale per scegliere cosa provare.

---

## 8. Viste dei filtri

Una vista è un insieme di filtri salvato con un nome (es. "Serata 4 persone", "Filler veloce"). Viene salvato su Firebase, quindi lo ritrovi su ogni dispositivo.

- **Salvare**: imposta i filtri, premi **Salva filtri in Vista** (sotto la scelta delle viste nel pannello Filtri), scrivi il nome e conferma. La nuova vista resta selezionata.
- **Applicare**: scegli la vista dal menu nel pannello filtri (resta mostrato come selezionato finché non premi **Reset** o ne scegli un altro) oppure premi **Applica** nella finestra delle viste (**Applica** imposta i filtri della vista, come la scelta dal menu).
- **Sovrascrivere**: dopo aver modificato i filtri di una vista, premi l'icona 💾 accanto alla vista nella finestra delle viste.
- **Rinominare**: nella finestra delle viste tocca la matita ✎, scrivi il nuovo nome e premi **Salva**.
- **Eliminare**: il cestino 🗑 accanto alla vista.

La vista memorizza giocatori, durata, complessità, proprietà, i flag attivi (preferiti, da vendere, collaborativo, serious, da giocare, home made), tema, serie e l'opzione "livelli inferiori". L'ordinamento non fa parte dele viste.

---

## 9. Gioco a caso

Il pulsante **dado** (nella barra dei risultati su PC, flottante in basso su telefono) sceglie un gioco **tra quelli del filtro corrente**: sei tu a decidere i filtri giusti (per esempio "Solo miei" e 4 giocatori). Con "Tutti i giochi" possono uscire anche giochi di amici, in wishlist o venduti.

La finestra **"Potremmo giocare a..."** mostra: titolo con la stella se è preferito, copertina, badge, famiglia, temi, giocatori, durata, peso, voto BGG, ripiano e il link **BGG**.

- **Rilancia**: estrae un altro gioco (evita il precedente se ce ne sono altri).
- **Apri scheda**: apre la scheda di modifica del gioco estratto.
- **Chiudi**.

---

## 10. Esportare e importare in CSV

Da **Account → Esporta / Importa CSV** scarichi tutta la collezione (indipendentemente dai filtri) o importi un file. Il file si apre con Excel o con un foglio di calcolo.

### Formato
Separatore **virgola** `,`; i testi sono sempre tra virgolette `"`; i numeri sono senza virgolette e con il **punto** decimale. In importazione sono accettati anche i file con `;` e con tabulazione.

### Colonne
`titolo, proprieta, nome_amico, lingua, da_vendere, collaborativo, serious_game, home_made, id_bgg, voti_bgg, giocatori_min, giocatori_max, ideale, ripiano, durata_min, complessita, rating_bgg, temi, serie, url_immagine, posizione_immagine, note, preferito, partite`

Nella colonna `ripiano` il file contiene il **nome del ripiano**; in importazione vale il nome (anche in minuscolo) oppure, per i vecchi file, il numero. Un ripiano non riconosciuto lascia il gioco senza ripiano.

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

All'apertura l'app chiede di **accedere con Google**. Ogni utente ha la sua collezione, le sue viste e i suoi link condivisi: nessuno vede i dati degli altri.

- **Account**: tocca il cerchio con la tua foto (o l'iniziale) nell'intestazione. Trovi nome ed email ed **Esci**.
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
4. Apri l'app e accedi con Google.

---

## 15. Installare l'app su iPhone, Android e PC (senza aprire il browser)

GameNook si può installare come una vera app: compare l'icona sulla schermata Home, si apre **a tutto schermo senza barra del browser** e si avvia anche **senza rete** (i dati già caricati restano disponibili; le modifiche fatte offline vengono sincronizzate al ritorno della connessione).

- **iPhone / iPad (Safari)**: apri l'indirizzo dell'app, tocca **Condividi** (quadrato con la freccia), poi **Aggiungi alla schermata Home** e **Aggiungi**. Da quel momento apri GameNook dall'icona.
- **Android (Chrome)**: menu ⋮ → **Installa app** (o **Aggiungi a schermata Home**).
- **PC (Chrome/Edge)**: icona di installazione nella barra degli indirizzi, oppure menu → **Installa GameNook**.

Note:
- Serve aprire l'app online **almeno una volta** dopo l'installazione perché venga salvata sul dispositivo.
- Gli aggiornamenti dell'app arrivano da soli alla prima apertura con rete.
- Il primo accesso con Google richiede la connessione; poi la sessione viene ricordata.
- Le pagine condivise in sola lettura e il recupero di dati da BGG richiedono sempre la rete.
