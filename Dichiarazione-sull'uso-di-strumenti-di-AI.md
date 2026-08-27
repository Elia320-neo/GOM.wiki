
Durante lo sviluppo del progetto GOM sono stati utilizzati strumenti di Intelligenza Artificiale come supporto alle attività di progettazione e implementazione.

## Claude Code (Anthropic)

È stato utilizzato Claude Code come strumento di generazione di template:

- Generazione di una prima versione non stabile di template per classi e metodi (scheletri di classi, firme di metodo, struttura iniziale dei controller JavaFX), usata come punto di partenza da rifinire manualmente.

- Supporto nella comprensione e nella correzione di errori di compilazione (JavaFX/FXML, generics con Gson/`TypeToken`, gestione delle eccezioni).

- Assistenza nella creazione delle schermate di gioco `.fxml` e dello stile delle schermate di gioco `.css`

## GitHub Copilot

È stato utilizzato GitHub Copilot come strumento di confronto sulla modellazione:

- Discussione sulla modellazione del dominio (personaggi, giornate, proposizioni, oggetti/validatori) e sulla definizione delle gerarchie tra le classi.
- Confronto sulla separazione delle responsabilità tra `model`, `controller`, `interfaces` e `utils`.
- Chiarimenti su concetti di JavaFX incontrati durante lo sviluppo.

## Intervento personale

L'intero codice è stato:

- revisionato e personalizzato manualmente
- adeguato alla struttura del progetto
- sottoposto a test e corretto personalmente

La logica di gioco, il model, i controller e le interfacce sono stati scritti autonomamente dall'autore del progetto. Il supporto AI è stato utilizzato per generare bozze iniziali di template e per discutere le scelte di modellazione, sotto costante guida e verifica critica da parte dell'autore.