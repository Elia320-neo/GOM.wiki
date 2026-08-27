

Il progetto adotta alcuni accorgimenti architetturali pensati per rendere più semplice l'aggiunta di nuovi contenuti o comportamenti senza dover modificare in profondità il codice esistente.

## 1. Contenuti di gioco esternalizzati in JSON

NPC, narrazioni e proposizioni **non sono codificati nel sorgente Java**, ma vivono in tre file JSON separati (`npc.json`, `narrazioni.json`, `archivio_esiti.json`, si veda [[Organizzazione Dati e Persistenza]]). Questo permette di:

- aggiungere nuovi NPC, oggetti, intuizioni o testi narrativi semplicemente modificando i file JSON, **senza ricompilare l'applicazione**;
- gestire il bilanciamento/contenuto del gioco (quante proposizioni vere/false, quanti NPC) separatamente dalla logica di programmazione.

## 2. Interfacce come punti di estensione del dominio

Le interfacce `Proposizione` e `Validatore` (package `interfaces`) definiscono contratti astratti indipendenti dalle implementazioni concrete attuali (`Informazione`, `Item`):

- è possibile introdurre **nuovi tipi di proposizione** (es. proposizioni con esiti multipli, pesate, con scadenza) implementando `Proposizione`, senza toccare `ArchivioProposizioni`, `PersonaggioPrincipale` o `GeneratorePartita`, che dipendono solo dall'interfaccia;
- allo stesso modo, è possibile introdurre **nuovi tipi di oggetto/validatore** (diversi da `Item`) implementando `Validatore`, riutilizzabili ovunque un `NPC` si aspetti un validatore, senza modificare la classe `NPC`.

Questo segue il principio di **inversione delle dipendenze**: il codice che orchestra il gioco dipende da astrazioni, non da classi concrete.

## 3. Gerarchia `Personaggio` estendibile

La classe astratta `Personaggio` (nome, professione, metodo astratto `presentati()`) è pensata per essere estesa: oltre a `NPC` e `PersonaggioPrincipale`, si possono aggiungere **nuovi tipi di personaggio** (es. un antagonista con comportamento dedicato) ereditando i campi comuni e implementando la propria logica di presentazione, senza duplicare codice.

## 4. `SceneController` disaccoppiato dai controller concreti

`SceneController.cambia(...)` / `cambiaConTesto(...)` non conoscono a priori il tipo del controller della schermata di destinazione: usano la **reflection** (`getMethod("setPartita", ...)`) per invocare dinamicamente un metodo `setPartita` compatibile con i dati da trasmettere. Questo significa che:

- per aggiungere una **nuova schermata** (nuovo file FXML + nuovo controller) è sufficiente che il nuovo controller esponga un metodo `setPartita` con la firma attesa: non è necessario modificare `SceneController` per ogni nuova scena aggiunta al gioco.

## 5. Factory per la creazione degli NPC

`NPCFactory` centralizza la logica di trasformazione "dato grezzo → oggetto di dominio" per gli NPC. Estendere il processo di creazione (es. NPC con più oggetti, NPC con comportamenti speciali) richiede di intervenire in un unico punto, senza disseminare logica di costruzione in `GeneratorePartita` o nei controller.

## 6. Costanti di gioco centralizzate

`CostantiGioco` raccoglie in un unico punto i parametri configurabili del gioco (numero di giornate, NPC per giornata, percorsi dei file di risorsa, nomi delle scene). Modificare, ad esempio, il numero di giornate o di NPC per giornata parte da qui.

> **Nota per chi estende il progetto:** il numero di NPC per giornata è oggi verificato in due punti distinti — la costante `CostantiGioco.NPC_PER_GIORNATA` (usata da `GeneratorePartita`) e la costante privata `Giornata.NUMERO_NPC_PER_GIORNATA` (usata per validare la lista NPC nel costruttore di `Giornata`). Chi volesse cambiare questo numero deve aggiornare **entrambi** i valori in modo coerente, oppure — come miglioramento futuro — far riferire `Giornata` direttamente a `CostantiGioco.NPC_PER_GIORNATA`.

## 7. Pattern di parsing replicabile

Le tre classi di parsing (`ParserNPC`, `ParserNarrazioni`, `ParserProposizioni`) seguono tutte lo stesso schema (lettura risorsa da classpath + deserializzazione Gson con `TypeToken` + gestione errori uniforme). Per aggiungere un **nuovo tipo di dato caricabile da JSON** (es. un catalogo di eventi speciali), è possibile replicare questo schema creando un nuovo Parser e un nuovo DTO coerenti con quelli esistenti, mantenendo lo stile del codice omogeneo.