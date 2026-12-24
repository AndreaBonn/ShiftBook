[English](./SECURITY.md) | **Italiano**

# Politica di sicurezza

## Versioni supportate

ShiftBook è una web app con una sola versione online, all'indirizzo https://shiftbook-by-bonn.web.app. Le correzioni di sicurezza vengono pubblicate lì; non ci sono versioni precedenti da mantenere.

## Segnalare una vulnerabilità

Scrivi a andreabonacci95@protonmail.com, l'indirizzo di contatto dell'informativa privacy dell'app. Non aprire una issue pubblica.

Includi:

- la descrizione della vulnerabilità
- i passi per riprodurla
- il comportamento atteso e quello osservato
- cosa potrebbe leggere, modificare o cancellare un attaccante

<!-- TODO: indicare i tempi di risposta che puoi garantire -->

La divulgazione è coordinata: i dettagli si pubblicano dopo che la correzione è online.

## Misure di sicurezza implementate

L'app non ha un server proprio: il browser parla direttamente con Google Firebase, e le regole di sicurezza del database decidono chi può leggere e scrivere cosa.

- **Ogni account vede solo i propri dati**: le regole del database consentono di leggere e scrivere solo i dati dell'account connesso. Non esiste un pannello di amministrazione.
- **Scritture solo con email verificata**: un account non può salvare nulla finché l'indirizzo email non è verificato.
- **Dati controllati sul server**: le regole rifiutano dati con campi inattesi, tipi sbagliati o valori fuori intervallo, qualunque cosa mandi il client.
- **Accesso tramite Firebase Authentication**: email e password con verifica dell'email e reset della password, oppure account Google. Le password le conserva e le controlla Firebase.
- **La cancellazione dell'account chiede chi sei**: per cancellare l'account servono di nuovo la password o l'accesso con Google, poi vengono rimossi l'account e tutti i suoi dati.
- **L'uscita pulisce il dispositivo**: la copia offline dei dati tenuta nel browser viene cancellata quando esci dall'account.
- **Protezioni del browser**: l'app non può essere incorporata in altri siti, e l'accesso a fotocamera, microfono, posizione, pagamenti e USB è disattivato.
- **Export sicuro per i fogli di calcolo**: nel CSV il testo che inizia come una formula viene neutralizzato.
- **Nessun tracciamento**: niente analytics, niente pubblicità, niente profilazione.
- **Dove stanno i dati**: in Firestore, nella multi-region europea `eur3`. I dati di accesso possono essere trattati da Firebase Authentication anche negli Stati Uniti, come indicato nell'informativa privacy.

Lacune note:

- La Content Security Policy è in modalità solo segnalazione: segnala le violazioni e per ora non le blocca.
- La lunghezza minima della password è di 6 caratteri.
- Firebase App Check non è attivo.

## Accesso da assistenti AI (facoltativo)

ShiftBook MCP è un programma separato, pubblicato come file a ogni release, che gira sul computer di chi lo installa e permette a un assistente AI di leggere e modificare i turni di quella persona. Non aggiunge un server: il programma parla direttamente con Firebase con l'email e la password dell'utente, con le stesse regole di sicurezza dell'app. L'uso è descritto nella [guida utente](./docs/user-guide.it.md#17-shiftbook-e-gli-assistenti-ai-mcp).

- **Un file di credenziali locale.** L'installazione salva email e password in `~/.config/shiftbook-mcp/credentials.json`, leggibile solo dall'utente (permessi 600, cartella 700). La password è in chiaro: chi può leggere il file può entrare nell'account. Il programma non parte se il file è un collegamento simbolico, appartiene a un altro utente o ha permessi più larghi.
- **Scritture limitate.** Il programma scrive solo turni: ne aggiunge di nuovi, segna come svolto o non svolto un turno pianificato, scrive o toglie una nota. Non cancella mai, non cambia gli orari di un turno esistente e non tocca lavori, luoghi, tempi di spostamento né impostazioni. Il limite sta nel codice del programma e nei test che lo controllano, non nel database: la credenziale che usa potrebbe fare di più, perché le regole del database conoscono solo il proprietario dell'account.
- **Un tetto alle scritture.** Al massimo 100 chiamate di scrittura e 600 turni in anteprima all'ora.
- **Niente viene scritto senza anteprima.** I turni nuovi si scrivono solo da un'anteprima prodotta dal programma, che rifiuta di scrivere se nel frattempo i dati sono cambiati. Che l'utente abbia visto l'anteprima lo garantisce l'assistente: tieni attiva la sua conferma per aggiungere turni, segnarli e scrivere note.
- **Nessun server intermedio.** Oltre a Firebase, il programma fa una sola richiesta durante l'installazione, per leggere dal sito la configurazione pubblica dell'app.
- **Testo di terzi.** Note e nomi dei lavori possono arrivare da un calendario letto dall'assistente: vanno trattati come dati. In una conversazione che ha letto un'email o un documento ostile non approvare le scritture in automatico.

## Best practice per gli utenti

- Usa l'app su dispositivi tuoi: finché sei connesso, i turni restano anche nel browser perché l'app funzioni offline. Sui dispositivi condivisi esci dall'account.
- Non scrivere dati di pazienti o altri dati sanitari nelle note dei turni: l'app non è pensata per contenerli.
- Prima di cancellare l'account scarica una copia dei tuoi dati dal profilo: la cancellazione non si può annullare.

## Fuori ambito

- Self-XSS, ingegneria sociale e accesso fisico a un dispositivo sbloccato
- Vulnerabilità di Firebase o di altri software di terzi già divulgate pubblicamente: segnalale a chi li mantiene
- Esaurimento delle quote del servizio con un uso ordinario

---

[Torna al README](./README.it.md)
