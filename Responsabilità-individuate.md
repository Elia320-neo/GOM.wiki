
Il progetto è organizzato in package, ciascuno con una responsabilità architetturale ben definita (variante del pattern **MVC**, con JavaFX/FXML nel ruolo di *View*).

```
it.unicam.cs.mpgc.rpg129097
├── MainApp                 → avvio applicazione
├── model/                  → stato e regole del dominio di gioco
├── interfaces/              → contratti/astrazioni condivise dal dominio
├── controller/              → logica di presentazione, collegata alle viste FXML
└── utils/                   → costanti, DTO, parsing dati, funzioni di supporto
```

## Model (`model`)

**Responsabilità:** rappresentare lo stato del gioco e implementare le regole di dominio (punteggio, avanzamento partita, validazione delle intuizioni), indipendentemente dall'interfaccia grafica.

- Rappresentazione dei personaggi (giocante e non giocante) e della loro gerarchia comune.
- Orchestrazione dell'avanzamento di una partita (giornata corrente, fine partita).
- Generazione di una partita completa a partire dai dati grezzi.
- Gestione del punteggio (esperienza, livello, contatore validazioni) e della logica di "fiducia" verso gli NPC.
- Gestione dell'archivio delle proposizioni (intuizioni vere/false) disponibili nel gioco.

## Interfacce (`interfaces`)

**Responsabilità:** definire contratti astratti che disaccoppiano il dominio da un'implementazione concreta, abilitando l'estendibilità (si veda [[Estendibilità]]).

- Contratto per rappresentare una proposizione/affermazione con esito verificabile.
- Contratto per rappresentare un elemento capace di validare un'intuizione fornita dal giocatore.

## Controller (`controller`)

**Responsabilità:** gestire l'interazione utente-schermata, collegare gli eventi FXML alla logica del model e orchestrare il passaggio tra le diverse schermate (scene) dell'applicazione. Non contengono regole di punteggio: si limitano a leggere/mostrare lo stato del model e a invocarne i metodi.

- Gestione della schermata iniziale (inserimento nome, avvio partita).
- Gestione della schermata di narrazione (introduttiva e di giornata).
- Gestione della schermata di gioco (interazione con gli NPC).
- Gestione della schermata finale (riepilogo statistiche, nuova partita/chiusura).
- Gestione trasversale del cambio di scena tra i vari controller.

## Utils (`utils`)

**Responsabilità:** fornire funzionalità di supporto trasversali: costanti di configurazione, DTO per la deserializzazione, parsing dei file JSON di risorsa, creazione di oggetti di dominio a partire dai dati grezzi, gestione della navigazione da tastiera.

- Centralizzazione delle costanti di gioco e dei percorsi delle risorse.
- Definizione dei DTO usati per deserializzare i file JSON.
- Parsing dei file JSON (NPC, narrazioni, proposizioni) tramite Gson.
- Creazione (factory) degli oggetti `NPC` di dominio a partire dai DTO.
- Gestione della navigazione da tastiera, riutilizzabile su qualunque schermata.

Per il dettaglio classe-per-classe delle responsabilità, vedi [[Classi e Interfacce]].