# Organizzazione dei dati e persistenza

## Come sono organizzati i dati

**Dati statici del gioco** (cambiano solo modificando il gioco):

- **Classi giocabili** e **tipi di nemico** sono oggetti immutabili (`HeroClass`, `EnemyType`) creati nei
  cataloghi `HeroClasses` ed `EnemyTypes`, un metodo per classe o nemico. Le mosse sono descritte come dati
  (potenza, colpi, effetto) e non come nuove classi.
- **Disegni ASCII** (sprite di eroi e nemici, logo, spada, pedana, fotogrammi delle animazioni) sono file `.txt`
  nelle risorse, accanto alla classe che li usa. Nei file delle animazioni i fotogrammi sono separati da una riga `---`.
- **Stile grafico** in `ui/style.css`.

**Dati della partita** (cambiano giocando):

| Dato | Dove sta |
|---|---|
| Nome, livello, EXP, statistiche, HP, modificatori, stato alterato | `Hero` (tramite `Combatant`) |
| Mosse conosciute, mosse in attesa, PP rimasti | `Moveset` |
| Oro e pozioni | `Inventory` |
| Stage corrente, ultimo sentiero, battaglia in corso | `Game` |

HP, modificatori e stati alterati durano solo per la battaglia in corso, quindi non vengono salvati.
I PP invece durano tra una battaglia e l'altra e si salvano.

I valori semplici sono **record** immutabili con validazione nel costruttore (`Stats`, `Reward`, `Appearance`,
`SaveData`, `LevelUp`); le liste vengono copiate (`List.copyOf`) per non esporre stato modificabile.

## Persistenza

### Cosa si salva

`SaveData` contiene solo i dati minimi per ricostruire la partita:

```json
{
  "name": "Hatapon",
  "heroClass": "warrior",
  "level": 7,
  "exp": 35,
  "stage": 6,
  "gold": 120,
  "potions": 2,
  "usedPp": { "Fendente": 9, "Colpo di Scudo": 4 },
  "skills": ["Fendente", "Rafforzatore", "Colpo di Scudo", "Ripresa"]
}
```

- La classe è salvata per **id** (`warrior`), le mosse per **nome**; al caricamento si ritrovano nel catalogo.
- `usedPp` contiene solo le mosse che non hanno i PP al massimo.
- Le statistiche non si salvano: si ricalcolano da classe e livello.

### Come si salva

```
Game ──► SaveSlot ──► SaveMapper ──► SaveData ──► BackgroundSaver ──► SaveRepository
                      (cosa)                       (in che thread)      (dove e in che formato)
```

1. **`SaveMapper`** trasforma `Hero` + stage in `SaveData` e viceversa.
2. **`BackgroundSaver`** scrive in un thread separato. La fotografia (`SaveData`) è immutabile e scattata prima di
   partire, quindi il gioco può continuare intanto. La scrittura è `synchronized` e i salvataggi sono numerati:
   uno più vecchio non sovrascrive mai uno più recente.
3. **`FileSaveRepository`** scrive prima su un file temporaneo e poi lo sostituisce con una mossa atomica:
   un crash a metà scrittura non corrompe il salvataggio precedente.
4. **`JsonSaveRepository`** sceglie il formato: JSON leggibile, con la libreria Gson.

Il file è `~/.rpg132007/save.json`.

### Robustezza al caricamento

- JSON malformato, campi mancanti o valori fuori dai limiti → `IOException` con un messaggio chiaro, mostrato nel titolo.
- Classe sconosciuta → errore. Mosse sconosciute o non ancora sbloccate → ignorate; se non ne resta nessuna
  si tengono quelle di base.
- PP fuori dai limiti → riportati tra 0 e il massimo della mossa.

Così un salvataggio fatto con una versione precedente del gioco (es. una mossa rinominata) si carica comunque.

### Quando si salva

- **Manualmente**, con SALVA nel menu di fine battaglia.
- **Automaticamente** dopo ogni boss sconfitto.

L'esito ("Partita salvata" o l'errore) compare in alto nella schermata di battaglia.
