# Come estendere il gioco

Il gioco è pensato per crescere aggiungendo codice nuovo, non modificando quello esistente.
Ecco i meccanismi disponibili, dal più semplice al più ampio.

## Una nuova mossa

Quasi tutte le mosse si scrivono come **dati**, combinando i tipi esistenti:

```java
damage("Lama Gelida", 8, 6, 120, 1, false,
        "Un colpo gelido che abbassa l'attacco nemico.",
        Effect.lower(Stat.ATTACK, 1).and(Effect.inflict(Status.PARALYSIS, 2)))
```

- `DamageMove`: potenza, numero di colpi, se ignora la difesa, effetto secondario.
- `StatusMove`: solo un effetto (potenziamenti, indebolimenti, stati).
- `HealMove`: cura una percentuale degli HP.
- `Effect` si combina con `and`: `raise`, `lower`, `inflict`, `drain`.

Per un comportamento davvero nuovo basta una classe che implementa **`Action`** (o un nuovo `Effect`, che è
un'interfaccia funzionale). `Battle` non va toccata: esegue qualsiasi `Action` e racconta gli eventi che ritorna.

## Una nuova classe giocabile

In `HeroClasses`: un nuovo metodo che crea la `HeroClass` (statistiche, crescita, 7 skill), aggiunto alla lista
`classes`, più lo sprite `.txt` nelle risorse. La schermata di scelta la mostra da sola.
Per caricare le classi da file o da un server basta un'altra implementazione di **`HeroClassCatalog`**.

## Un nuovo nemico o boss

In `EnemyTypes`: un nuovo metodo che crea l'`EnemyType`, aggiunto alla lista `normal` o `bosses`, più lo sprite.
Per un insieme di nemici diverso basta un'altra implementazione di **`EnemyCatalog`** passata a `StageEnemyFactory`.

## Una nuova curva di difficoltà

Un'altra implementazione di **`EnemyFactory`** (es. nemici casuali, stage scritti a mano) passata a `Game`.
I test la usano già per creare nemici finti.

## Un nuovo stato alterato

Una nuova costante di `Status` con i suoi valori (danno per turno, calo d'attacco, probabilità di saltare il turno).
`Battle` e `Combatant` la gestiscono senza modifiche. Il compilatore segnala i punti in cui mancano frase ed etichetta
(`ItalianNarrator`, `Labels`), perché gli `switch` sono esaustivi.

## Un nuovo evento o una nuova lingua

- **Nuova lingua o stile dei testi**: un'altra implementazione di **`GameNarrator`** (es. `EnglishNarrator`).
- **Nuovo evento**: un nuovo `record` in `BattleEvent` o `GameEvent`. Essendo interfacce `sealed`, il compilatore
  indica ogni narratore che deve raccontarlo.

## Un nuovo formato o luogo di salvataggio

- **Nuovo formato su file** (es. XML, binario): una sottoclasse di **`FileSaveRepository`** che implementa solo
  `write` e `read`. File temporaneo e scrittura atomica sono già gestiti.
- **Altro luogo** (database, server): un'altra implementazione di **`SaveRepository`**.

## Una nuova interfaccia grafica

Il modello non dipende da JavaFX. Un'interfaccia diversa (es. da terminale) usa solo `Game`: legge eroe, battaglia e
stage, chiama `playTurn`, `takeRoute`, `learnPendingSkill`, `save`, e mostra i `Message` che riceve.
Il tono di ogni messaggio dice come evidenziarlo, senza imporre colori.

## Nuovi disegni e animazioni

Sprite, logo, pedana e fotogrammi delle animazioni sono file `.txt` nelle risorse: si cambiano senza toccare il codice.
Nei file delle animazioni ogni fotogramma è separato da una riga `---`.

## Dove si collegano le implementazioni

L'unico punto in cui si scelgono le implementazioni concrete è `RpgApp.start`:

```java
game = new Game(new StageEnemyFactory(), heroClasses, JsonSaveRepository.inUserHome(),
        new ItalianNarrator(), new Random());
```

Per usare un'estensione basta cambiare questa riga.
