## Livello
E' la classe che racchiude la maggior parte della logica del gameplay. Contiene la `ScenaLivello`- l'oggetto responsabile dell'intero aspetto grafico del progetto-, l'`Avatar` che rappresento il personaggio interpretato dal giocatore, il controller in mano al giocatore, l'arena in cui si muovono i vari personaggi e la lista degli `Enemy`. Quando due elementi comunicano tra di loro, lo fanno passando per il livello.

### Processo
#### Costruttore
Appena viene generato il livello, viene scelto il livello di difficoltà, crea un'arena adeguata e gestisce la musica in background diversamente, dipendentemente dal livello di gioco, creando la `ScenaLivello`. Infine, viene inizializzato l' 'eroe' e viene popolata la lista dell'iniziativa.

#### SpawnEntity vs SummonEntity
Il primo metodo assegna a un entità la sua posizione all'interno dei confini dell'arena di gioco- per ora eseguito in maniera casuale- mentre l'altra li "evoca", popolandone l'arena con l'`Avatar` e gli `Enemy`.

#### GameStart
E' la funzione che fa partire il gioco, creando un controller per il giocatore: questo è il primo nell'ordine di iniziativa perchè qualunque azione verrà presa da altre entità, lo stato di inizio del gioco sarà comunque quello con da cui il giocatore può muoversi. Una volta che il player avrà esaurito le sue **ActionsPerTurn**, verrà il turno dei nemici, e la danza continua finchè il giocatore non supera il livello o perde la sfida.

#### il Controller
Il controller segue una logica a più strati: prima esengue un check per capire che entità guidare, l'`Avatar` o l'entità che il giocare può "evocare", il **target**, in quanto seguono due logiche separate e compiono azioni diverse.
Successivamente prende qualunque sia l'input fornito dal giocatore si traduca in un'azione eseguibile, in tal caso la esegue al costo di una risorsa: una azione.

## ScenaLivello
E' una classe "passiva" sullo stesso ..livello di `Livello`, che si occupa di tutto l'aspetto grafico del gioco, esegue azioni esclusivamente su richiesta di altre classi, popola la finestra di gioco (di cui ne definisce le dimensione e le regole) e aggiorna la UI con le informazioni fornite da altre classi. E' inoltre l'unica classe ad interagire con un oggetto diverso da `Livello`, vale a dire Avatar.


## Avatar
Estende la classe astratta `Personaggio` e implementa quindi i metodi dell'interfaccia `Actions`. Contiene quindi tutte le informazioni fondamentali per potersi muovere all'interno dell'**arena** del `Livello`. Riceve istruzioni principalmente dal controller ed interagisce con altri oggetti tramite istanze della classe Action, fatta eccezione per la `ScenaLivello`, con cui comunica direttamente per fornire alla scena dettagli dello stato del giocatore, come l' **exp**, gli **hp** o le statistiche di **STR** o **DEX**, o generando la finestra di `lvlUpPopUp`: in quanto non coinvolge in alcun modo una funzione del `Livello`.

## Enemy
A parte le funzioni che condivide con `Personaggio` e `Avatar`, questa classe ha un'intera funzione di pathtracking definita per fargli decidere quali azioni prendere.

### Pathtracking e scelta delle azioni
Il nemico calcola la "distanza assoluta" dal bersaglio, che gli viene fornito quando è il suo turno di agire. Viene calcolata tramite la differenza tra la sua posizione e quella del bersaglio.
<img width="783" height="351" alt="image_2026-09-13_174935651" src="https://github.com/user-attachments/assets/3179241e-423f-4276-97c7-11b1cbb65c2f" />

Questo valore è pari a quanti movimenti da 1 casella ha da compiere per raggiungere la posizione del bersaglio, quindi la sua area di movimento è simile a quella di- ad esempio- i personaggi di un gioco della saga di Fire Emblem.
<<img width="750" height="682" alt="image" src="https://github.com/user-attachments/assets/7a41bf5b-0ca8-49b7-9ab1-6ce4046b7442" />>

In base al risultato sceglie poi quale azione eseguire: se il bersaglio è in gittata (distanza = 1) allora aggiungerà ad una lista di possibili azioni da eseguire, un attacco, altrimenti aggiungerà un'azione di movimento che riduca la distanza dal bersaglio.
Infine, se ha più di un'azione disponibile tra cui scegliere, le prenderà una a caso (questo metodo garantisce che non si incastri su un altro nemico se la sua casella di movimento preferita è già occupata).