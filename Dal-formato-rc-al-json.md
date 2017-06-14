## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di abbandonare completamente l'uso del formato rc e quindi di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file json vi proponiamo di visitare la pagina [RC2Json-CE](https://github.com/Microarea/RC2Json-CE) che mette a vostra disposizione: 
* la possibilità di scaricare i sorgenti del tool RC2Json per poter generare i file json a partire dai vostri rc. Avrete la possibilità di modificare il codice sorgente per poter adattare questo strumento alle vostre esigenze.
* le linee guida sull'utilizzo dello strumento RC2Json 
* una sezione wiki dedicata alla migrazione ai file con formato hjson e tbjson


## Rimozione dei file hrc e rc

Una volta eseguito il tool RC2Json, troverete tanti nuovi file hjson/tbjson quanti sono i file hrc/rc del vostro progetto. 
Possiamo procedere alla modifica di tutte le inclusioni di file hrc con i loro corrispondenti hjson: sfruttiamo l'azione di *Replace All* per sostituire tutte le occorrenze di .hrc con .hjson. 

L'obiettivo finale sarà quello di sostituire tutte le inclusioni ai file in formato hrc con i loro corrispondenti in hjson:

```Markdown
// #include "UICollectionItems.hrc"
#include "UICollectionItems.hjson"
```

Possiamo infine commentare dai file .rc di progetto tutte le inclusioni ai file di risorse .rc

Per esempio, modifichiamo il file 
Comics\Documents\ComicsDocuments.rc e commentiamo tutte le sue inclusioni agli altri rc:

```
////////////////////////////////////////////////////////////////////////////////
//
// File di risorse .rc specifici del progetto
//
//#include "UICollections.rc"
//#include "UIBoxes.rc"
//#include "UICDLoadBoxInventoryEntries.rc"
//#include "UICDComicsReceipt.rc"
//#include "UIBoxesAutoNumbering.rc"
//#include "UICollectionItems.rc"
```

## Il risultato
Al termine di questa pagina il nostro verticale si presenta come prima con la differenza che al posto dei file rc, vengono ora usati i file json.


