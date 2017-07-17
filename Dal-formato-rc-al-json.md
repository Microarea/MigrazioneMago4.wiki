## Prima di iniziare

In questa pagina presentiamo il passaggio dai file in formato rc al formato json. 
Il nostro obiettivo è quello di rimuovere tutti i file con estensione hrc e rc in favore dei corrispondenti formati hjson e tbjson.

## Generazione dei file json

Per la generazione dei file json vi proponiamo di visitare la pagina [RC2Json-CE](https://github.com/Microarea/RC2Json-CE) che mette a vostra disposizione: 
* la possibilità di utilizzare un apposito strumento, da noi chiamato RC2Json, che in questa fase vi tornerà utile per la generazione dei file hjson e tbjson. Per chi fosse interessato a personalizzare questo strumento per adattarlo al meglio alle proprie esigenze, viene data la possibilità di scaricare il codice sorgente.
* le linee guida sull'utilizzo dello strumento RC2Json 
* una sezione wiki dedicata al passaggio al nuovo formato json

Il tool RC2Json può essere eseguito da Command Line oppure da Visual Studio. 

Il progetto di riferimento è l'applicazione "Comics" salvata in locale in "C:\Development\Standard\Applications\Comics".

### Da Prompt dei comandi

1) Aprire il Prompt dei comandi
2) Posizionarsi nella cartella dove si trova l'eseguibile RC2Json-CE
3) Eseguire il comando: RC2Json-CE /rc [path della propria solution]

Nel nostro esempio, scriveremo il seguente comando:
```
RC2Json-CE /rc C:\Development\Standard\Applications\Comics
```

### Da Visual Studio

1) Aprire e compilare la solution RC2Json-CE da Visual Studio
2) Aggiungere i seguenti parametri di esecuzione per la generazione dei file json:
   * /rc
   * path della vostra solution

Nel nostro esempio, scriveremo i seguenti parametri:
```
/rc C:\Development\Standard\Applications\Comics
```

[[screenshots/rc2jsonParametri.png]]


## Rimozione dei file hrc e rc

Una volta eseguito il tool RC2Json, troverete tanti nuovi file hjson/tbjson quanti sono i file hrc/rc del vostro progetto. I nomi dei file generati sono gli stessi dei vostri file hrc/rc. 
Procedete ora alla sostituzione delle varie inclusioni dei file con formato ".hrc" con i loro corrispondenti ".hjson".

```Markdown
// #include "UICollectionItems.hrc"
#include "UICollectionItems.hjson"
```
Potete sfruttare l'azione di *Replace All* per sostituire tutte le occorrenze di ".hrc" con ".hjson" in tutti i file con estensione ".h" e ".cpp". 

Entrate in modifica dei vostri file .rc di progetto e commentate tutte le inclusioni agli altri file ".rc".
Supponete di avere il file di progetto
"Comics\Documents\ComicsDocuments.rc", commentate tutte le inclusioni agli altri rc come segue:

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

Infine compilate ed eseguite il programma.

## Il risultato
Arrivati a questo punto, il vostro verticale si presenta come prima. Le risorse però non sono più descritte dai file "rc" ma dai file json generati con lo strumento RC2Json. 

Potreste a questo punto eliminare i vostri file con formato rc e hrc.

Proseguite alla pagina [[Outline documento]].