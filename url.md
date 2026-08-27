# Funzionalità implementate

Questa pagina descrive le funzionalità di gioco implementate in GOM, seguendo il flusso di una partita.

## 1. Creazione del personaggio

Nella schermata iniziale (`start.fxml` / `StartController`) il giocatore inserisce il proprio nome:

- il nome viene ripulito da spazi iniziali/finali (`trim()`);
- se risulta vuoto, viene mostrato un messaggio (`prompt text`) che invita a inserire un nome valido e la partita non parte;
- se valido, viene generata una nuova partita e si passa automaticamente alla schermata di narrazione introduttiva.

## 2. Generazione della partita

Ad ogni avvio viene generata una **nuova partita "one-shot"**: nessun dato viene ereditato da partite precedenti. La generazione (`GeneratorePartita`) crea:

- **3 giornate** (`Giornata`), ciascuna con **3 NPC** (`NPC`), per un totale di **9 NPC** per partita;
- ogni NPC riceve un **oggetto** (`Item`) con nome/descrizione e un'**intuizione** (un'affermazione da verificare), pescata dall'archivio delle proposizioni disponibili;
- il testo narrativo di ciascuna giornata, caricato dal file di risorse dedicato.

## 3. Narrazione

Il `NarrazioneController` gestisce due momenti narrativi distinti:

- la **narrazione introduttiva**, mostrata una sola volta prima dell'inizio della prima giornata;
- la **narrazione di giornata**, mostrata prima di ogni giornata di gioco, con il testo associato a quella specifica giornata.

## 4. Interazione con gli NPC

Per ciascun NPC della giornata corrente (`GameController`), il giocatore:

1. visualizza nome, professione, immagine e intuizione fornita dall'NPC;
2. sceglie se **fidarsi** (`onFidati`) o **non fidarsi** (`onNonFidarti`) dell'intuizione ricevuta;
3. riceve in cambio l'**oggetto** (`Item`) associato all'NPC, di cui vengono mostrati nome e descrizione;
4. preme **"Verifica"** per scoprire l'esito reale della propria scelta, con relativo aggiornamento di esperienza e contatore delle validazioni effettuate;
5. prosegue con l'NPC successivo, finché non sono stati affrontati tutti e 3 gli NPC della giornata, dopodiché si torna alla narrazione della giornata successiva (o alla schermata finale, se era l'ultima giornata).

## 5. Sistema di punteggio ed esperienza

Gestito da `PersonaggioPrincipale`:

- **fidarsi** di un NPC la cui intuizione è vera, oppure **non fidarsi** di un NPC la cui intuizione è falsa → **+10 punti esperienza**;
- una scelta sbagliata (fidarsi di un'intuizione falsa, o non fidarsi di una vera) → **-10 punti esperienza**;
- ogni scelta incrementa il contatore delle **validazioni effettuate**;
- al termine di ogni giornata, l'esperienza accumulata viene confrontata con soglie prestabilite (0 / 10 / 30) per determinare se il **livello** del personaggio deve salire.

## 6. Navigazione da tastiera

`NavigazioneTastiera` fornisce, in aggiunta al mouse, la navigazione tramite tastiera in tutte le schermate:

- **Freccia sinistra/destra:** sposta il focus tra i pulsanti visibili e abilitati (con wrap-around circolare);
- **Invio:** attiva il pulsante attualmente selezionato.

## 7. Schermata finale e possibilità di rigiocare

Al termine delle 3 giornate (`FineController`) viene mostrato un riepilogo con:

- esperienza finale;
- livello raggiunto;
- numero totale di validazioni effettuate.

Da qui il giocatore può **chiudere l'applicazione** oppure **iniziare una nuova partita**, tornando alla schermata iniziale.