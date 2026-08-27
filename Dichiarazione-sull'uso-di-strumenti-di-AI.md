

Questa pagina dichiara in modo dettagliato in che modo e con quale scopo sono stati utilizzati strumenti di Intelligenza Artificiale nella realizzazione del progetto GOM, in conformità con quanto richiesto dalle linee guida del corso.

## Scopo dell'utilizzo

Gli strumenti di AI sono stati impiegati come **supporto allo sviluppo**, non come sostituto del lavoro di progettazione e implementazione. Nello specifico, sono stati utilizzati per tre finalità:

1. **Modellazione della conoscenza del dominio**
   Supporto nella definizione dei concetti del dominio di gioco (personaggi, giornate, proposizioni, oggetti/validatori), nell'individuazione delle relative responsabilità e nella definizione delle gerarchie tra le classi (es. distinzione tra `Personaggio` astratto e le sue specializzazioni `NPC`/`PersonaggioPrincipale`; separazione tra `Proposizione` e `Validatore` come interfacce distinte).

2. **Generazione di template iniziali (bozze non stabili)**
   Generazione di una **prima versione non stabile** di template per classi e metodi (scheletri di classi, firme di metodo, struttura iniziale dei controller JavaFX), utilizzata come punto di partenza da rifinire manualmente, non come codice definitivo.

3. **Comprensione e gestione degli errori di compilazione**
   Supporto nella diagnosi e comprensione di errori di compilazione (es. legati a JavaFX/FXML, generics con Gson/`TypeToken`, gestione delle eccezioni) durante lo sviluppo.

## Processo di validazione e integrazione

Ogni elemento prodotto con l'ausilio dell'AI ed effettivamente integrato nel progetto è stato sottoposto al seguente processo prima di essere considerato parte stabile del codice:

- **Comprensione ed analisi**: il codice suggerito non è stato copiato senza essere prima compreso nel dettaglio.
- **Modifica e adattamento manuale**: il codice è stato rivisto, corretto e adattato manualmente alle scelte di design del progetto, al fine di ottenere una versione stabile e coerente con il resto della codebase.
- **Test e caricamento sul repository remoto**: solo dopo verifica del corretto funzionamento, il codice è stato testato (esecuzione manuale del gioco) e caricato (commit/push) sul repository Git.

## Responsabilità autoriale

L'autore del progetto (Elia Magini) rimane responsabile delle scelte di design, dell'architettura complessiva, della correttezza del codice e di ogni riga presente nel repository. L'AI è stata utilizzata come strumento di supporto al processo di sviluppo, in modo analogo ad altri strumenti (IDE, autocompletamento, documentazione), e non ha operato in autonomia sul repository.