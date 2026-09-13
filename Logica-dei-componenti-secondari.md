## MobSpawner
Una volta che la difficoltà del livello viene decisa casualmente da `Livello`, viene creato un `MobSpawner` con l'unico scopo di resitutire una lista di `Enemy` di cui ogni elemento a sua volta generato casualmente.

La classe ha un valore che rappresenta "la somma della difficoltà dei nemici", proporzionale alla difficoltà del livello. Ogni nemico generato costa un numero arbitrario di punti allo spawner, quindi tendenzialmente un livello facile avrà pochissimi nemici forti, o una quantità decente di nemici deboli, mentre un'arena difficile avrà una quantità generosa di nemici di ogni tipo, con tanti deboli o alcuni difficili.

### Bilanciamento e Scaling
In quanto il costo di un nemico si basa sulla sua difficoltà ed è un numero scelto di libero arbitrio, la difficoltà si può aggiustare cambiando il costo dei nemici: meno costano e, mediamente, più ne verranno selezionati o viceversa. _Il segreto è l'inflazione dei prezzi!_
Infine, per fare in modo che i nemici pongano difficoltà anche ai piani più bassi del dungeon, il livello del giocatore viene usato in vari calcoli che definiscono le statistiche del nemico, come gli **hp** o l'**exp** che forniscono alla morte.

## SaveLoadParser
E' una classe che gestisce esclusivamente la scrittura e la lettura dei file di salvataggio `.json`. Mentre la funziona di lettura può essere accessa esclusivamente dalla "Galleria degli eroi" (lista dei salvataggi), la scrittura è eseguita dall'interno del `Livello`.

### Estensione
Ho scelto `.json` come estensione dei file di salvataggio semplicemente a causa della libreria facile e intuitiva che ho incrociato in rete durante la mia ricerca.

### Funzione
Al metodo *writeSave()* viene passato l'intero `Avatar` da cui il parser prende i dati e li scrive in un `JSONObject`, valore per valore accanto alla chiave omonima alla variabile in `Avatar`.
Inversamente, *loadSave()* recupera manualmente ogni valore inserito nel file, li deposita in delle variabili temporanee e passa quelle come valori ad un costruttore di `Avatar`, che è il risultato che ritorna quando viene chiamato. 

### Sccelta dei dati
La libreria utilizzata offre l'interessante libertà di contenere più dati all'interno di `JSONArray`, che permetterebbero di salvare quindi, per esempio, l'ultimo livello generato per il giocare al suo più recente stato, impedendo tattiche di "savescamming", o addirittura un'intera cronologia dei livelli affrontati (com'era stato inizialmente ideato nella fase di brainstorming del progetto!) ma alla fine ho optato per abbandonare queste idea, al fine di evitare il bloating del sistema di salvataggio: ritengo che aggiunga complessità marginalmente inutile al sistema.

## I menù
Al contrario della scena principale del gioco, `Livello`, che vede le sue caratteristiche grafiche descritte in `ScenaLivello`, le due pagine più semplici da implementare che non richiedono meccanismi complessi, rispettivamente `MainMenu` e `HeroGallery` sono entrambe completamente autocontenute nella loro rispettiva classe, entrambe composte da un'unica scena che gestisce sia l'aspetto grafico- composto da una quantità minima di parti mobili e pulsanti- che la logica dietro.

# Streamline dei metodi di comunicazione
Sono state prese molte misure per permettere un lavoro fluido ed una comunicazione liscia tra i vari livelli del progetto, molti problemi sono stati risolti grazie all'introduzione delle seguenti classi "ausiliarie", che permettono di raggruppare molti dati in pacchetti facili da trasferire e poi interpretare.

## Action
E' l'oggetto con cui le entità- per ora `Avatar` ed `Enemy`- comunicano con tra di loro e con le altre componenti del progetto, similmente a come comunicavano i primi telefoni a filo, anche se l'ispirazione principale sono stati i pacchetti di dati, in quanto è composto da un 'header' che contiene l'ID del mittente **masterID** ed il destinatario **actor**, ed il carico dei dati: la cella di destinazione, il tipo di azione, e tutti gli altri dati possibilmente rilevanti.

### Funzione
Una volta decisa l'azione da intraprendere, un'entità genera una `Action` che ritorna al livello superiore, coincidentalmente, `Livello`. Viene letta la `TypeOfAction` del "pacchetto dati" e l'interprete- il metodo **ExecuteTurn** della classe `Livello`- cambia a seconda.

## XYVector
E' un oggetto nato dalla necessità di facilitare la comunicazione tra i vari livelli e vari punti dello stesso livello. Fa poco, in quanto contiene semplicemente due (2) valori integer, i getter/setter ed un metodo che ritorna una stringa "x,y", servita esclusivamente nella fase di debugging, ma ha permesso di scaricare responsabilità dagli oggetti `Avatar` ed `Enemy`, ed ha permesso di sviluppare `Auxiliary`, avendo ordinato la confusione di altri oggetti. E' un oggetto definito tardi nel progetto, e si può vedere da come alcune funzioni ricevono ancora valori **x**,**y** individualmente, specialmente quelle di `ScenaLivello`.

## Auxiliary
Ha molte caratteristiche in comune con gli altri due oggetti "fisici" del gioco, `Avatar` ed `Enemy`, questo è dato principalmente dal fatto che anche`Auxiliary` estenda `Personaggio`: come le altre due classi, un oggetto di questa classe esiste solo nei confini dell'arena ed ha bisogno di muoversi ed eseguire altre azioni al suo interno, ma dove cambia è che non occupa lo spazio della sua cella.

`Auxiliary` è una classe che viene usata per creare oggetti che si attaccano sopra quelli fisici: un'animazione, il quadro di selezione di un bersaglio o una barra della vita. Quando viene rimossa un'entità dall'arena si porta via tutto quello che occupava la sua cella e la lascia vuota, mentre gli aux possono essere gestiti separatamente.

# Scalabilità?
Il progetto ha delle fondazioni molto solide su cui poter espandere qualunque aspetto del gameplay:
- Un nuovo tipo di nemico può essere facilmente aggiunto cambiando alcuni parametri della logica di pathtracking, o aggiungendo voci uniche a `LevelDifficulty`(che attualmente sta venendo usato come termine ombrello per definire la difficoltà sia di mostri che dello stage): Attacchi a distanza possono essere aggiunti cambiando il threshold della distanza a cui un nemico possa attaccare, o nuove animazione possono essere aggiunte creando nuovi `Auxiliary'.
- Qualunque azione può essere comunicata verticalmente al `Livello` e per ogni nuova necessità un nuovo costruttore di `Action` può essere definito, e lo stesso è valido per progettare nuove azioni più complesse. 
- Nuovi tipi di ostacoli possono essere creati come estensione di `Personaggio`- l'oggetto che occupa la cella di memoria nel dungeon- o anche ricompense, casse, o obiettivi alternativi per il livello, come delle scale da raggiungere o una bandiera da trasportare dal punto A a B.
- `Avatar` stesso, la classe dell'oggetto che controlliamo, può essere ulteriormente estesa per produrre nuovi tipi di gameplay: cambiando l'icona e valori come STR, DEX, HP, maxHP e offrendo abilità uniche si possono creare nuove classi per il giocare da provare, come un brawler, un arciere, un tank o uno skirmisher.
