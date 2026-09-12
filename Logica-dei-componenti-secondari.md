## MobSpawner

## SaveLoadParser

### Estensione

### Funzione

### Sccelta dei dati

## Streamline dei metodi di comunicazione
Sono state prese molte misure per permettere un lavoro fluido ed una comunicazione liscia tra i vari livelli del progetto, molti problemi sono stati risolti grazie all'introduzione delle seguenti classi "ausiliarie", che permettono di raggruppare molti dati in pacchetti facili da trasferire e poi interpretare.

### Action
E' l'oggetto con cui le entità- per ora `Avatar` ed `Enemy`- comunicano con tra di loro e con le altre componenti del progetto, similmente a come comunicavano i primi telefoni a filo, anche se l'ispirazione principale sono stati i pacchetti di dati, in quanto è composto da un 'header' che contiene l'ID del mittente **masterID** ed il destinatario **actor**, ed il carico dei dati: la cella di destinazione, il tipo di azione, e tutti gli altri dati possibilmente rilevanti.
#### Funzione
Una volta decisa l'azione da intraprendere, un'entità genera una `Action` che ritorna al livello superiore, coincidentalmente, `Livello`. Viene letta la `TypeOfAction` del "pacchetto dati" e l'interprete- il metodo **ExecuteTurn** della classe `Livello`- cambia a seconda.

### XYVector
E' un oggetto nato dalla necessità di facilitare la comunicazione tra i vari livelli e vari punti dello stesso livello. Fa poco, in quanto contiene semplicemente due (2) valori integer, i getter/setter ed un metodo che ritorna una stringa "x,y", servita esclusivamente nella fase di debugging, ma ha permesso di scaricare responsabilità dagli oggetti `Avatar` ed `Enemy`, ed ha permesso di sviluppare `Auxiliary`, avendo ordinato la confusione di altri oggetti. E' un oggetto definito tardi nel progetto, e si può vedere da come alcune funzioni ricevono ancora valori **x**,**y** individualmente, specialmente quelle di `ScenaLivello`.

### Auxiliary
Ha molte caratteristiche in comune con gli altri due oggetti "fisici" del gioco, `Avatar` ed `Enemy`, questo è dato principalmente dal fatto che anche`Auxiliary` estenda `Personaggio`: come le altre due classi, un oggetto di questa classe esiste solo nei confini dell'arena ed ha bisogno di muoversi ed eseguire altre azioni al suo interno, ma dove cambia è che non occupa lo spazio della sua cella.

`Auxiliary` è una classe che viene usata per creare oggetti che si attaccano sopra quelli fisici: un'animazione, il quadro di selezione di un bersaglio o una barra della vita. Quando viene rimossa un'entità dall'arena si porta via tutto quello che occupava la sua cella e la lascia vuota, mentre gli aux possono essere gestiti separatamente.

## Scalabilità?
Il progetto ha delle fondazioni molto solide su cui poter espandere qualunque aspetto del gameplay:
- Un nuovo tipo di nemico può essere facilmente aggiunto cambiando alcuni parametri della logica di pathtracking, o aggiungendo voci uniche a `LevelDifficulty`(che attualmente sta venendo usato come termine ombrello per definire la difficoltà sia di mostri che dello stage): Attacchi a distanza possono essere aggiunti cambiando il threshold della distanza a cui un nemico possono attaccare, o nuove animazione possono essere aggiunte creando nuovi `Auxiliary'.
- Qualunque azione può essere comunicata verticalmente al `Livello` e per ogni nuova necessità un nuovo costruttore di `Action` può essere definito, e lo stesso è valido per progettare nuove azioni più complesse. 
- Nuovi tipi di ostacoli possono essere creati come estensione di `Personaggio`- l'oggetto che occupa la cella di memoria nel dungeon- o anche ricompense, casse, o obiettivi alternativi per il livello, come delle scale da raggiungere o una bandiera da trasportare dal punto A a B.
