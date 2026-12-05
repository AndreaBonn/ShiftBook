[English](./user-guide.md) | **Italiano**

# Guida utente di ShiftBook

Come usare [ShiftBook](https://shiftbook-by-bonn.web.app), dal primo accesso all'export del mese. Ogni sezione si legge da sola: vai a quella che ti serve.

[Torna al README](../README.it.md)

## Indice

1. [Prima di iniziare](#1-prima-di-iniziare)
2. [Crea l'account e accedi](#2-crea-laccount-e-accedi)
3. [Orientarsi nell'app](#3-orientarsi-nellapp)
4. [Crea i tuoi lavori](#4-crea-i-tuoi-lavori)
5. [Imposta i tempi di spostamento](#5-imposta-i-tempi-di-spostamento)
6. [Aggiungi un turno](#6-aggiungi-un-turno)
7. [Conferma i turni passati](#7-conferma-i-turni-passati)
8. [Leggere il calendario](#8-leggere-il-calendario)
9. [Gli avvisi di conflitto](#9-gli-avvisi-di-conflitto)
10. [Il riepilogo del mese](#10-il-riepilogo-del-mese)
11. [Export: CSV e PDF](#11-export-csv-e-pdf)
12. [Profilo e impostazioni](#12-profilo-e-impostazioni)
13. [Uso offline e installazione](#13-uso-offline-e-installazione)
14. [I tuoi dati: export e cancellazione dell'account](#14-i-tuoi-dati-export-e-cancellazione-dellaccount)
15. [Problemi frequenti](#15-problemi-frequenti)

## 1. Prima di iniziare

ShiftBook ragiona con tre idee:

- un **lavoro** è dove lavori e come vieni pagato: nome, colore, luogo, tariffa;
- un **turno** è un blocco di tempo lavorato per un lavoro: inizio, fine, stato;
- un **luogo** è dove si svolge un lavoro. Fra due luoghi c'è un **tempo di spostamento**, che serve ad avvisarti quando due turni sono troppo vicini.

Ogni lavoro lo crei una volta sola, poi lo scegli ogni volta che aggiungi un turno. Ore e paga si calcolano dai turni.

## 2. Crea l'account e accedi

<img src="./assets/it/sign-in-phone.png" alt="Schermata di accesso" width="280">

1. Apri [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app). In alto puoi scegliere la lingua e passare dal tema chiaro a quello scuro.
2. Scegli come accedere:
   - **Continua con Google**: nessuna password da ricordare, l'account è pronto subito.
   - **Email e password**: apri la scheda **Crea un account**, inserisci la tua email e una password di almeno 6 caratteri, poi premi **Registrati**.
3. Con email e password, ShiftBook ti manda un link di verifica. Aprilo, torna nell'app e premi **Ho verificato**. Non è arrivato? Controlla la cartella spam o premi **Reinvia email**.
4. Hai dimenticato la password? Nella scheda **Accedi** premi **Password dimenticata?**, inserisci la tua email e premi **Invia il link**.

Al primo accesso un breve tutorial in 5 passi mostra le idee principali. Puoi saltarlo e rivederlo in seguito dal Profilo (**Rivedi il tutorial**).

## 3. Orientarsi nell'app

| Sezione | Cosa trovi |
|---|---|
| **Oggi** | I turni del giorno, con i pulsanti per aggiungerli e confermarli |
| **Calendario** | Le viste giorno, settimana e mese di tutti i turni |
| **Riepilogo** | Ore e paga del mese, e gli export |
| **Lavori** | I tuoi lavori, con luogo e paga |
| **Spostamenti** | I luoghi e i tempi per andare dall'uno all'altro |
| **Profilo** | Account, lingua, tema, impostazioni, i tuoi dati |

Sul computer tutte le sezioni stanno nella barra in alto. Sul telefono la barra è in basso: **Spostamenti** e **Profilo** stanno sotto **Altro**.

Finché non hai un lavoro e un turno, il riquadro **Inizia da qui** nella prima pagina ti guida nei due passi.

## 4. Crea i tuoi lavori

<img src="./assets/it/jobs-phone.png" alt="Pagina dei lavori" width="280">

1. Apri **Lavori** e premi **Nuovo lavoro** (oppure **Crea il primo lavoro**).
2. Compila **Il lavoro**:
   - **Nome**, per esempio "Clinica Rossi";
   - **Colore**, da una palette di 8 colori scelti per restare leggibili;
   - **Luogo**: scrivi il posto, poi sceglilo dall'elenco o premi **Crea «…»** per aggiungerne uno nuovo. I luoghi si riusano fra i lavori;
   - **Tempo da casa (min)**: compare quando il luogo non è casa tua. Sono i minuti che servono per arrivarci da casa; puoi cambiarli anche dopo in Spostamenti.
3. Compila **La paga**:
   - **Modello di paga**: **A ore**, **A prestazione** (un importo per ogni prestazione svolta nel turno) o **Turno fisso** (lo stesso importo qualunque sia la durata);
   - **Tariffa**, per esempio 25,50;
   - **Valuta**: euro o zloty polacchi;
   - **Tasse e contributi stimati (%)**: la parte del lordo che va in tasse, per esempio 22. Serve solo a stimare il netto.
4. Premi **Salva**. Dopo il primo lavoro, ShiftBook ti propone subito il pulsante **Aggiungi il primo turno**.

Per cambiare un lavoro premi **Modifica**. Un lavoro per cui non lavori più si può **archiviare**: sparisce dalle scelte per i nuovi turni ma resta nei mesi passati. I lavori archiviati sono in fondo alla pagina e si possono **ripristinare**.

## 5. Imposta i tempi di spostamento

<img src="./assets/it/travel-phone.png" alt="Pagina degli spostamenti" width="280">

Apri **Spostamenti** (sul telefono: **Altro**, poi **Spostamenti**).

- **Tempo di default fra due luoghi diversi**: vale per ogni coppia di luoghi senza un tempo proprio. Fra due turni nello stesso luogo il tempo è 0.
- **Nomi dei luoghi**: qui rinomini un luogo; la modifica si vede in tutti i lavori che lo usano.
- **Tempi tra luoghi**: un campo per ogni coppia di luoghi. Lascialo vuoto per usare il tempo di default, che è mostrato dentro il campo.

I luoghi nascono insieme ai lavori, quindi questa pagina si riempie man mano che aggiungi lavori.

## 6. Aggiungi un turno

<img src="./assets/it/shift-form-phone.png" alt="Modulo del turno" width="280">

Il modulo **Nuovo turno** si apre in più modi:

- premi **Nuovo turno** nella pagina Oggi o nel Calendario (sul telefono, nel Calendario, è il pulsante **+**);
- nella vista giorno o settimana del Calendario, tocca una fascia vuota: il modulo si apre a quell'ora;
- trascina sulle fasce per scegliere inizio e fine in un colpo solo. Sul telefono tieni premuto il dito un momento, poi trascina;
- sul computer, nel Calendario, premi il tasto **N**.

Nel modulo:

1. **Lavoro**: scegli il lavoro. Se non ne hai ancora, il modulo ti propone di crearne uno.
2. **Inizio** e **Fine**. Un turno di notte può finire il giorno dopo: il modulo mostra **Termina il giorno dopo**. Un turno dura al massimo 24 ore e conta nel giorno in cui inizia.
3. **Prestazioni**: solo per i lavori pagati a prestazione, il numero di prestazioni svolte.
4. **Stato**: compare quando modifichi un turno, e per un turno nuovo già finito (un turno nuovo nel futuro è sempre pianificato). **Svolto** conta nel riepilogo; **Non svolto** resta visibile ma non conta da nessuna parte.
5. **Nota**: testo libero, fino a 500 caratteri. Non inserire dati di pazienti o altri dati sanitari.
6. Sotto gli orari vedi la durata e il lordo previsto, per esempio "7 h 40 min · 180,00 € lordi".
7. Premi **Salva**.

Per cambiare o eliminare un turno, toccalo nel calendario o premi la matita accanto al turno nella pagina del giorno. **Elimina** chiede una conferma.

## 7. Conferma i turni passati

<img src="./assets/it/day-agenda-phone.png" alt="Agenda del giorno con un turno da confermare" width="280">

Un turno pianificato resta **pianificato** finché non dici a ShiftBook com'è andata. Passata l'ora di fine viene segnato **Da confermare**, con un punto interrogativo nel calendario.

Nella pagina del giorno il turno chiede **Confermi?**:

- **Sì**: il turno diventa **Svolto** e conta nel riepilogo;
- **No**: il turno diventa **Non svolto**. Resta visibile, barrato, e non conta;
- orari diversi? Premi la matita, correggi inizio e fine e salvalo come **Svolto**.

Il riepilogo elenca i turni ancora da confermare, così a fine mese non se ne perde nessuno.

## 8. Leggere il calendario

![Vista mese](./assets/it/calendar-month-desktop.png)

- **Giorno**, **Settimana** e **Mese** cambiano la vista. Sul telefono il calendario si apre sul giorno, sul computer sulla settimana. Sul telefono la settimana mostra tre giorni alla volta.
- Le frecce passano al periodo precedente o successivo, **Oggi** ti riporta al presente.
- Tocca il nome di un giorno per aprirne l'agenda. Nella vista mese, tocca un giorno per vederlo nella vista giorno.
- Ogni lavoro ha il suo colore. La **legenda** spiega i segni:

| Segno | Significato |
|---|---|
| Bordo tratteggiato | Turno pianificato |
| Bordo pieno | Turno svolto |
| Punto interrogativo | Da confermare |
| Testo barrato | Non svolto |
| Triangolo | Possibile conflitto con un altro turno o con lo spostamento |

Quando alcuni turni del periodo cadono fuori dalle ore visibili, una riga sopra il calendario li elenca (**Fuori vista**) con un link al primo.

## 9. Gli avvisi di conflitto

ShiftBook confronta ogni turno con gli altri e ti avvisa di due problemi:

- **Sovrapposizione**: due turni occupano lo stesso orario;
- **Spostamento insufficiente**: fra la fine di un turno e l'inizio del successivo c'è meno tempo di quello che serve per andare da un luogo all'altro.

L'avviso compare nel modulo mentre inserisci il turno, per esempio "Inizia 20 min dopo la fine di Telemedicina: ne servono 40 da Casa a Ospedale San Luca". È solo un avviso: premi **Salva comunque** se va bene così (un cambio turno, un'eccezione). Il turno resta poi marcato con un triangolo nel calendario.

I turni segnati **Non svolto** restano fuori dai controlli.

## 10. Il riepilogo del mese

![Riepilogo del mese](./assets/it/summary-desktop.png)

Apri **Riepilogo**. Le frecce cambiano mese, **Oggi** ti riporta a quello corrente.

Per ogni lavoro e in totale:

| Colonna | Cosa significa |
|---|---|
| Ore svolte | Ore dei turni segnati Svolto |
| Ancora da fare | Ore dei turni pianificati ancora da fare |
| Lordo | Paga attesa del mese, per i turni svolti e quelli ancora pianificati: ore × tariffa, prestazioni × tariffa o turni × importo, secondo il modello di paga |
| Netto stimato | Lordo meno la percentuale di tasse di ogni lavoro |

In alto, due riquadri mostrano il netto stimato e il lordo del mese. Con lavori in valute diverse, ogni valuta ha i suoi totali.

Se ci sono turni passati ancora da confermare, un avviso ti dice quanta paga è in sospeso: quegli importi non entrano nel lordo finché non li confermi. Premi **Conferma** accanto al turno, oppure aprilo per correggere gli orari.

Il netto è una stima: nel regime forfettario, per esempio, le imposte si calcolano sul reddito complessivo, non turno per turno.

## 11. Export: CSV e PDF

Dal **Riepilogo** del mese:

- **Scarica CSV**: una riga per turno con data, lavoro, inizio, fine, ore, prestazioni, lordo, netto stimato, valuta, luogo, stato e nota. Di default il file usa il formato dei fogli di calcolo in italiano (punto e virgola e virgola decimale). Se va a un programma impostato in inglese, apri prima **Opzioni del file CSV** e spunta **Formato internazionale (virgola e punto)**.
- **PDF / Stampa**: apre una pagina stampabile del mese. Scegli **Tutti i lavori** o un lavoro solo, premi **Stampa** e seleziona "Salva come PDF" nella finestra di stampa per avere un file da allegare alla fattura.

![Mese stampabile](./assets/it/print-desktop.png)

I turni passati ancora da confermare compaiono in entrambi i file marcati **Da confermare**, e non entrano nei totali.

## 12. Profilo e impostazioni

<img src="./assets/it/profile-phone.png" alt="Pagina del profilo" width="280">

In **Profilo** (sul telefono: **Altro**, poi **Profilo**):

- **Esci**;
- **Lingua**: Italiano, English o Polski. La scelta viene salvata nel tuo account;
- **Tema**: chiaro o scuro;
- **Valuta proposta per i lavori nuovi**: euro o zloty;
- **Inizio della settimana**: lunedì o domenica;
- **Rivedi il tutorial**: mostra di nuovo l'introduzione in 5 passi;
- **I tuoi dati** e **Zona pericolosa**: vedi la [sezione 14](#14-i-tuoi-dati-export-e-cancellazione-dellaccount);
- i link all'informativa privacy e ai termini del servizio.

## 13. Uso offline e installazione

**Offline.** ShiftBook tiene una copia dei tuoi dati sul dispositivo. Senza connessione puoi comunque aprire l'app e aggiungere o modificare turni: vengono segnati **In attesa di sincronizzazione** e partono appena torna la connessione, poi compaiono anche sugli altri dispositivi.

Se esci dall'account mentre alcune modifiche non sono ancora partite, ShiftBook ti avvisa: uscendo vengono cancellate dal dispositivo. Scegli **Resta connesso** e aspetta la connessione.

**Installare l'app sulla schermata Home.** ShiftBook è una web app: non c'è niente da scaricare dagli store.

- iPhone e iPad (Safari): premi il pulsante Condividi, poi **Aggiungi alla schermata Home**.
- Android (Chrome): apri il menu del browser e scegli **Installa app** o **Aggiungi a schermata Home**.
- Computer (Chrome o Edge): premi l'icona di installazione nella barra degli indirizzi.

Quando esce una nuova versione compare l'avviso **Nuova versione disponibile**: premi **Aggiorna** quando ti fa comodo, e l'app si ricarica.

## 14. I tuoi dati: export e cancellazione dell'account

**Export.** In **Profilo**, sotto **I tuoi dati**, premi **Esporta tutti i miei dati**: ottieni un file JSON con lavori, turni, luoghi, tempi di spostamento e impostazioni. Se sei offline il file contiene solo quello che è salvato sul dispositivo, e l'app te lo dice.

**Cancellare l'account.** In **Profilo**, sotto **Zona pericolosa**, premi **Elimina il mio account**:

1. Il passo 1 di 2 ti propone di scaricare prima una copia dei dati. Premi **Continua**.
2. Passo 2 di 2: scrivi **ELIMINA**, poi conferma che sei tu con la password o con l'accesso Google.
3. Premi **Elimina definitivamente** e tieni l'app aperta finché non ha finito.

La cancellazione rimuove l'account e tutti i suoi dati, sul server e sul dispositivo, e non si può annullare. Serve la connessione. Se si interrompe, riprende al prossimo accesso.

## 15. Problemi frequenti

| Cosa vedi | Cosa fare |
|---|---|
| "L'email non risulta ancora verificata" | Apri il link nell'email di verifica (controlla lo spam), poi premi **Ho verificato**. **Reinvia email** ne manda una nuova |
| "Il browser ha bloccato la finestra di Google" | Consenti i popup per il sito e riprova |
| "Questa email è già registrata con un altro metodo di accesso" | Accedi come la prima volta (Google oppure email e password) |
| "Il turno non è ancora finito" | Un turno si può segnare Svolto solo dopo l'ora di fine. Salvalo come pianificato, oppure correggi l'ora di fine |
| "Controlla gli orari: devono esistere in quel giorno" | L'orario cade nell'ora saltata dal cambio dell'ora, oppure il turno supera le 24 ore |
| "Non riesco a caricare…" con **Riprova** | Controlla la connessione e premi **Riprova** |
| "Salvataggio non riuscito" | Il server ha rifiutato la modifica. Quello che hai inserito resta: premi **Riprova** |
| "Per sicurezza esci, accedi di nuovo e riprova" | Alcune azioni, come cancellare l'account, richiedono un accesso recente |

Domande sui tuoi dati o sul servizio: andreabonacci95@protonmail.com.

---

[Torna al README](../README.it.md)
