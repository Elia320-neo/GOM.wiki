

Dettaglio di ogni classe/interfaccia sviluppata, con la relativa responsabilità principale (Single Responsibility).

## Package `model`

### `Personaggio` 
Astrazione comune a personaggio giocante e non giocante.<br> 

Responsabilità: 
- esporre `nome` e `professione`
- definire il metodo astratto `presentati()`

### `PersonaggioPrincipale`
Rappresenta il personaggio del giocatore.<br>

Responsabilità:
- gestire esperienza, livello e contatore delle validazioni effettuate;
- implementare la logica di **fiducia** verso un NPC (`fidati`, `nonFidarti`)
- valutare se il livello deve aumentare (`valutaLivello`)

### `NPC`
Rappresenta un personaggio non giocante.<br>

Responsabilità: rappresentare i dati di un NPC incontrato in gioco.

### `Item`
Rappresenta un oggetto di gioco (nome, descrizione, stato "utilizzato").<br> 

Responsabilità: validare un'intuizione testuale cercandola nell'`ArchivioProposizioni` 

### `Informazione`
Implementazione concreta di `Proposizione`: una coppia descrizione/esito booleano.<br>

Responsabilità: rappresentare un singolo "fatto" verificabile del gioco (letto da file JSON).

### `ArchivioProposizioni`
Responsabilità: 
- mantenere la collezione di tutte le `Proposizione` disponibili in una partita, indicizzate per descrizione (`LinkedHashMap`) 
- permetterne la ricerca (`cerca`) 
- permettere l'estrazione dell'intera collezione in sola lettura.

### `Giornata`
Responsabilità: rappresentare una singola giornata di gioco

### `Partita`
Responsabilità: 
- orchestrare l'avanzamento di una partita 
- sapere qual è la giornata corrente
- avanzare alla giornata successiva

### `GeneratorePartita`
Responsabilità: costruire una `Partita` completa a partire dai dati grezzi. Nello specifico:
- carica gli NPC disponibili (`ParserNPC`) e le narrazioni delle giornate (`ParserNarrazioni`) dai relativi JSON
- verifica che siano disponibili abbastanza NPC 
- seleziona gli NPC e assegna loro un'intuizione
- crea il `PersonaggioPrincipale` del giocatore


## Package `interfaces`

### `Proposizione`
Contratto per un'affermazione verificabile: espone `getDescrizione()` e `getEsito()`. Disaccoppia il resto del sistema dalla rappresentazione concreta di un "fatto" (attualmente `Informazione`).

### `Validatore`
Contratto per un elemento in grado di validare un'intuizione fornita dal giocatore, restituendo la `Proposizione` corrispondente. Espone anche `getNome()` e `getDescrizione()`. Disaccoppia `NPC` dalla rappresentazione concreta dell'oggetto che consegna (attualmente `Item`).


## UML di Modellazione per `model` e `interfaces`
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/96ff680f-1b94-4c32-bb6b-4781b3b83215" />

<br>
## Package `controller`

### `SceneController`

Responsabilità: gestire la navigazione tra le diverse scene dell'applicazione JavaFX.

### `StartController` -  Gestisce la schermata iniziale. 

Responsabilità:
- validare il nome inserito 
- caricare l'`ArchivioProposizioni` (`ParserProposizioni`), 
- generare la partita (`GeneratorePartita`) 
- passare alla schermata di narrazione introduttiva.

### `NarrazioneController`
Responsabilità: mostrare il testo narrativo, distinguendo tra narrazione introduttiva e narrazione della giornata corrente, gestire il passaggio alla schermata di gioco o, se la partita è terminata, alla schermata finale.

### `GameController` - Gestisce l'intero ciclo di interazione 
Responsabilità:
- visualizzare dati dell'NPC corrente 
- gestire le scelte "Fidati"/"Non fidarti"
- visualizzare l'oggetto ricevuto
- verificare l'esito reale della scelta
- aggiornare le statistiche a video 
- avanzare la partita

### `FineController`
Responsabilità: mostrare il riepilogo finale (esperienza, livello, validazioni) e gestire le azioni di chiusura applicazione o nuova partita.

## Package `utils`

### `CostantiGioco`
Responsabilità: contenere costanti di configurazione (numero giornate, NPC per giornata, percorsi dei file di risorsa, nomi delle scene FXML). 

### `NPCData` / `NarrazioneData`
Responsabilità: rappresentare sottoforma di DTO la struttura grezza di un NPC e di una narrazione di giornata, disaccoppiando il formato di persistenza dal modello di dominio (`NPC`, `Giornata`).

### `ParserNPC`, `ParserNarrazioni`, `ParserProposizioni`
Responsabilità: caricare e deserializzare (tramite **Gson**) rispettivamente `npc.json`, `narrazioni.json` e `archivio_esiti.json` dal classpath dell'applicazione.

### `NPCFactory`
Responsabilità: costruire oggetti di dominio a partire da un `NPCData` (DTO) e da una stringa di intuizione, costruendo internamente anche l'`Item` associato collegato all'`ArchivioProposizioni`.

### `NavigazioneTastiera`
Responsabilità: abilitare la navigazione da tastiera (frecce sinistra/destra, invio) su un insieme di pulsanti di una schermata, in modo riutilizzabile da qualsiasi controller, senza duplicare la logica di gestione degli eventi tastiera.

## `MainApp` - Punto d'ingresso del programma

Responsabilità: 
- configurare lo `Stage` principale 
- caricare la scena iniziale (`start.fxml`) 
- impostare dimensioni/titolo della finestra.