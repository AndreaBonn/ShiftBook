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
15. [Cosa ShiftBook non fa](#15-cosa-shiftbook-non-fa)
16. [Problemi frequenti](#16-problemi-frequenti)

## 1. Prima di iniziare

ShiftBook ragiona con tre idee:

- un **lavoro** è dove lavori e come vieni pagato: nome, colore, luogo, tariffa;
- un **turno** è un blocco di tempo lavorato per un lavoro: inizio, fine, stato;
- un **luogo** è dove si svolge un lavoro. Fra due luoghi c'è un **tempo di spostamento**, che serve ad avvisarti quando due turni consecutivi sono troppo vicini. **Casa** è un luogo come gli altri: nasce quando, in un lavoro, compili **Tempo da casa (min)**.

Ogni lavoro lo crei una volta sola, poi lo scegli ogni volta che aggiungi un turno. Ore e paga si calcolano dai turni.

Un turno nasce **pianificato**. Passata l'ora di fine lo confermi come **Svolto** o **Non svolto** ([sezione 7](#7-conferma-i-turni-passati)). Il **lordo** è la paga prima di tasse e contributi: nel riepilogo comprende i turni svolti e quelli pianificati non ancora finiti ([sezione 10](#10-il-riepilogo-del-mese)).

## 2. Crea l'account e accedi

<img src="./assets/it/sign-in-phone.png" alt="Schermata di accesso" width="280">

1. Apri [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app). In alto puoi scegliere la lingua e passare dal tema chiaro a quello scuro. La lingua scelta qui vale per quel dispositivo; dopo l'accesso vince quella salvata nel tuo account ([sezione 12](#12-profilo-e-impostazioni)).
2. Scegli come accedere:
   - **Continua con Google**: nessuna password da ricordare, l'account è pronto subito. L'app non permette di aggiungere in seguito una password a un account creato con Google.
   - **Email e password**: apri la scheda **Crea un account**, inserisci la tua email e una password di almeno 6 caratteri, poi premi **Registrati**.
3. Con email e password, ShiftBook ti manda un link di verifica. Aprilo, torna nell'app e premi **Ho verificato**. Non è arrivato? Controlla la cartella spam o premi **Reinvia email**. Finché non verifichi l'email ShiftBook non salva lavori né turni.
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

Finché non hai un lavoro e un turno, il riquadro **Inizia da qui** nella pagina **Oggi** ti guida nei due passi.

## 4. Crea i tuoi lavori

<img src="./assets/it/jobs-phone.png" alt="Pagina dei lavori" width="280">

1. Apri **Lavori** e premi **Nuovo lavoro** (oppure **Crea il primo lavoro**).
2. Compila **Il lavoro**:
   - **Nome**, per esempio "Clinica Rossi";
   - **Colore**, da una palette di 8 colori scelti per restare leggibili;
   - **Luogo**: scrivi il posto, poi sceglilo dall'elenco o premi **Crea «…»** per aggiungerne uno nuovo. I luoghi si riusano fra i lavori;
   - **Tempo da casa (min)**: compare quando il luogo non è casa tua. Sono i minuti che servono per arrivarci da casa; puoi cambiarli anche dopo in Spostamenti. Compilandolo, ShiftBook crea il luogo **Casa**, che poi trovi in Spostamenti come gli altri. Conta solo quando un turno si svolge a Casa, per l'avviso fra quel turno e quello prima o dopo; non genera rimborsi né compensi ([sezione 5](#5-imposta-i-tempi-di-spostamento)). Per un lavoro che fai da casa, per esempio in telemedicina, scrivi **Casa** nel campo **Luogo**: il tempo da casa non viene chiesto.
3. Compila **La paga**:
   - **Modello di paga**:
     - **A ore**: la tariffa è quella di un'ora e ogni minuto del turno è pagato in proporzione;
     - **A prestazione**: la paga è la tariffa per il numero di prestazioni che indichi nel turno (campo **Prestazioni**). La durata non conta;
     - **Turno fisso**: lo stesso importo qualunque sia la durata;

     Sei pagato a lavoro e non a tempo (una traduzione, una consegna, una visita)? Usa **A prestazione** se in un turno ci stanno più lavori, **Turno fisso** se ogni turno è un lavoro. Un turno ha sempre un inizio e una fine: indica il tempo che ci hai messo davvero, così anche gli avvisi di conflitto restano utili;
     - **Da dipendente (stipendio)**: per chi ha un contratto da dipendente, vedi [Il modello da dipendente](#il-modello-da-dipendente);
   - **Tariffa**, per esempio 25,50;
   - **Valuta**: euro o zloty polacchi;
   - **Tasse e contributi stimati (%)**: la parte del lordo che va in tasse, per esempio 22. Serve solo a stimare il netto;
   - facoltativa, la sezione richiudibile **Tariffe di notte, weekend e festivi**: vedi [sotto](#tariffe-di-notte-weekend-e-festivi).
4. Premi **Salva**. Dopo il primo lavoro, ShiftBook ti propone subito il pulsante **Aggiungi il primo turno**.

Per cambiare un lavoro premi **Modifica**. Un lavoro per cui non lavori più si può **archiviare**: sparisce dalle scelte per i nuovi turni ma resta nei mesi passati. I lavori archiviati sono in fondo alla pagina e si possono **ripristinare**.

### Tariffe di notte, weekend e festivi

Se certe ore sono pagate di più, nel modulo del lavoro apri la sezione richiudibile **Tariffe di notte, weekend e festivi**. Sotto il titolo c'è la regola: «Vuoto = tariffa base. Dove una tariffa è indicata, sostituisce quella base in quelle ore.»

- **Notte**, **Weekend** e **Festivi** sono tre campi, ciascuno nell'unità del modello di paga: all'ora, a prestazione o a turno. Lascia vuoti quelli che non ti servono.
- **Notte dalle** e **Notte fino alle** dicono quando comincia e finisce la notte. Di partenza sono le 22:00 e le 06:00.
- Il weekend è il sabato e la domenica.
- **Paese dei festivi** (Italia o Polonia) decide quali giorni contano come festivi. Di partenza è Polonia se la valuta è lo zloty, altrimenti Italia.
- La tariffa di una fascia **sostituisce** quella base, non si somma. Se per la stessa ora valgono più fasce (per esempio notte e festivo), vince la più alta.

Come si applica dipende dal modello di paga:

- **A ore**: ogni minuto è pagato alla tariffa della sua fascia. Con base 20 all'ora, notte 28 e un turno dalle 20:00 alle 02:00 (senza tariffe weekend e festivi), la paga è 2 ore × 20 + 4 ore × 28 = 152.
- **A prestazione** e **Turno fisso**: tutta la paga del turno usa la fascia in cui cade l'inizio del turno. Con la notte dalle 22:00, un turno fisso che inizia alle 21:59 è pagato a tariffa base e uno che inizia alle 22:00 a tariffa notte, qualunque sia la durata.

Il campo **Festivo** del turno è spiegato nella [sezione 6](#6-aggiungi-un-turno).

### Il modello da dipendente

Con **Da dipendente (stipendio)** la paga non dipende dai singoli turni.

- I turni normali non aggiungono paga: mostrano «nello stipendio».
- Nel lavoro indichi lo stipendio mensile (**Stipendio lordo mensile**; se conosci già la cifra che ti arriva, spunta **Gli importi che inserisco sono netti**) e la tariffa **Straordinario, all'ora**.
- Per un turno extra spunta **Straordinario** nel modulo del turno: quel turno è pagato a parte alla tariffa dello straordinario del lavoro, e il modulo mostra «Pagato a parte» con la tariffa all'ora.
- Le tariffe di notte, weekend e festivi valgono solo per gli straordinari.
- Nel riepilogo gli straordinari hanno una riga a parte, «Nome del lavoro · Straordinari». Nel CSV la colonna Tipo dice «straordinario».
- Il modello di un lavoro da dipendente non si cambia: per cambiarlo crea un nuovo lavoro.

## 5. Imposta i tempi di spostamento

<img src="./assets/it/travel-phone.png" alt="Pagina degli spostamenti" width="280">

Apri **Spostamenti** (sul telefono: **Altro**, poi **Spostamenti**).

- **Tempo di default fra due luoghi diversi**: vale per ogni coppia di luoghi senza un tempo proprio. Fra due turni nello stesso luogo il tempo è 0.
- **Nomi dei luoghi**: qui rinomini un luogo; la modifica si vede in tutti i lavori che lo usano.
- **Tempi tra luoghi**: un campo per ogni coppia di luoghi. Lascialo vuoto per usare il tempo di default, che è mostrato dentro il campo.

I luoghi nascono insieme ai lavori, quindi questa pagina si riempie man mano che aggiungi lavori. **Casa** compare fra i luoghi se in un lavoro hai compilato **Tempo da casa (min)**.

Questi tempi servono solo agli avvisi di conflitto fra due turni consecutivi ([sezione 9](#9-gli-avvisi-di-conflitto)). Non c'è un controllo fra casa e il primo turno della giornata, e non generano rimborsi né compensi per le trasferte.

## 6. Aggiungi un turno

<img src="./assets/it/shift-form-phone.png" alt="Modulo del turno" width="280">

Il modulo **Nuovo turno** si apre in più modi:

- premi **Nuovo turno** nella pagina Oggi o nel Calendario (sul telefono, nel Calendario, è il pulsante **+**);
- nella vista giorno o settimana del Calendario, tocca una fascia vuota: il modulo si apre a quell'ora;
- trascina sulle fasce per scegliere inizio e fine in un colpo solo. Sul telefono tieni premuto il dito un momento, poi trascina;
- sul computer, nel Calendario, premi il tasto **N**.

Nel modulo:

1. **Lavoro**: scegli il lavoro. Se non ne hai ancora, il modulo ti propone di crearne uno.
2. **Inizio** e **Fine**. Un turno di notte può finire il giorno dopo: il modulo mostra **Termina il giorno dopo**. Un turno dura al massimo 24 ore e conta nel giorno e nel mese in cui inizia: un turno a cavallo di mezzanotte, anche a fine mese, va tutto nel mese d'inizio, sia nel riepilogo sia nel CSV.
3. **Prestazioni**: solo per i lavori pagati a prestazione, il numero di prestazioni svolte, un numero intero da 0 a 1000. La paga è la tariffa per questo numero; la durata non conta.
4. **Festivo**: compare solo se il lavoro ha una tariffa Festivi ([Tariffe di notte, weekend e festivi](#tariffe-di-notte-weekend-e-festivi)). Lascia **Automatico**: segue il calendario del paese dei festivi, e tra parentesi vedi cosa ha deciso per quel giorno (**Automatico (sì)** = è festivo). Scegli **Sempre festivo** o **Mai festivo** solo per correggerlo. La scelta, anche **Sempre festivo**, vale solo per il giorno in cui il turno inizia: in un turno che supera la mezzanotte, le ore dopo mezzanotte seguono il calendario del giorno dopo. Esempio: un turno al bar dalle 20:00 del 31 dicembre alle 03:00 del 1° gennaio ha la tariffa festiva da mezzanotte, perché il 1° gennaio è festivo.
5. **Straordinario**: solo per i lavori da dipendente. Spuntata, il turno è pagato a parte ([Il modello da dipendente](#il-modello-da-dipendente)).
6. **Stato**: compare quando modifichi un turno, e per un turno nuovo già finito (un turno nuovo nel futuro è sempre pianificato). Per un turno passato inserito a posteriori parte da **Pianificato**: scegli **Svolto** se l'hai fatto, altrimenti resta in **Da confermare** e non entra nel lordo. **Svolto** conta nel riepilogo; **Non svolto** resta visibile ma non conta da nessuna parte.
7. **Nota**: testo libero, fino a 500 caratteri. Non inserire dati di pazienti o altri dati sanitari.
8. Sotto gli orari vedi la durata e il lordo previsto, per esempio "7 h 40 min · 180,00 € lordi".
9. Premi **Salva**.

Per cambiare o eliminare un turno, toccalo nel calendario o premi la matita accanto al turno nella pagina del giorno. **Elimina** chiede una conferma.

**Fuso orario.** Un turno nuovo prende il fuso orario del dispositivo con cui lo crei; un turno esistente tiene il suo. Non puoi sceglierlo né cambiarlo.

## 7. Conferma i turni passati

<img src="./assets/it/day-agenda-phone.png" alt="Agenda del giorno con un turno da confermare" width="280">

Un turno pianificato resta **pianificato** finché non dici a ShiftBook com'è andata. Passata l'ora di fine viene segnato **Da confermare**, con un punto interrogativo nel calendario.

Nella pagina del giorno il turno chiede **Confermi?**:

- **Sì**: il turno diventa **Svolto** e conta nel riepilogo;
- **No**: il turno diventa **Non svolto**. Resta visibile, barrato, e non conta;
- orari diversi? Tocca il turno (o premi la matita accanto al turno), correggi inizio e fine e salvalo come **Svolto**.

Nell'app un lavoro non si cancella mai, si archivia. Se il lavoro di un turno non esiste più per un altro motivo, c'è solo **Non svolto**. Confermando, le condizioni di paga di quel momento restano fissate sul turno.

Il riepilogo elenca i turni ancora da confermare, in **Da confermare (n)**, così a fine mese non se ne perde nessuno.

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
| Ore svolte | Ore dei turni confermati come svolti |
| Ancora da fare | Ore dei turni pianificati che non sono ancora finiti |
| Lordo | Paga dei turni svolti più quella dei turni pianificati non ancora finiti: ore × tariffa, prestazioni × tariffa o turni × importo, secondo il modello di paga |
| Netto stimato | Lordo meno la percentuale di tasse di ogni lavoro |

Il lordo è quindi una previsione del mese, non solo ciò che hai già svolto. Il riepilogo non mostra a parte l'importo dei soli turni svolti: a fine mese, quando non restano turni futuri e hai confermato quelli passati, il lordo coincide con quanto hai guadagnato. Un turno pianificato già finito ma non confermato non entra né nelle ore né nel lordo: resta in **Da confermare (n)** finché non lo confermi. I turni **Non svolto** non contano mai. Un turno a cavallo di mezzanotte conta nel mese in cui inizia. Per un lavoro da dipendente gli straordinari hanno una riga a parte, «Nome del lavoro · Straordinari».

In alto, due riquadri mostrano il netto stimato e il lordo del mese. Con lavori in valute diverse, ogni valuta ha i suoi totali.

Se ci sono turni passati ancora da confermare, un avviso ti dice quanta paga è in sospeso: quegli importi non entrano nel lordo finché non li confermi. Premi **Conferma** accanto al turno. Orari diversi? Tocca il turno per correggerlo.

Il netto è una stima: nel regime forfettario, per esempio, le imposte si calcolano sul reddito complessivo, non turno per turno.

## 11. Export: CSV e PDF

Dal **Riepilogo** del mese:

- **Scarica CSV**: una riga per turno con data, lavoro, inizio, fine, ore, prestazioni, lordo, netto stimato, valuta, luogo, stato, nota e tipo (la colonna **Tipo** dice se la riga è un turno, uno straordinario o uno stipendio, quest'ultimo per i lavori da dipendente). Di default il file usa il punto e virgola e la virgola decimale, il formato che Excel si aspetta quando è impostato in italiano o in polacco. Se va a un programma impostato in inglese, apri prima **Opzioni del file CSV** e spunta **Formato internazionale (virgola e punto)**.
- **PDF / Stampa**: apre una pagina stampabile del mese. Scegli **Tutti i lavori** o un lavoro solo, premi **Stampa** e seleziona "Salva come PDF" nella finestra di stampa per avere un file da allegare alla fattura.

![Mese stampabile](./assets/it/print-desktop.png)

I turni passati ancora da confermare compaiono in entrambi i file marcati **Da confermare**, e non entrano nei totali. I turni a cavallo di mezzanotte compaiono nel giorno in cui iniziano.

## 12. Profilo e impostazioni

<img src="./assets/it/profile-phone.png" alt="Pagina del profilo" width="280">

In **Profilo** (sul telefono: **Altro**, poi **Profilo**):

- **Esci**;
- **Lingua**: Italiano, English o Polski. La scelta viene salvata nel tuo account e, dopo l'accesso, vince su quella fatta nella schermata di accesso. Al primo accesso l'account prende la lingua che stavi usando;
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

## 15. Cosa ShiftBook non fa

Funzioni che potresti cercare e che nell'app non ci sono:

- **Turni ricorrenti o copia di un turno**: ogni turno si aggiunge a mano, uno alla volta.
- **Rimborso o compenso per le trasferte**: i tempi di spostamento servono solo agli avvisi di conflitto fra due turni consecutivi e non generano importi.
- **Un controllo fra casa e il primo turno della giornata**: gli avvisi confrontano solo due turni consecutivi.
- **Cambio di fuso orario**: un turno nuovo prende il fuso del dispositivo, uno esistente tiene il suo, e non lo puoi cambiare.
- **Aggiungere una password a un account creato con Google**: l'app non lo permette: un account creato con Google accede sempre con Google.

## 16. Problemi frequenti

| Cosa vedi | Cosa fare |
|---|---|
| "L'email non risulta ancora verificata" | Apri il link nell'email di verifica (controlla lo spam), poi premi **Ho verificato**. **Reinvia email** ne manda una nuova |
| "Il browser ha bloccato la finestra di Google" | Consenti i popup per il sito e riprova |
| "Questa email è già registrata con un altro metodo di accesso" | Accedi come la prima volta (Google oppure email e password) |
| Un turno passato non compare nel lordo del riepilogo | È **Da confermare**: confermalo con **Sì** nell'agenda del giorno o con **Conferma** nel riepilogo |
| "Il turno non è ancora finito" | Un turno si può segnare Svolto solo dopo l'ora di fine. Salvalo come pianificato, oppure correggi l'ora di fine |
| "Controlla gli orari: devono esistere in quel giorno" | L'orario cade nell'ora saltata dal cambio dell'ora, oppure il turno supera le 24 ore |
| "Non riesco a caricare…" con **Riprova** | Controlla la connessione e premi **Riprova** |
| "Salvataggio non riuscito" | Il server ha rifiutato la modifica. Quello che hai inserito resta: premi **Riprova**. Se succede a ogni salvataggio, controlla di aver verificato l'email ([sezione 2](#2-crea-laccount-e-accedi)) |
| "Per sicurezza esci, accedi di nuovo e riprova" | Alcune azioni, come cancellare l'account, richiedono un accesso recente |

Domande sui tuoi dati o sul servizio, o un errore che non trovi qui: scrivi a andreabonacci95@protonmail.com e racconta cosa stavi facendo e cosa hai visto. Una vulnerabilità di sicurezza si segnala come spiegato in [SECURITY](../SECURITY.it.md).
