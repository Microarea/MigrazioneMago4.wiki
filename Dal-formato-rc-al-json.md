# Dal formato rc al json

## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di abbandonare completamente l'uso del formato rc e quindi di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file json vi proponiamo di usare il tool *RC2Json* che potete scaricare alla pagina [RC2Json-CE](https://github.com/Microarea/RC2Json-CE).

Una volta eseguito il tool RC2Json, possiamo sostituire l'uso dei file hrc/rc con i nuovi file hjson/tbjson.
Modificare tutte le inclusioni di file hrc con i loro corrispondenti hjson.

Quindi nel codice una inclusione come questa 
```
#include "UICollectionItems.hrc"
```
deve diventare:
```
#include "UICollectionItems.hjson"
```


