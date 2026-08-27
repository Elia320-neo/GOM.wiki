
 
## Natura "one-shot" della partita
 
GOM **non implementa un sistema di salvataggio/caricamento** dello stato di gioco tra sessioni diverse. Come esplicitamente documentato nel Javadoc della classe `Partita`:
 
> *"Orchestra una partita 'one-shot': nessun dato viene salvato fra partite diverse."*
 
Lo stato di una partita (`Partita`, `Giornata`, `NPC`, `PersonaggioPrincipale`, ecc.) vive **esclusivamente in memoria (RAM)** per tutta la durata dell'esecuzione dell'applicazione e viene distrutto alla chiusura del programma o all'avvio di una nuova partita (pulsante "Gioca di nuovo").
 
## Dati statici di gioco (contenuti, non stato)
 
Ciò che *viene* persistito su disco non è lo stato di una partita, ma il **contenuto statico del gioco** — i dati "di design" che alimentano ogni nuova partita. Sono tre file **JSON**, inclusi come risorse dell'applicazione in `src/main/resources/`:
 
| File | Contenuto | Deserializzato in |
|---|---|---|
| `npc.json` | Elenco degli NPC disponibili (nome, professione, nome/descrizione dell'oggetto che consegnano) | `List<NPCData>` |
| `archivio_esiti.json` | Elenco delle proposizioni/intuizioni disponibili, ciascuna con descrizione ed esito booleano (vero/falso) | `ArchivioProposizioni` (via `List<Informazione>`) |
| `narrazioni.json` | Testi narrativi associati a ciascuna delle 3 giornate | `List<NarrazioneData>` |
 
Questi file sono **letti in sola lettura** all'avvio/generazione di ogni partita: l'applicazione non li modifica mai a runtime.
 
## Meccanismo di caricamento
 
Il caricamento segue uno schema uniforme, replicato nelle tre classi di parsing (`ParserNPC`, `ParserNarrazioni`, `ParserProposizioni`, package `utils`):
 
1. la risorsa JSON viene aperta come `InputStream` dal **classpath** (`getClass().getClassLoader().getResourceAsStream(...)`), non da un percorso di filesystem assoluto — questo rende i file parte del pacchetto compilato dell'applicazione;
2. il contenuto viene deserializzato tramite la libreria **[Gson](https://github.com/google/gson)**, usando `TypeToken` per gestire correttamente i tipi generici (`List<NPCData>`, `List<Informazione>`, ...);
3. eventuali errori (risorsa non trovata, JSON malformato) vengono intercettati e rilanciati come `RuntimeException` con un messaggio esplicito, così da fallire in modo chiaro e immediato piuttosto che propagare eccezioni tecniche di basso livello.
I percorsi di questi file sono centralizzati come costanti in `CostantiGioco` (`NPC_JSON`, `ARCHIVIO`), evitando stringhe *hard-coded* sparse nel codice.
 
## Dal dato grezzo al modello di dominio
 
I file JSON non vengono deserializzati direttamente nelle classi di dominio "ricche" (tranne il caso di `Informazione`, che implementa direttamente `Proposizione`): per NPC e narrazioni si passa da **DTO** dedicati (`NPCData`, `NarrazioneData`), semplici contenitori di campi pubblici che rispecchiano la struttura del JSON.
 
La trasformazione da DTO a oggetto di dominio è responsabilità di classi dedicate:
 
- `NPCFactory.crea(NPCData, String intuizione)` costruisce un `NPC` completo (con relativo `Item`) a partire da un `NPCData`;
- `GeneratorePartita` orchestra l'intero processo, combinando `NPCData`, narrazioni e `ArchivioProposizioni` per produrre una `Partita` pronta al gioco.
Questa separazione (JSON → DTO → Factory → Modello di dominio) disaccoppia il formato di persistenza dei dati dalla struttura interna del dominio: il formato del JSON può evolvere senza impattare direttamente le classi di gioco, e viceversa.
 
## Coerenza dei dati
 
`GeneratorePartita` verifica esplicitamente, alla costruzione, che i dati caricati siano sufficienti a generare una partita completa:
 
- che siano disponibili almeno **9 NPC** (`NPC_TOTALI = NPC_PER_GIORNATA × NUMERO_GIORNATE`, entrambi definiti in `CostantiGioco`);
- che esista una narrazione per **ciascuna** delle 3 giornate;
- che l'`ArchivioProposizioni` contenga almeno tante proposizioni quanti sono gli NPC totali, così da poter assegnare un'intuizione univoca a ciascun NPC senza ripetizioni.
In caso contrario viene sollevata un'`IllegalStateException` con un messaggio che indica esattamente il dato mancante o insufficiente.
 