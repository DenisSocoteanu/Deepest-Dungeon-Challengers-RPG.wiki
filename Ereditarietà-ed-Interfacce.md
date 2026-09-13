# Actions
E' attualmente l'unica interfaccia del progetto e descrive le azioni che compiono gli oggetti della classe `Personaggio` all'interno del contesto dell'arena di gioco. I metodi dell'interfaccia sono quelli necessari per poter eseguire le azioni fondamentali in un RPG implementate, spawnare il personaggio, muoversi nella mappa, e registrare i colpi subiti.

## Personaggio
Presenta le informazioni fondamentali a una qualunque entità che occupi la mappa di gioco: il nome, gli hp e le statistiche, la posizione, l'icona ed effetti speciali come sfx o le animazioni basilari.

### Avatar
Estende `Personagio`, e diverge là dove è diverso dagli `Enemy`: i suoi input vengono gestiti dal controller nel livello, può avere un numero di animazioni diverse dal default che vengono chiamate a seconda dell'input, comunica direttamente con la `ScenaLivello` per renderizzare cambiamenti nei dati che interessano al giocatore (come hp o altre statistiche), ha esperienza da acumulare, un livello ed un numero di vittorie che persiste tra i livelli.

### Enemy
Estende Personaggio e diverge là dove il comportamento di un oggetto specifica va definito su misura: ogni volta che esegue un'azione riceve lo stato attuale dell'arena per evitare ostacoli ed eseguire la funziona di pathtracking, ha una lista di possibili azioni da compiere tra cui sceglie casualmente quale eseguire a parimerito di valore, infine comunica verticalmente la sua scelta al livello, che si occupa di eseguirla.

# Altro
## La proprietà transitiva, credo
-AuxType sta ad Auxiliary così come TypeOfAction sta ad Action-
Vale a dire che entrambi gli enumeratori sono nati allo scopo di distinguere come l'oggetto al livello superiore deve interpetare le informazioni di quell'oggetto: è un sistema a mio parere più affidabile e diretto che controllare, ad esempio, la classe dell'oggetto tramite 'instanceof', ed aiuta a tenere il codice più pulito ed evitare l' "iperspecializzazione".