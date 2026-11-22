# Responsabilità individuate

Il progetto è diviso in responsabilità separate, ciascuna in un package e, dentro il package, in classi piccole
con un solo compito. Le scelte principali seguono i principi **SOLID**.

## Le responsabilità

| Responsabilità | Dove | Cosa fa | Cosa *non* sa |
|---|---|---|---|
| **Regole del combattente** | `core` | HP, danni, cure, modificatori, stati alterati | mosse, grafica, testi |
| **Mosse** | `moves` | cosa fa ogni mossa e i suoi effetti secondari | chi la mostra e come |
| **Eroe** | `heroes` | livelli ed EXP; mosse conosciute e PP (`Moveset`); oro e pozioni (`Inventory`) | battaglia, salvataggi |
| **Nemici** | `enemies` | quali nemici esistono (`EnemyCatalog`) e quanto sono forti a ogni stage (`StageEnemyFactory`) | battaglia, grafica |
| **Battaglia** | `battle` | l'ordine di un turno, critici, turni saltati, effetti di fine turno | partita, salvataggi, lingua |
| **Partita** | `game` | stage, sentieri, nemico da affrontare, mosse da imparare | grafica, formato dei salvataggi |
| **Ricompense** | `game.Rewards` | oro, EXP, livelli e PP a fine battaglia | stage, salvataggi |
| **Testi** | `game.ItalianNarrator` | trasforma gli eventi in frasi in italiano | regole del gioco |
| **Salvataggio** | `game.SaveSlot`, `game.SaveMapper`, `save` | cosa si salva, in che formato, dove e in che thread | regole del gioco |
| **Presentazione** | `ui` | schermate, menu, tastiera, animazioni, stile ASCII | regole del gioco |

## Scelte di progetto

- **Il modello non scrive testo.** Mosse e battaglia producono eventi (`BattleEvent`, `GameEvent`) senza frasi;
  un narratore li racconta. Cambiare lingua o stile non tocca le regole.
- **Il modello non conosce la grafica.** `Message` ha un *tono* (eroe, nemico, ricompensa, pericolo) e non un colore;
  `Category`, `Status`, `Stat`, `Route` sono enum, e le etichette da mostrare stanno in `ui/Labels`.
  Si potrebbe scrivere un'interfaccia testuale senza cambiare il modello.
- **Un solo punto d'ingresso.** La UI parla con `Game`, che a sua volta delega a `Battle`, `Rewards` e `SaveSlot`.
- **Dipendenze dall'esterno** (*Dependency Inversion*). `Game` riceve dal costruttore la fabbrica dei nemici,
  il catalogo delle classi, il repository dei salvataggi, il narratore e il generatore casuale.
  L'unico punto che sceglie le implementazioni concrete è `RpgApp`. I test passano generatori con seed fisso,
  nemici finti e file temporanei.
- **Casualità controllata.** Solo `Battle` tira i dadi (critici, paralisi) e passa l'esito alle mosse
  (`MoveContext`), che così restano deterministiche e facili da testare.
- **Interfacce piccole** (*Interface Segregation*). `Battle` riceve un `Narrator` che racconta solo gli eventi di
  battaglia; `GameNarrator` lo estende con quelli della partita.
- **Aperto alle estensioni** (*Open/Closed*). Nuove mosse, effetti, classi, nemici, formati di salvataggio
  si aggiungono senza modificare il codice esistente (vedi [Come estendere il gioco](Estensibilita)).

## Thread

Il gioco gira nel thread di JavaFX. L'unica eccezione è la scrittura dei salvataggi, fatta da `BackgroundSaver`
in un thread separato:

- la "fotografia" della partita (`SaveData`, immutabile) viene scattata nel thread di JavaFX, quindi il thread di
  salvataggio non vede mai la partita a metà di una modifica;
- la scrittura è `synchronized` e ogni salvataggio ha un numero progressivo: un salvataggio più vecchio non
  sovrascrive mai uno più recente;
- l'esito arriva alla UI tramite `SaveListener`, che torna nel thread di JavaFX con `Platform.runLater`.
