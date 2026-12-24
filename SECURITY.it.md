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
- **Dove stanno i dati**: in Firestore, nella multi-region europea `eur3`. I dati di accesso possono essere trattati da Firebase Authentication anche negli Stati Uniti, come indicato nell'[informativa privacy](https://shiftbook-by-bonn.web.app/privacy).

Lacune note:

- La Content Security Policy è in modalità solo segnalazione: segnala le violazioni e per ora non le blocca.
- La lunghezza minima della password è di 6 caratteri.
- Firebase App Check non è attivo.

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
