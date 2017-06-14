# Dal formato rc al json

## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di abbandonare completamente l'uso del formato rc e quindi di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file hjson e tbjson vi proponiamo di visitare la pagina [RC2Json-CE] https://github.com/Microarea/RC2Json-CE) che mette a vostra disposizione: 
* la possibilità di scaricare i sorgenti in modo da poter eseguire e anche personalizzare RC2Json sulla base delle vostre esigenze
* le linee guida sul suo utilizzo
* una sezione wiki dedicata alla migrazione ai file json

Una volta eseguito il tool RC2Json, abbiamo tanti file hjson/tbjson quanti sono i file hrc/rc del vostro progetto con lo stesso nome. Possiamo ora passare a modificare tutte le inclusioni di file hrc con i loro corrispondenti hjson: sfruttiamo l'azione di Replace All per sostituire tutte le occorrenze di .hrc con .hjson. 

L'obiettivo finale è di sostituire tutte le inclusioni come la seguente 
```
#include "UICollectionItems.hrc"
```
in:
```
#include "UICollectionItems.hjson"
```


