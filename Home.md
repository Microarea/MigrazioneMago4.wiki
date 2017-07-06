# Migrazione da TB.net a TB Studio
In queste pagine affronteremo le modifiche necessarie a portare le applicazioni realizzate con TaskBuilder.net nell’ambiente di Task Builder Studio.  
È importante sottolineare che molto del codice della logica di business rimarrà uguale, poiché il prodotto Mago4 è stato ridisegnato e reingegnerizzato quasi esclusivamente nella sua interfaccia grafica. Le modifiche comunque necessarie ai progetti e a quest’ultima parte impediscono di condividere il codice tra i due ambienti, pertanto le due basi sorgenti saranno differenti.
## Prima di iniziare
Prima di proseguire, è necessario scaricare l’ambiente TaskBuilder Studio e installare e compilare i sorgenti del prodotto Mago4 in una nuova cartella di installazione della vostra postazione di lavoro. L’installazione dei sorgenti e la struttura delle cartelle del prodotto Mago4 è rimasta la stessa della versione Mago.Net.

Per brevità, in questo documento ci riferiremo alla cartella di installazione dell’ambiente di sviluppo TaskBuilder.Net con il nome di cartella `c:\dev3`, mentre ci riferiremo l’ambiente di sviluppo TaskBuilder Studio con il nome di cartella `c:\dev4`.

Per prima cosa copiate la cartella di applicazione che desiderate migrare dall’ambiente di sviluppo TaskBuilder.Net
```` 
c:\dev3\Standard\Applications\<MyApp>
````
alla cartella nell’ambiente TaskBuilder Studio
````
c:\dev4\Standard\Applications\<MyApp>
````

## Come effettuare la migrazione
I passi di migrazione da seguire sono:
1. Migrazione solutions  
   La migrazione delle solutions consiste nel passaggio a Visual Studio 2017 e all’adattamento del proprio codice sorgente ad alcune modifiche introdotte in TaskBuilder Studio e nei sorgenti di ERP.

    1. [[Configurazione ambiente di sviluppo]]
    1. [[Passaggio a VS 2017|Passaggio a Visual Studio 2017]]
    1. [[Modifiche al codice sorgente]]
1. [[Migrazione ai file json]]
    1. [[Dal formato rc al json|Dal formato rc al json]]
    1. [[Outline documento|Outline documento]]
    1. [[Binding dei dati|Binding dei dati]]
1. Revisione UX
    1. [[Concetti generali|Concetti generali sulla gestione del Layout]]* 
