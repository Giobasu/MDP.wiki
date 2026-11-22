# Funzionalità implementate

## Schermate

- **Titolo**: nuova partita, carica partita, esci. Logo e spada sono disegni ASCII.
- **Scelta dell'eroe**: tre classi (Guerriero, Arciere, Lanciere) con descrizione, sprite e nome personalizzabile.
- **Battaglia**: interfaccia in stile JRPG classico, interamente in ASCII: nemico in alto a destra, eroe in basso
  a sinistra, riquadri con bordi `+---+`, barre `HP [#####.....]`, testo che si scrive una lettera alla volta.
  Si gioca con tastiera (frecce + Invio/Z, Esc/X per tornare indietro) o con il mouse.

## Combattimento a turni

- Menu **LOTTA / ZAINO / STATO / FUGA**. In ogni turno agisce prima l'eroe, poi il nemico, poi si applicano
  gli effetti degli stati alterati.
- **Danno**: la difesa riduce il danno in proporzione (con difesa 40 il danno si dimezza), quindi non lo azzera mai.
  Alcune mosse (*perforanti*) ignorano la difesa.
- **Colpi critici**: ogni mossa offensiva, di eroi e nemici, ha il 6% di probabilità di fare il 50% di danni in più.
- **Modificatori** di attacco e difesa, da -6 a +6 (ogni livello vale il 25%), che durano fino a fine battaglia.
- **Stati alterati**, uno alla volta, per un certo numero di turni:

  | Stato | Effetto |
  |---|---|
  | Veleno | perde il 6% degli HP massimi a fine turno |
  | Bruciatura | perde il 5% degli HP massimi a fine turno e ha il 75% dell'attacco |
  | Paralisi | 30% di probabilità di saltare il turno |
  | Sonno | salta sempre il turno; i boss non si addormentano |

- **Nemici**: attaccano normalmente e ogni N turni usano la loro mossa speciale (colpi multipli, veleno,
  colpi perforanti, indebolimenti).
- **Animazioni**: ingresso degli sprite, slancio di chi attacca, fotogrammi ASCII sul bersaglio, lampeggio
  e scossone di chi viene colpito, caduta del combattente sconfitto, barre HP che scorrono.

## Mosse e crescita dell'eroe (stile Pokémon)

- Ogni classe ha **7 mosse** che si sbloccano salendo di livello: attacchi, colpi multipli, mosse perforanti,
  veleno, bruciatura, paralisi, sonno, risucchio di HP, cure, potenziamenti e indebolimenti.
- L'eroe ne conosce **al massimo 4**: quando se ne sblocca un'altra bisogna dimenticarne una o rinunciare.
- Ogni mossa ha dei **PP** (usi disponibili) che *non* si ricaricano tra una battaglia e l'altra: tornano al massimo
  solo dopo un boss, dopo una sconfitta o alla fonte. L'attacco base non ha PP.
- **EXP e livelli**: per passare dal livello n al successivo servono 20·n EXP; le statistiche crescono a ogni livello.
- La schermata **STATO** mostra statistiche, mosse conosciute con i PP e mosse ancora da sbloccare.

## Progressione della partita

- Stage sempre più difficili, con un **boss ogni 5 stage**; finiti i tipi di nemico si ricomincia con statistiche più alte.
- Dopo ogni vittoria il **sentiero si divide**:
  - *Sentiero*: nemico normale;
  - *Sentiero élite*: nemico più forte, EXP e oro doppi;
  - *Fonte*: ricarica i PP e avanza di uno stage senza combattere (non due volte di fila).
  Prima dei boss la strada è una sola.
- **Sconfitta**: si tiene metà dell'EXP, si ricaricano i PP e si riprova lo stesso stage (non si resta mai bloccati).
- **Oro e pozioni**: le vittorie danno oro; tra una battaglia e l'altra si comprano pozioni (30 oro, curano il 50% degli HP).

## Salvataggio

- **Salvataggio manuale** dal menu di fine battaglia e **automatico dopo ogni boss**.
- Il salvataggio avviene in un **thread separato**, così l'interfaccia non si blocca; l'esito compare in alto.
- Si salvano eroe, livello, EXP, stage, oro, pozioni, mosse conosciute e PP rimasti
  (dettagli in [Organizzazione dei dati e persistenza](Dati-e-persistenza)).
