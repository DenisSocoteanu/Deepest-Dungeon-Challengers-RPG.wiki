## MobSpawner

## SaveLoadParser

### Estensione

### Funzione

### Sccelta dei dati

## Streamline dei metodi di comunicazione

### Action
E' 

### XYVector

### Auxiliary

## Scalabilità?
Il progetto ha delle fondazioni molto solide su cui poter espandere qualunque aspetto del gameplay:
- Un nuovo tipo di nemico può essere facilmente aggiunto cambiando alcuni parametri della logica di pathtracking, o aggiungendo voci uniche a `LevelDifficulty`(che attualmente sta venendo usato come termine ombrello per definire la difficoltà sia di mostri che dello stage): Attacchi a distanza possono essere aggiunti cambiando il threshold della distanza a cui un nemico possono attaccare, o nuove animazione possono essere aggiunte creando nuovi `Auxiliary'.
- Qualunque azione può essere comunicata verticalmente al `Livello` e per ogni nuova necessità un nuovo costruttore di `Action` può essere definito, e lo stesso è valido per progettare nuove azioni più complesse. 
- Nuovi tipi di ostacoli possono essere creati come estensione di `Personaggio`- l'oggetto che occupa la cella di memoria nel dungeon- o anche ricompense, casse, o obiettivi alternativi per il livello, come delle scale da raggiungere o una bandiera da trasportare dal punto A a B.
