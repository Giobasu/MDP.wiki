# Asciipon

Asciipon è un JRPG a turni con grafica in stile ASCII, realizzato in Java 25 con JavaFX.
I personaggi sono presi da **Patapon** (i nemici sono gli Zigoton), mentre le meccaniche sono ispirate ai **Pokémon**:
mosse da imparare e dimenticare, PP, stati alterati, colpi critici.

Il giocatore sceglie un eroe e affronta stage di nemici sempre più forti, con un boss ogni 5 stage.

## Indice

1. [Funzionalità implementate](Funzionalita)
2. [Responsabilità individuate](Responsabilita)
3. [Classi e interfacce](Classi-e-interfacce)
4. [Organizzazione dei dati e persistenza](Dati-e-persistenza)
5. [Come estendere il gioco](Estensibilita)
6. [Dichiarazione di uso di strumenti di AI](Uso-di-AI)

## Struttura del progetto in breve

| Package | Contenuto |
|---|---|
| `core` | Concetti di base condivisi: combattente, statistiche, stati alterati, eventi di battaglia |
| `moves` | Le mosse e i loro effetti |
| `heroes` | L'eroe, le classi giocabili, le mosse conosciute, l'inventario |
| `enemies` | I nemici, i loro tipi e la curva di difficoltà |
| `battle` | Il combattimento a turni |
| `game` | La partita: stage, sentieri, ricompense, testi, salvataggi |
| `save` | Dove e come si scrivono i salvataggi |
| `ui` | L'interfaccia grafica JavaFX |

Le dipendenze vanno in una sola direzione: `ui` → `game` → `battle` / `heroes` / `enemies` → `moves` → `core`,
con `save` usato solo da `game`. Il modello non conosce né JavaFX né il formato dei salvataggi.
