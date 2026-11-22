# Classi e interfacce

Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg132007`. *(I)* = interfaccia, *(R)* = record, *(E)* = enum.

## `core` – concetti di base

| Tipo | Responsabilità |
|---|---|
| `Combatant` *(astratta)* | Base comune di eroe e nemici: HP, danni ridotti dalla difesa, cure, modificatori di attacco/difesa, stato alterato. `restore()` lo riporta in piena forma a inizio battaglia. |
| `Stats` *(R)* | Statistiche base (HP massimi, attacco, difesa), con validazione. |
| `Stat` *(E)* | Statistiche che le mosse possono alzare o abbassare (attacco, difesa). |
| `Status` *(E)* | Stati alterati; ogni costante descrive il proprio effetto (danno per turno, calo d'attacco, probabilità di saltare il turno). |
| `BattleEvent` *(I, sealed)* | Cosa è successo in battaglia, senza testo (mossa usata, danno, cura, stato inflitto, turno saltato...). |
| `Appearance` *(R)* | Aspetto di un combattente: sprite ASCII e colore. |
| `ResourceSprites` | Legge i disegni ASCII (`.txt`) dalle risorse. |

## `moves` – mosse

| Tipo | Responsabilità |
|---|---|
| `Action` *(I)* | Una mossa eseguibile: nome, esecuzione (ritorna gli eventi), categoria, se colpisce l'avversario, se è usabile, PP massimi. |
| `Attack` | Attacco base, senza PP. |
| `DamageMove` *(R)* | Mossa offensiva configurabile: potenza, numero di colpi, se ignora la difesa, effetto secondario. |
| `HealMove` *(R)* | Cura una percentuale degli HP massimi; non usabile con gli HP già pieni. |
| `StatusMove` *(R)* | Mossa senza danno: il suo effetto è tutto nell'`Effect`. |
| `Skill` | *Decorator* di una mossa: aggiunge livello di sblocco e PP, delega tutto il resto. |
| `Effect` *(I funzionale)* | Effetto secondario componibile con `and`: `raise`, `lower`, `inflict`, `drain`, `NONE`. |
| `MoveContext` *(R)* | Ciò che la battaglia ha già deciso per la mossa (se è un critico). |
| `Category` *(E)* | Tipo della mossa (fisica, perforante, stato, cura, oggetto). |

## `heroes` – eroe

| Tipo | Responsabilità |
|---|---|
| `Hero` | L'eroe: livello ed EXP, level up, mosse del menu LOTTA e ZAINO, `canUse`. |
| `Moveset` | Mosse conosciute (max 4), mosse in attesa di un posto libero, PP rimasti. |
| `Inventory` | Oro e pozioni, senza mai andare in negativo. |
| `LevelUp` *(R)* | Esito di un guadagno di EXP: livelli saliti, mosse imparate e in attesa. |
| `DrinkPotion` | L'azione "bere una pozione": consuma una pozione e cura tramite una `HealMove`. |
| `HeroClass` *(R)* | Una classe giocabile: id, nome, aspetto, statistiche base e crescita, le 7 skill. |
| `HeroClassCatalog` *(I)* | Le classi disponibili, con ricerca per id. |
| `HeroClasses` | Le tre classi del gioco base (Guerriero, Arciere, Lanciere). |

## `enemies` – nemici

| Tipo | Responsabilità |
|---|---|
| `Enemy` | Un nemico: ricompensa, mossa speciale ogni N turni, se è un boss (immune al sonno). |
| `EnemyType` *(R)* | Un tipo di nemico: nome, aspetto, moltiplicatori di HP e attacco, mossa speciale. |
| `EnemyCatalog` *(I)* | I tipi di nemico disponibili (normali e boss). |
| `EnemyTypes` | I nemici del gioco base (Zigoton Ragno, Guerriero, Arciere, Bruto, Cavaliere, Generale). |
| `EnemyFactory` *(I)* | Crea il nemico (normale o élite) di uno stage e dice se lo stage è di un boss. |
| `StageEnemyFactory` | La curva di difficoltà: quale tipo appare a ogni stage e con quali statistiche e ricompense. |
| `Reward` *(R)* | EXP e oro dati da un nemico. |

## `battle` – combattimento

| Tipo | Responsabilità |
|---|---|
| `Battle` | Un combattimento eroe contro nemico: ordine del turno, PP, critici, turni saltati, effetti di fine turno. |
| `Narrator` *(I)* | Trasforma un `BattleEvent` in una frase. |
| `Message` *(R)* | Una riga del log: testo, tono, HP dopo l'evento (per animare le barre), mossa da animare. |

## `game` – partita

| Tipo | Responsabilità |
|---|---|
| `Game` | Punto d'ingresso della UI: nuova partita, sentieri, turni, mosse da imparare, pozioni, salvataggi. |
| `Rewards` | Ricompense di vittoria e sconfitta (oro, EXP, livelli, ricarica dei PP) e i messaggi che le raccontano. |
| `SaveSlot` | Salvataggio immediato, in background, automatico, e caricamento. |
| `SaveMapper` | Converte la partita in `SaveData` e viceversa. |
| `Route` *(E)* | I sentieri: normale, élite, fonte. |
| `GameEvent` *(I, sealed)* | Cosa succede fuori dai turni (ricompense, livelli, mosse, sentieri), senza testo. |
| `GameNarrator` *(I)* | Narratore della partita: estende `Narrator` con gli eventi della partita. |
| `ItalianNarrator` | Tutti i testi del gioco in italiano; gli `switch` esaustivi segnalano gli eventi senza traduzione. |

## `save` – persistenza

| Tipo | Responsabilità |
|---|---|
| `SaveData` *(R)* | I dati minimi per ricostruire una partita, validati e immutabili. |
| `SaveRepository` *(I)* | Dove e come si salva: `save` e `load`. |
| `FileSaveRepository` *(astratta)* | Salvataggio su file con scrittura atomica (*Template Method*): le sottoclassi decidono solo il formato. |
| `JsonSaveRepository` | Formato JSON con la libreria Gson. |
| `BackgroundSaver` | Scrittura in un thread separato, senza race condition e senza che un salvataggio vecchio sovrascriva uno nuovo. |
| `SaveListener` *(I)* | Chi vuole sapere com'è andato un salvataggio in background. |

## `ui` – interfaccia JavaFX

| Tipo | Responsabilità |
|---|---|
| `RpgApp` | Avvio dell'applicazione, scelta delle implementazioni concrete, navigazione tra le schermate. |
| `TitleView` | Schermata iniziale. |
| `HeroSelectView` | Scelta della classe e del nome. |
| `BattleView` | Flusso della battaglia: menu, scelte, tastiera. |
| `BattleArena` | Campo di battaglia: sprite, riquadri info, barre e animazioni. |
| `BattleHeader` | Barra in alto: stage, esito dei salvataggi, oro e pozioni. |
| `HeroPanels` | Dettagli di una mossa e schermata STATO. |
| `MessageBox` | Testo dei messaggi scritto una lettera alla volta. |
| `MenuGrid` | Menu a griglia con cursore `>`. |
| `InfoBox` | Riquadro con nome, livello, stato, modificatori e barre. |
| `StatBar` | Barra ASCII `[#####.....]` animata. |
| `AsciiFrame` | Riquadro con bordo disegnato a caratteri, adattato allo spazio disponibile. |
| `BattleAnimations` | Animazioni: ingresso, colpi, fotogrammi ASCII delle mosse (letti da file). |
| `Sprites`, `SpriteFit` | Disegnano uno sprite ASCII alla dimensione giusta senza tagliarlo. |
| `Labels` | Le etichette con cui la UI mostra i valori del modello (stati, statistiche, categorie, sentieri). |
