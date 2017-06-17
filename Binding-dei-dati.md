# Prima di iniziare
In questa pagina presentiamo i vari step da seguire per riuscire ad eliminare tutto il codice inserito nei metodi:
* BuildDataControlLinks
* Customize

# Primi passi nel codice json

Prenderemo come esempio un semplice documento dal nome "Boxes" il cui layout viene definito in una classe derivata da CMasterFormView e contiene:
* alcuni AddLink di campi in testa
* un AddLink di un CTabManager con due tab dialog:
  * la prima CTabDialog, che chiameremo "Collections", ha un body edit
  * la seconda CTabDialog, che chiameremo "Entries", anch'essa ha un body edit

Partiamo dai file json generati al passo precedente con il tool RC2Json-CE.

Il layout del documento "Boxes" veniva descritto nel file UIBoxes.rc dalle seguenti risorse:
* IDD_BOXES: associata alla classe CMasterFormView 
* IDD_BOX_COLLECTIONS: associata alla prima CTabDialog inserita nel CTabManager
* IDD_BOX_ENTRIES: associata alla seconda CTabDialog inserita nel CTabManager

Lo strumento RC2Json ha generato i corrispondenti file in formato .tbjson:
* IDD_BOXES
* IDD_BOX_COLLECTIONS
* IDD_BOX_ENTRIES

Il passaggio al linguaggio json ci permette di sfruttare un linguaggio sintatticamente più ricco. Possiamo arricchire i file generati precedentemente dal tool con specifici tag dedicati alle informazioni che prima gestivamo nel codice C++.

Per iniziare questo lavoro si possono seguire due strade:
1. alla pagina [M4Controls-CE](https://github.com/Microarea/M4Controls-CE) mettiamo a vostra disposizione uno strumento in grado di leggere i vostri file C++. Questo strumento propone un primo arricchimento del file json di partenza con le informazioni ricavate dalla lettura dei sorgenti.
2. potete lavorare su ogni singola risorsa json usando l'editor di Task Builder Studio. Maggiori dettagli li trovate alla pagina [Json Editor](https://github.com/Microarea/MigrazioneMago4/wiki/Json-Editor). Oppure senza usare l'editor, si può lavorare direttamente sul codice json.

# Come descrivere un AddLink in json

Partiamo da un AddLink di un campo di SqlRecord

```Markdown
AddLink
(
	IDC_BOXES_CREATION_DATE,
	RDC(pMasterRecord, f_CreationDate),
	RUNTIME_CLASS(CDateEdit)
);
```

In formato tbjson, questo AddLink si traduce come segue

```Markdown
 {
         "binding" : {
            "datasource" : "DBTBoxes.DataCreazione"
         },
         "type" : "Edit",
         "controlClass" : "DateEdit",
         "width" : 56,
         "height" : 12,
         "id" : "IDC_BOXES_CREATION_DATE",
         "autoHScroll" : true,
         "x" : 362,
         "y" : 24
}
```

Escludiamo i tag che traducono le proprietà già presenti nel formato rc, ci soffermiamo sui tag che ci permettono di eliminare da codice l'istruzione di AddLink:
* "binding"
* "type"
* "controlClass"

## TAG "binding"
Il tag "binding" ci permette di assegnare alla risorsa il suo DataObj attraverso la valorizzazione del suo tag interno "datasource". 

### Binding di un campo di SqlRecord
Quando il DataObj è un campo di un SqlRecord la proprietà "datasource" va valorizzata "NomeDBT.NomeCampo" dove: 
* NomeDTB corrisponde al nome assegnato nel costruttore della propria classe che deriva da DBTMaster o DBTSlaveBuffered
     Nel nostro esempio il nome del DBT è "DBTBoxes";
```
//-----------------------------------------------------------------------------	
DBTBoxes::DBTBoxes
(
	CRuntimeClass*		pClass, 
	CAbstractFormDoc*	pDocument
)
:
DBTMaster (pClass, pDocument, _NS_DBT("DBTBoxes"))
{
}
```
* NomeCampo è il nome del campo definito nello script .sql


### Binding di un membro di classe
Quando il DataObj è un membro di classe, il campo deve essere registrato nel metodo virtuale "OnAttachData" della classe CAbstractFormDoc o di CClientDoc. 
Per la registrazione si possono usare le seguenti macro a seconda del tipo di documento su cui si sta lavorando:
1) DECLARE_VAR_JSON, da usare nelle classe che derivano da CAbstractFormDoc 
2) DECLARE_VAR_JSON_WITH_PREFIX, da usare nelle classe che derivano da CBSP e CClientDoc

Nel primo caso, supponiamo di avere il membro di classe m_Item, nel json aggiungiamo il tag:
```
"binding" : 
{
     "datasource" : "Item"
}
```
dove la stringa "Item" per essere riconosciuta dal codice Json deve essere registrata nel metodo "OnAttachData":

```
void OnAttachData()
{
      DECLARE_VAR_JSON(Item)
}
```

La macro DECLARE_VAR_JSON così definita 
```
#define DECLARE_VAR_JSON(a)       DECLARE_VAR(_T(#a), m_##a)
```
prende come parametro in input il nome del campo dichiarato nel .h senza il prefisso "m_". Questa macro aggiunge ad un array gestito dal framework, l'associazione tra la stringa e il DataObj.


## In presenza di Hot Link
Nel documento quando si esegue l’Attach dell’Hot Link, gli va assegnato un ulteriore parametro corrispondente al nome dell’Hot Link. Come Naming Convention seguiremo la regola di assegnare il nome del campo senza m_p. 
Esempio: Attach(m_pHKLStorage, _T("HKLStorage"));
Per il binding di un hot link, inserire per la proprieta’ DataSource il nome dell’hot link e il nome del campo .sql da mostrare a video.

## Campo descrittivo di un Hot Link
Inserire per la proprietà DataSource il nome assegnato allo step precedente all'istanza dell’Hot Link e il campo descrittivo da usare.



