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
17. [ShiftBook e gli assistenti AI (MCP)](#17-shiftbook-e-gli-assistenti-ai-mcp)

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

Finché non hai un lavoro e un turno, il riquadro **Inizia da qui** nella prima pagina ti guida nei due passi.

## 4. Crea i tuoi lavori

<img src="./assets/it/jobs-phone.png" alt="Pagina dei lavori" width="280">

1. Apri **Lavori** e premi **Nuovo lavoro** (oppure **Crea il primo lavoro**).
2. Compila **Il lavoro**:
   - **Nome**, per esempio "Clinica Rossi";
   - **Colore**, da una palette di 8 colori scelti per restare leggibili;
   - **Luogo**: scrivi il posto, poi sceglilo dall'elenco o premi **Crea «…»** per aggiungerne uno nuovo. I luoghi si riusano fra i lavori;
   - **Tempo da casa (min)**: compare quando il luogo non è casa tua. Sono i minuti che servono per arrivarci da casa; puoi cambiarli anche dopo in Spostamenti. Compilandolo, ShiftBook crea il luogo **Casa**, che poi trovi in Spostamenti come gli altri. Serve solo agli avvisi di conflitto e non genera rimborsi né compensi ([sezione 5](#5-imposta-i-tempi-di-spostamento)). Per un lavoro che fai da casa, per esempio in telemedicina, scrivi **Casa** nel campo **Luogo**: il tempo da casa non viene chiesto.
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
- **A prestazione** e **Turno fisso**: tutta la paga del turno usa la fascia in cui cade l'inizio del turno.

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
4. **Festivo**: compare solo se il lavoro ha una tariffa Festivi ([Tariffe di notte, weekend e festivi](#tariffe-di-notte-weekend-e-festivi)). Lascia **Automatico**: segue il calendario del paese dei festivi, e tra parentesi vedi cosa ha deciso per quel giorno (**Automatico (sì)** = è festivo). Scegli **Sempre festivo** o **Mai festivo** solo per correggerlo. La scelta vale per il giorno in cui il turno inizia: in un turno che supera la mezzanotte, le ore dopo mezzanotte seguono il calendario del giorno dopo. Esempio: un turno al bar dalle 20:00 del 31 dicembre alle 03:00 del 1° gennaio ha la tariffa festiva da mezzanotte, perché il 1° gennaio è festivo.
5. **Straordinario**: solo per i lavori da dipendente. Spuntata, il turno è pagato a parte ([Il modello da dipendente](#il-modello-da-dipendente)).
6. **Stato**: compare quando modifichi un turno, e per un turno nuovo già finito (un turno nuovo nel futuro è sempre pianificato). **Svolto** conta nel riepilogo; **Non svolto** resta visibile ma non conta da nessuna parte.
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

- **Turni ricorrenti o copia di un turno**: ogni turno si aggiunge a mano, uno alla volta. Con l'assistente AI puoi importare in blocco i turni di un calendario ([sezione 17](#17-shiftbook-e-gli-assistenti-ai-mcp)); nell'app no.
- **Rimborso o compenso per le trasferte**: i tempi di spostamento servono solo agli avvisi di conflitto fra due turni consecutivi e non generano importi.
- **Un controllo fra casa e il primo turno della giornata**: gli avvisi confrontano solo due turni consecutivi.
- **Cambio di fuso orario**: un turno nuovo prende il fuso del dispositivo, uno esistente tiene il suo, e non lo puoi cambiare.
- **Aggiungere una password a un account creato con Google**: l'app non lo permette. Per usare l'assistente AI serve un account creato con email e password.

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

## 17. ShiftBook e gli assistenti AI (MCP)

### Che cos'è

ShiftBook MCP è un piccolo programma che gira sul tuo computer e permette a un assistente AI compatibile con MCP (Claude Code, Claude Desktop e altri) di lavorare con i tuoi lavori e i tuoi turni. MCP è il protocollo con cui un assistente chiama strumenti esterni.

Non c'è un server di ShiftBook in mezzo. Il programma accede a Firebase con il tuo account e passa dalle stesse regole di sicurezza dell'app. Lo scarichi, lo configuri una volta e lo registri nel tuo assistente. È facoltativo: se non lo usi, dell'app non perdi niente.

### Cosa fa e cosa non fa

Può:

- elencare i tuoi lavori, i turni di un intervallo di date e il riepilogo di un mese, calcolato come lo calcola l'app;
- importare i turni di un calendario: prima li controlla (sovrapposizioni, turni già presenti nell'account, avvisi), ti mostra un'anteprima e scrive solo dopo la tua conferma;
- segnare come svolto o non svolto un turno passato;
- scrivere o togliere la nota di un turno.

Non può cancellare turni, cambiare gli orari di un turno esistente, né modificare lavori, luoghi, tempi di spostamento e impostazioni.

Tre cose da sapere:

- **Scrive nel tuo account.** A differenza di un collegamento in sola lettura, questo aggiunge turni e cambia stato e note dei turni.
- **I turni importati nascono pianificati,** anche quando sono nel passato. Li confermi dopo, nell'app o chiedendolo all'assistente.
- **I turni già confermati restano bloccati.** L'assistente può segnare come svolto o non svolto solo un turno pianificato la cui ora di fine è già passata. Per un turno già confermato o segnato come non svolto la correzione si fa nell'app. La nota, invece, si può cambiare su un turno in qualunque stato.

### Requisiti

- **Node.js 20 o successivo.** Si scarica da [nodejs.org](https://nodejs.org); `node --version` dice quale versione è installata.
- **Linux o macOS.** Su Windows si usa dentro WSL (Windows Subsystem for Linux), l'ambiente Linux che Windows può eseguire al suo interno: i comandi di questa guida si scrivono nel suo terminale.
- Un account ShiftBook con email e password, con l'email verificata. Senza verifica l'app e il programma rifiutano di salvare qualsiasi cosa. Se entri nell'app solo con Google non hai una password di ShiftBook, e il programma non ha modo di accedere. L'app non permette di aggiungere una password a un account creato con Google: serve un account creato con email e password (con un'altra email, se la tua è già registrata con Google). È un account separato: i lavori e i turni dell'account Google restano lì e l'app non ha un modo per importarli nel nuovo, quindi conviene decidere all'inizio quale account usare.
- Un assistente compatibile con MCP, per esempio Claude Code o Claude Desktop. Claude Desktop si scarica da [claude.ai/download](https://claude.ai/download); per Claude Code vedi la [documentazione ufficiale](https://docs.claude.com/en/docs/claude-code), dove è spiegata anche l'installazione. Se non hai ancora nessuno dei due, Claude Desktop è il più semplice: si installa come un'app normale.

### Se parti da zero su Mac

1. **Apri il Terminale.** Premi Cmd+Spazio, scrivi «Terminale» (o «Terminal», se il Mac è in inglese) e premi Invio. Si apre una finestra dove incollerai i comandi di questa guida, uno alla volta, premendo Invio dopo ciascuno.
2. **Controlla Node.js.** Scrivi `node --version` e premi Invio. Se risponde con una versione 20 o successiva, sei a posto.
3. **Se risponde con un errore o con una versione più vecchia, installalo.** Vai su [nodejs.org](https://nodejs.org), scarica l'installer della versione **LTS**, aprilo e segui la procedura. Poi scrivi di nuovo `node --version`: deve mostrare una versione 20 o successiva.

### Installa e verifica

I comandi si scrivono nel Terminale. Scarica i file dall'ultima release (la versione più recente pubblicata nella [pagina delle release](https://github.com/AndreaBonn/ShiftBook/releases) del progetto) e controlla che il programma sia quello pubblicato:

```bash
mkdir -p ~/.local/share/shiftbook-mcp && cd ~/.local/share/shiftbook-mcp
curl -LO https://github.com/AndreaBonn/ShiftBook/releases/latest/download/shiftbook-mcp.mjs
curl -LO https://github.com/AndreaBonn/ShiftBook/releases/latest/download/shiftbook-mcp.mjs.sha256
```

Poi il controllo, con la riga del tuo sistema:

```bash
shasum -a 256 -c shiftbook-mcp.mjs.sha256   # macOS
```

```bash
sha256sum -c shiftbook-mcp.mjs.sha256       # Linux
```

Il controllo deve rispondere `OK`. Se non risponde così, cancella il file e scaricalo di nuovo: non usarlo. Tutti i comandi che seguono si lanciano da questa stessa cartella: se riapri il Terminale, scrivi prima `cd ~/.local/share/shiftbook-mcp`. `node shiftbook-mcp.mjs --version` mostra la versione e `--help` elenca i comandi. I componenti di terzi che contiene sono elencati in `THIRD_PARTY_LICENSES.txt`, allegato alla stessa release.

### Configura le credenziali con `init`

```bash
node shiftbook-mcp.mjs init
```

Il comando legge dal sito di ShiftBook la configurazione pubblica dell'app, quindi serve la connessione a internet. Poi:

1. chiede email e password di ShiftBook e prova l'accesso;
2. salva il file delle credenziali in `~/.config/shiftbook-mcp/credentials.json`, leggibile solo da te (permessi 600, cartella 700);
3. stampa il comando per registrare il programma in Claude Code e il blocco JSON per Claude Desktop, con i percorsi reali del tuo computer. Se perdi questo testo non serve rilanciare `init`: i due percorsi sono quello del programma (`~/.local/share/shiftbook-mcp/shiftbook-mcp.mjs`) e quello del file delle credenziali (`~/.config/shiftbook-mcp/credentials.json`), e il blocco qui sotto mostra dove vanno.

Se il file delle credenziali esiste già, per esempio perché hai cambiato password, `init` chiede prima se sostituirlo: rispondi `s`, poi chiudi e riapri l'assistente perché usi le credenziali nuove. Con qualsiasi altra risposta, o se l'accesso non riesce, il file vecchio resta com'era.

### Collegalo a Claude Code

Copia il comando che `init` ha stampato. Ha questa forma:

```bash
claude mcp add shiftbook -e SHIFTBOOK_CREDENTIALS_PATH=<percorso del file delle credenziali> -- node <percorso di shiftbook-mcp.mjs>
```

Il programma va registrato senza altri argomenti. `claude mcp list` deve mostrare `shiftbook` come connesso.

### Collegalo a Claude Desktop

Claude Desktop legge i server MCP dal file `claude_desktop_config.json`, che si apre con **Settings > Developer > Edit Config**. Su disco si trova in:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

Se il file è vuoto o non ha la voce `"mcpServers"`, incolla tutto il blocco che `init` ha stampato. Se `"mcpServers"` c'è già, copia solo la parte `"shiftbook": { ... }` e incollala dentro la voce esistente, separata dagli altri server da una virgola. I percorsi devono essere completi: dentro il JSON la tilde `~` non viene espansa. Forma del blocco, su macOS:

```json
{
  "mcpServers": {
    "shiftbook": {
      "command": "node",
      "args": ["/Users/<tuo-nome>/.local/share/shiftbook-mcp/shiftbook-mcp.mjs"],
      "env": {
        "SHIFTBOOK_CREDENTIALS_PATH": "/Users/<tuo-nome>/.config/shiftbook-mcp/credentials.json"
      }
    }
  }
}
```

Con un altro server già presente, il risultato ha questa forma (la virgola sta dopo la graffa che chiude il server precedente):

```json
{
  "mcpServers": {
    "altro-server": { "command": "..." },
    "shiftbook": {
      "command": "node",
      "args": ["..."],
      "env": { "SHIFTBOOK_CREDENTIALS_PATH": "..." }
    }
  }
}
```

Salva il file, chiudi Claude Desktop del tutto (su macOS Cmd+Q, non basta chiudere la finestra) e riaprilo. Per controllare che funzioni chiedi "Quali lavori ho impostato?": se risponde con i tuoi lavori il collegamento c'è.

### Fai chiedere conferma sulle tre azioni che scrivono

Quattro degli strumenti leggono soltanto: `list_jobs`, `list_shifts`, `month_summary` e `preview_shifts` (che calcola un'anteprima senza salvarla). Tre scrivono nel tuo account: `apply_preview` (aggiunge i turni di un'anteprima), `set_shift_status` (segna un turno come svolto o non svolto) e `set_shift_note` (scrive o toglie una nota). Configura l'assistente perché ti chieda il permesso ogni volta che usa questi tre, e non metterli in un elenco di approvazione automatica. Claude Code e Claude Desktop chiedono il permesso quando l'assistente usa uno strumento. Per questi tre scegli l'opzione che consente una volta sola, mai quella che consente sempre. In Claude Code non aggiungerli nemmeno all'elenco `permissions.allow` delle impostazioni. Il programma garantisce di scrivere esattamente l'anteprima che ha prodotto; che tu l'abbia vista lo garantisce la conferma dell'assistente.

### Esempi di richieste

- "Aggiungi questi turni di gennaio al mio calendario" (con la foto o il PDF dell'orario di lavoro allegato)
- "Quanti turni ho a marzo?"
- "Quali lavori ho impostato?"
- "Fammi vedere i miei turni dall'1 al 15 febbraio."
- "Riassumi febbraio: ore e paga per ogni lavoro."
- "Segna come svolto il turno di martedì sera."
- "Aggiungi la nota 'chiedere le chiavi' al turno di sabato."

### Come funziona l'aggiunta dei turni

1. L'assistente legge il calendario che gli dai e chiede al programma un'anteprima. Non viene scritto ancora niente.
2. Ti mostra l'anteprima: i turni che aggiungerebbe, quelli saltati perché sono già nel tuo account (stesso lavoro, stesso inizio e stessa fine), le sovrapposizioni e i turni troppo vicini per spostarsi fra i luoghi, e quelli che sono nel passato.
3. La leggi, chiedi le correzioni se servono, poi confermi. Solo allora i turni vengono scritti, tutti insieme.

Sovrapposizioni e conflitti di spostamento vengono segnalati e non bloccano la scrittura, come nell'app. Un'anteprima vale 15 minuti e solo finché l'assistente non viene chiuso o riavviato: dopo, ne serve una nuova. Se nel frattempo i tuoi dati sono cambiati, per esempio perché hai modificato un turno dal telefono, il programma rifiuta di scrivere e l'assistente chiede una nuova anteprima. Se la connessione cade durante la scrittura, ripetere la conferma sulla stessa anteprima non crea copie.

Un'anteprima contiene da 1 a 100 turni. Limite orario: 100 operazioni di scrittura e 600 turni in anteprima. Non è una quota del tuo account: serve a fermare un assistente che sbaglia e si ripete in un ciclo, e riparte da zero ogni volta che l'assistente avvia il programma.

### Annullare

- **Turni importati per errore:** si cancellano dall'app, uno alla volta, come spiegato nella [sezione 6](#6-aggiungi-un-turno): tocca il turno nel calendario e premi **Elimina**. Il programma non cancella turni.
- **Una nota scritta per errore:** quando l'assistente cambia una nota riceve anche il testo precedente, quindi puoi chiedergli di ripristinarla.
- **Un turno segnato svolto o non svolto per errore:** si corregge dall'app.

### Smettere di usarlo

1. Toglilo dall'assistente: in Claude Code lancia `claude mcp remove shiftbook`; in Claude Desktop cancella la parte `"shiftbook"` da `claude_desktop_config.json` e riavvialo.
2. Cancella credenziali e programma: `rm -r ~/.config/shiftbook-mcp ~/.local/share/shiftbook-mcp`.
3. Se pensi che qualcun altro abbia letto il file delle credenziali, cambia la password di ShiftBook con il reset della password dalla schermata di accesso.

### Sicurezza: cosa sapere

- **La password è sul disco, in chiaro.** Il file delle credenziali contiene la tua password di ShiftBook. Chi può leggerlo può entrare nel tuo account: tienilo fuori da cartelle condivise o sincronizzate e non mandarlo a nessuno. Il programma non parte se il file o la sua cartella hanno permessi troppo larghi.
- **Il limite su ciò che scrive sta nel programma.** Il programma scrive solo turni, ma l'accesso che usa potrebbe fare di più: le regole del database conoscono solo il proprietario dell'account. Che non lo faccia lo garantiscono il suo codice e i test che lo controllano.
- **Un assistente può essere ingannato dal testo che legge.** Note e nomi dei lavori possono arrivare da un calendario, da un'email o da un documento. Se nella stessa conversazione è stato letto un contenuto di cui non ti fidi, non approvare le scritture in automatico.
- **I tuoi dati vanno all'assistente.** Quello che il programma legge, cioè lavori, turni e note, viene mostrato al modello dell'assistente che usi, alle sue condizioni.
- **Nessun server in mezzo.** Il programma parla direttamente con Firebase. L'unica altra richiesta si fa una volta, durante `init`, per leggere la configurazione pubblica dell'app.

Il resto è in [SECURITY](../SECURITY.it.md).

### Quando qualcosa non funziona

Ogni errore ha un codice, e i messaggi del programma sono in italiano.

| Codice | Cosa significa | Cosa fare |
|---|---|---|
| `AUTH_FAILED` | ShiftBook non ti ha fatto entrare: email e password non corrispondono | Rilancia `node shiftbook-mcp.mjs init` con i dati giusti (rispondi `s` quando chiede di sostituire il file), poi chiudi e riapri l'assistente: il programma già in esecuzione non riprova per 5 minuti |
| `PERMISSION_DENIED` | Le regole di sicurezza rifiutano l'operazione. La causa più comune è un'email non ancora verificata | Apri il link di verifica nell'email che ShiftBook ti ha mandato (controlla lo spam), oppure dall'app premi **Reinvia email**, poi chiudi e riapri l'assistente e riprova. |
| `RATE_LIMITED` | Il limite orario (100 scritture, 600 turni in anteprima) è esaurito | Aspetta: il messaggio dice dopo quanti secondi la stessa richiesta passa. Riavviare l'assistente azzera il conteggio, ma prima guarda cosa stava facendo: il limite scatta proprio quando l'assistente si ripete |
| `PREVIEW_STALE` | I dati sono cambiati dopo l'anteprima | Non è stato scritto niente. Chiedi all'assistente una nuova anteprima |
| `PREVIEW_EXPIRED`, `PREVIEW_NOT_FOUND` | L'anteprima ha più di 15 minuti, è già stata applicata, oppure l'assistente è stato riavviato | Chiedi una nuova anteprima. Se i turni erano già stati aggiunti, guarda il calendario prima di ripetere |
| `STATE_LOCKED` | Il turno è già confermato o segnato come non svolto | Correggilo dall'app |
| `VALIDATION_ERROR` | Un valore della richiesta non è valido, per esempio un lavoro inesistente o archiviato, o un orario che non esiste per il cambio dell'ora | Leggi il dettaglio, correggi quel valore e richiedi |
| `UNAVAILABLE` | Firebase non è raggiungibile, o l'operazione ha superato i 20 secondi | Controlla la connessione e ripeti. Se è successo durante la scrittura, ripeti la conferma sulla stessa anteprima: non si creano copie |
| `CREDENTIALS_INSECURE` | Il file delle credenziali o la sua cartella sono troppo aperti, di un altro utente, oppure il file è un collegamento simbolico | `chmod 600 ~/.config/shiftbook-mcp/credentials.json` e `chmod 700 ~/.config/shiftbook-mcp`, poi riavvia l'assistente |
| `CREDENTIALS_MISSING`, `CREDENTIALS_NOT_FOUND`, `CREDENTIALS_INVALID` | Il percorso non è impostato, il file non esiste o non è valido | Rilancia `init` e registra di nuovo il programma con il comando che stampa |
| `INTERNAL` | Errore imprevisto | Riprova; se continua, scrivi a andreabonacci95@protonmail.com |

L'errore di uno strumento non chiude il programma: la richiesta successiva riceve risposta. Gli errori `CREDENTIALS_*` sono diversi: il file si legge all'avvio, quindi correggilo e riavvia l'assistente.

### Licenza

ShiftBook MCP è rilasciato con licenza Apache 2.0, come il resto del progetto: vedi [LICENSE](../LICENSE).

---

[Torna al README](../README.it.md)
