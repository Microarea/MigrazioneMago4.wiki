# Prima di iniziare
In questa pagina presentiamo i vari step da seguire per riuscire ad eliminare tutto il codice inserito nei metodi:
* BuildDataControlLinks
* Customize


Prenderemo come esempio un semplice documento dal nome "Boxes" definito in una classe CMasterFormView contenente:
* alcuni campi in testa
* un tabber con due tab dialog:
  * la prima, che chiameremo "Collections", con un body edit
  * la seconda, che chiameremo "Entries", anch'essa con un body edit

# Binding

Premessa: in questa sezione non vogliamo assolutamente stravolgere il layout che avete impostato alla vostra finestra. Ma dovrete tenere presente la seguente differenza tra Mago.net e Mago4: tutti gli AddLink dovranno essere descritti in json all'interno di risorse grafiche di tipo "Tile". 

L'interfaccia utente del documento "Boxes" veniva descritta in Mago.net nel file UIBoxes.rc contenente le descrizioni delle seguenti risorse:
* IDD_BOXES: associata alla classe CMasterFormView 
* IDD_BOX_COLLECTIONS: associata alla prima CTabDialog del CTabManager
* IDD_BOX_ENTRIES: associata alla seconda CTabDialog del nel CTabManager

Lo strumento RC2Json ha generato gli equivalenti file in formato .tbjson:
* IDD_BOXES
* IDD_BOX_COLLECTIONS
* IDD_BOX_ENTRIES

Il passaggio al linguaggio json ci permette di poter sfruttare un linguaggio sintatticamente più ricco dove potremo arricchire la descrizione di ogni control con i dati che prima inserivamo nelle classi C++ nei metodi di BuildDataControlLinks e Customize.

Quindi iniziamo a vedere un piccolo esempio di come migrare un semplice AddLink come il seguente:

```Markdown
AddLink
	(
		IDC_BOXES_CREATION_DATE,
		RDC(pMasterRecord, f_CreationDate),
		RUNTIME_CLASS(CDateEdit)
	);
```

Nel formato tbjson diventa

```Markdown
 {
         "autoHScroll" : true,
         "binding" : {
            "datasource" : "DBTBoxes.DataCreazione"
         },
         "controlClass" : "DateEdit",
         "width" : 56,
         "height" : 12,
         "id" : "IDC_BOXES_CREATION_DATE",
         "type" : "Edit",
         "x" : 362,
         "y" : 24
}
```

Possiamo notare il tag "binding" che ci permette di gestire il binding del dato. Il tag "datasource" può essere valorizzato nei seguenti modi:

