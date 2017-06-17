Vediamo come descrivere in json un AddLink di un campo di SqlRecord come il seguente:

```Markdown
AddLink
(
	IDC_BOXES_CREATION_DATE,
	RDC(pMasterRecord, f_CreationDate),
	RUNTIME_CLASS(CDateEdit)
);
```

In formato tbjson, si traduce come segue:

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