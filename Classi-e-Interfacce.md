

Dettaglio di ogni classe/interfaccia sviluppata, con la relativa responsabilità principale (Single Responsibility).

## Package `model`

### `Personaggio` (astratta)
Astrazione comune a personaggio giocante e non giocante: espone `nome` e `professione` e definisce il metodo astratto `presentati()`, demandato alle sottoclassi concrete.

### `PersonaggioPrincipale extends Personaggio`
Rappresenta il personaggio del giocatore. Responsabilità:
- gestire esperienza, livello e contatore delle validazioni effettuate;
- implementare la logica di **fiducia** verso un NPC (`fidati`, `nonFidarti`), assegnando/sottraendo punti esperienza in base alla veridicità dell'intuizione;
- valutare, a fine giornata, se il livello deve aumentare (`valutaLivello`), confrontando l'esperienza con soglie fisse.

### `NPC extends Personaggio`
Rappresenta un personaggio non giocante. Possiede un `Validatore` (l'oggetto/`Item` che l'NPC consegna) e una stringa di `intuizione` (l'affermazione da verificare). Responsabilità: rappresentare i dati di un NPC incontrato in gioco.

### `Item implements Validatore`
Rappresenta un oggetto di gioco (nome, descrizione, stato "utilizzato"). Responsabilità: validare un'intuizione testuale cercandola nell'`ArchivioProposizioni` collegato e restituendo la `Proposizione` corrispondente (o il comportamento di fallback dell'archivio se non trovata).

### `Informazione implements Proposizione`
Implementazione concreta di `Proposizione`: una coppia descrizione/esito booleano. Responsabilità: rappresentare un singolo "fatto" verificabile del gioco (letto da file JSON).

### `ArchivioProposizioni`
Responsabilità: mantenere la collezione di tutte le `Proposizione` disponibili in una partita, indicizzate per descrizione (`LinkedHashMap`, per preservare l'ordine di inserimento), e permetterne la ricerca (`cerca`) o l'estrazione dell'intera collezione in sola lettura.

### `Giornata`
Responsabilità: rappresentare una singola giornata di gioco — numero identificativo, lista **immutabile** di esattamente 3 `NPC` e testo di narrazione — validandone l'invariante (esattamente 3 NPC) in fase di costruzione.

### `Partita`
Responsabilità: orchestrare l'avanzamento di una partita "one-shot" composta da 3 `Giornata` fisse — sapere qual è la giornata corrente, se la partita è terminata e come avanzare alla giornata successiva (invocando `PersonaggioPrincipale.valutaLivello` prima di avanzare). Non contiene logica di punteggio, che resta di competenza di `PersonaggioPrincipale`.

### `GeneratorePartita`
Responsabilità: costruire una `Partita` completa a partire dai dati grezzi. Nello specifico:
- carica gli NPC disponibili (`ParserNPC`) e le narrazioni delle giornate (`ParserNarrazioni`) dai relativi JSON;
- verifica che siano disponibili abbastanza NPC (9) e che esista la narrazione per ciascuna delle 3 giornate, fallendo in modo esplicito (`IllegalStateException`) altrimenti;
- per ogni giornata, seleziona gli NPC e assegna loro un'intuizione presa (senza ripetizioni, tramite `Iterator`) dall'`ArchivioProposizioni`;
- crea il `PersonaggioPrincipale` del giocatore.

## Package `interfaces`

### `Proposizione`
Contratto per un'affermazione verificabile: espone `getDescrizione()` e `getEsito()`. Disaccoppia il resto del sistema dalla rappresentazione concreta di un "fatto" (attualmente `Informazione`).

### `Validatore`
Contratto per un elemento in grado di validare un'intuizione fornita dal giocatore, restituendo la `Proposizione` corrispondente. Espone anche `getNome()` e `getDescrizione()`. Disaccoppia `NPC` dalla rappresentazione concreta dell'oggetto che consegna (attualmente `Item`).

## Package `controller`

### `MainApp extends Application`
Responsabilità: bootstrap dell'applicazione JavaFX — configura lo `Stage` principale, carica la scena iniziale (`start.fxml`) e imposta dimensioni/titolo della finestra.

### `SceneController`
Responsabilità: **utility centralizzata per il cambio di scena**. Carica un file FXML, ne recupera il controller e — tramite reflection (`getMethod("setPartita", ...)`) — gli passa i dati necessari (`Partita`, ed eventualmente un testo), senza dover conoscere in anticipo il tipo concreto del controller di destinazione. Mantiene un riferimento statico allo `Stage` principale.

### `StartController`
Responsabilità: gestire la schermata iniziale — validare il nome inserito, caricare l'`ArchivioProposizioni` (`ParserProposizioni`), generare la partita (`GeneratorePartita`) e passare alla schermata di narrazione introduttiva.

### `NarrazioneController`
Responsabilità: mostrare il testo narrativo, distinguendo tra narrazione introduttiva (una tantum) e narrazione della giornata corrente; gestire il passaggio alla schermata di gioco o, se la partita è terminata, alla schermata finale.

### `GameController`
Responsabilità: gestire l'intero ciclo di interazione con gli NPC di una giornata — visualizzazione dei dati dell'NPC corrente, gestione delle scelte "Fidati"/"Non fidarti", visualizzazione dell'oggetto ricevuto, verifica dell'esito reale, aggiornamento delle statistiche a video e avanzamento all'NPC successivo (o ritorno alla narrazione a fine giornata).

### `FineController`
Responsabilità: mostrare il riepilogo finale (esperienza, livello, validazioni) e gestire le azioni di chiusura applicazione o nuova partita.

## Package `utils`

### `CostantiGioco` (final)
Responsabilità: contenitore centralizzato di costanti di configurazione (numero giornate, NPC per giornata, percorsi dei file di risorsa, nomi delle scene FXML). Evita "numeri/stringhe magici" sparsi nel codice.

### `NPCData` / `NarrazioneData` (DTO)
Responsabilità: rappresentare, come semplici *Data Transfer Object*, la struttura grezza rispettivamente di un NPC e di una narrazione di giornata così come deserializzata da JSON, disaccoppiando il formato di persistenza dal modello di dominio (`NPC`, `Giornata`).

### `ParserNPC`, `ParserNarrazioni`, `ParserProposizioni`
Responsabilità: caricare e deserializzare (tramite **Gson**) rispettivamente `npc.json`, `narrazioni.json` e `archivio_esiti.json` dal classpath dell'applicazione, restituendo DTO o, nel caso di `ParserProposizioni`, direttamente un `ArchivioProposizioni` pronto all'uso. Ognuna incapsula la gestione degli errori di lettura/parsing (risorsa mancante, JSON malformato) sollevando un'eccezione esplicita.

### `NPCFactory`
Responsabilità: **Factory** per la creazione di oggetti `NPC` di dominio a partire da un `NPCData` (DTO) e da una stringa di intuizione, costruendo internamente anche l'`Item` associato collegato all'`ArchivioProposizioni`.

### `NavigazioneTastiera` (final, utility statica)
Responsabilità: abilitare la navigazione da tastiera (frecce sinistra/destra, invio) su un insieme di pulsanti di una schermata, in modo riutilizzabile da qualsiasi controller, senza duplicare la logica di gestione degli eventi tastiera.