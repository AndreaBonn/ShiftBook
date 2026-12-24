[English](./README.md) | **Italiano**

<img src="./docs/assets/logo.png" alt="Logo di ShiftBook" width="96">

# ShiftBook

Il calendario dei turni per chi lavora per più committenti: ogni lavoro con il suo colore, un avviso quando due turni si scontrano o non lasciano il tempo di spostarsi da un posto all'altro, e a fine mese le ore e la paga, pronte per la fattura.

**[Apri l'app](https://shiftbook-by-bonn.web.app)**: registrati con la tua email o con l'account Google e usala dal telefono o dal computer. Niente da scaricare dagli store.

![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)
![Web app](https://img.shields.io/badge/web%20app-installabile-0b6e5f)
![Lingue](https://img.shields.io/badge/lingue-IT%20%7C%20EN%20%7C%20PL-555)
![Test](https://img.shields.io/badge/test-1961%20superati-brightgreen)
![Copertura](https://img.shields.io/badge/copertura-97%25-brightgreen)

![Vista settimana con quattro lavori, un turno da confermare e un conflitto di spostamento](./docs/assets/it/calendar-week-desktop.png)

## A chi serve

A liberi professionisti e lavoratori autonomi che dividono la settimana fra committenti e luoghi diversi: la clinica al mattino, un turno in ospedale, qualche ora di telemedicina da casa, visite a domicilio pagate a prestazione. Va bene per ogni lavoro pagato a ore, a prestazione o a turno, dal bar alle traduzioni. ShiftBook prende il posto del foglio Excel dove di solito finiscono quelle ore.

## Cosa puoi fare

### Vedere tutta la settimana a colpo d'occhio

Ogni lavoro ha il suo colore. Il calendario ha le viste giorno, settimana e mese, e sul telefono la settimana mostra tre giorni alla volta. Tocca o trascina su una fascia vuota per aggiungere un turno, tocca un turno per modificarlo.

<p>
  <img src="./docs/assets/it/calendar-week-phone.png" alt="Settimana di tre giorni sul telefono" width="260">
  <img src="./docs/assets/it/day-agenda-phone.png" alt="Agenda del giorno con un turno da confermare e uno non svolto" width="260">
</p>

### Accorgerti prima di prendere troppi impegni

ShiftBook confronta ogni turno con gli altri. Ti avvisa quando due turni si sovrappongono e quando fra l'uno e l'altro c'è meno tempo di quello che serve per spostarti fra i due luoghi. I tempi di spostamento li imposti una volta, per ogni coppia di luoghi. L'avviso non ti blocca mai: cambi turno ed eccezioni capitano, e puoi salvare comunque.

<img src="./docs/assets/it/shift-form-phone.png" alt="Modulo del turno con un conflitto di spostamento" width="300">

### Chiudere il mese in un minuto

Passata l'ora di fine, il turno chiede una conferma con un tocco: **Sì** (svolto) o **No** (non svolto). Se gli orari erano diversi, tocchi il turno per correggerlo. Il riepilogo mostra poi, per ogni lavoro e in totale, le ore svolte, quelle ancora da fare, il lordo e un netto stimato in base all'aliquota che imposti per ogni lavoro. Il lordo è una previsione del mese: conta i turni svolti e quelli ancora pianificati. Un turno finito ma non ancora confermato resta in «Da confermare» e non entra nel lordo; a mese chiuso e confermato, il lordo è quanto hai guadagnato.

![Riepilogo mensile con ore, lordo e netto stimato per lavoro](./docs/assets/it/summary-desktop.png)

### Passare i numeri al commercialista

Scarica il mese in CSV, nel formato che si aspettano i fogli di calcolo in italiano o in polacco (punto e virgola e virgola decimale) o in quello internazionale, oppure stampalo in PDF, per tutti i lavori o per uno solo, da allegare alla fattura.

![Mese stampabile per la fattura](./docs/assets/it/print-desktop.png)

### Essere pagato come vieni pagato

Tariffa oraria, importo fisso a turno o importo a prestazione: ogni lavoro ha il suo modello di paga, in euro o in zloty polacchi. I totali in valute diverse restano separati.

Puoi indicare tariffe diverse per le ore di notte, del weekend e dei festivi (Italia o Polonia): la tariffa di fascia sostituisce quella base. Per chi è dipendente c'è il modello **Da dipendente (stipendio)**: i turni normali sono nello stipendio e gli straordinari si pagano a parte, a una tariffa propria.

<img src="./docs/assets/it/jobs-phone.png" alt="Lavori con paga oraria, a turno e a prestazione" width="300">

### Funziona offline, su ogni dispositivo

Aggiungi un turno dal telefono senza campo: resta salvato sul dispositivo e si sincronizza appena torna la connessione, e gli stessi dati compaiono sul computer. Aggiungi ShiftBook alla schermata Home per usarlo come un'app installata.

## Cosa ShiftBook non fa

- Non ci sono turni ricorrenti né la copia di un turno: ogni turno si aggiunge a mano.
- I tempi di spostamento servono solo agli avvisi di conflitto fra due turni consecutivi: non generano rimborsi né compensi per le trasferte.
- Non c'è un cambio di fuso orario: un turno nuovo prende il fuso del dispositivo, uno esistente tiene il suo.
- A un account creato con Google non si può aggiungere una password.

L'elenco è anche nella [guida utente](./docs/user-guide.it.md#15-cosa-shiftbook-non-fa).

## Per iniziare

1. Apri [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app) e crea un account con la tua email o con Google.
2. Crea il primo lavoro: nome, colore, luogo e paga.
3. Aggiungi i turni, poi a fine mese apri il Riepilogo.

La [guida utente](./docs/user-guide.it.md) spiega ogni schermata passo per passo.

## I tuoi dati

I tuoi turni e i tuoi guadagni li vedi solo tu: non c'è un pannello di amministrazione e non ci sono analytics né pubblicità. I dati stanno su Google Firebase, nella region europea. Dal profilo puoi scaricare tutti i tuoi dati in un file JSON o cancellare l'account con tutto quello che contiene. I dettagli sono in [SECURITY.it.md](./SECURITY.it.md).

## Caso di studio: ShiftBook e un assistente AI

Per uso personale, l'autore ha collegato ShiftBook al proprio assistente AI con un piccolo server MCP (il protocollo con cui un assistente chiama strumenti esterni). L'assistente legge un orario di lavoro da una foto o da un PDF e inserisce i turni nel calendario. Non è uno strumento distribuito né supportato: qui si racconta come è fatto, non come installarlo.

- **Prima l'anteprima, poi la conferma.** L'assistente chiede un'anteprima: turni da aggiungere, duplicati già presenti, sovrapposizioni e conflitti di spostamento. Niente viene scritto finché la persona non conferma. Se nel frattempo i dati sono cambiati, il server rifiuta di scrivere e serve una nuova anteprima.
- **Un solo punto che scrive.** Tutte le scritture passano da un unico modulo, e un test della suite fallisce se un'altra parte del codice prova a scrivere. Il server aggiunge turni, segna come svolti o non svolti quelli passati e scrive note; non cancella e non modifica lavori né impostazioni.
- **Le stesse regole dell'app.** Il server entra con l'account della persona e passa dalle stesse regole di sicurezza del database, senza server intermedi. La password sta in un file locale leggibile solo dal proprietario.
- **Un tetto alle scritture.** Al massimo 100 scritture e 600 turni in anteprima all'ora: un assistente che sbaglia e si ripete in un ciclo si ferma lì.
- **Il testo letto è un dato.** Note e nomi dei lavori possono venire da documenti di terzi: il server li ripulisce e li segnala all'assistente come contenuto non fidato.

## Lingue

Italiano, inglese e polacco, con tema chiaro e scuro. La lingua si sceglie nella schermata di accesso o nel Profilo: dopo l'accesso vale quella salvata nel tuo account.

## Contatti e sicurezza

Per un errore dell'app o una domanda, scrivi a andreabonacci95@protonmail.com. Per segnalare una vulnerabilità, consulta [SECURITY.it.md](./SECURITY.it.md). L'[informativa privacy](https://shiftbook-by-bonn.web.app/privacy) si legge anche senza account.

## Licenza

Rilasciato con licenza Apache 2.0. Vedi [LICENSE](./LICENSE).

## Sostieni il progetto

ShiftBook è gratuita. Se ti è utile e vuoi contribuire, puoi lasciare un'offerta tramite PayPal. L'importo lo scegli tu ed è del tutto facoltativo.

<div align="center">

[![Dona con PayPal](https://img.shields.io/badge/Dona-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

Puoi anche lasciare una stella a questo repository su GitHub: aiuta altri professionisti a trovarlo.
