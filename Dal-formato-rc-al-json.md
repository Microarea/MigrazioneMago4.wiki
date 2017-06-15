## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file json vi proponiamo di visitare la pagina [RC2Json-CE](https://github.com/Microarea/RC2Json-CE) che mette a vostra disposizione: 
* la possibilità di utilizzare un tool, da noi chiamato RC2Json, che in questa fase vi tornerà utile per la generazione dei file hjson e tbjson. Per chi fosse interessato a personalizzare questo strumento per adattarlo al meglio alle proprie esigenze, viene data la possibilità di scaricare il codice sorgente.
* le linee guida sull'utilizzo dello strumento RC2Json 
* una sezione wiki dedicata al passaggio al nuovo formato json

## Rimozione dei file hrc e rc

Una volta eseguito il tool RC2Json, troverete tanti nuovi file hjson/tbjson quanti sono i file hrc/rc del vostro progetto. I nomi dei file generati sono gli stessi dei vostri file hrc/rc. 
Procedete ora alla sostituzione delle varie inclusioni dei file hrc con i loro corrispondenti hjson. 

```Markdown
// #include "UICollectionItems.hrc"
#include "UICollectionItems.hjson"
```
Potete sfruttare l'azione di *Replace All* per sostituire tutte le occorrenze di .hrc con .hjson


Entrate in modifica dei vostri file .rc di progetto e commentate tutte le inclusioni agli altri file .rc.

Supponete di avere il file di progetto
"Comics\Documents\ComicsDocuments.rc", si tratta di commentare le sue inclusioni agli altri rc come segue:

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
Arrivati a questo punto, una volta che la compilata va a buon fine, avete il vostro verticale identico a prima anche se le risorse grafiche non vengono più descritte in formato rc ma dai file json creati.


