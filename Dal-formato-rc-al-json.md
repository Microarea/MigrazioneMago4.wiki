# Dal formato rc al json

## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di abbandonare completamente l'uso del formato rc e quindi di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file json vi proponiamo di usare il tool RC2Json che potete scaricare alla pagina [RC2Json-CE](https://github.com/Microarea/RC2Json-CE).

In questo esempio ci riferiremo alla cartella di installazione dell’ambiente di sviluppo TaskBuilder Studio con il nome di cartella c:\dev4 e a titolo di esempio il nome del nostro verticale sarà MyProject.

Eseguiamo il tool RC2Json fornendogli come parametri la stringa "/rc" seguita dal path del proprio verticale. Nel nostro caso quindi: 
***
/rc C:\dev4\Standard\Applications\MyProject
___

