Vediamo come descrivere in json la seguente istruzione di AddLink di un Body Edit:

```C++
AddLink
(
	IDC_BOX_COLLECTIONS_BODY_EDIT,
	GetDocument()->m_pDBTBoxCollections,
	RUNTIME_CLASS(CBoxCollectionsBodyEdit),
	NULL,
	_TB("Box Collections")
);
```

In formato tbjson, si traduce come segue:

```Json
{
      "id": "IDC_BOX_COLLECTIONS_BODY_EDIT",
      "type": "BodyEdit",
      "name": "BoxCollections",
      "text": "Body Edit",
      "controlClass": "BodyEdit",
      "binding": {
        "datasource": "DBTBoxCollections"
      },
      "items": [],
      "x": 0,
      "y": 0,
      "width": 500,
      "height": 116
}
```

Quando si deve agganciare alla risorsa grafica un oggetto di tipo Body Edit, la proprietà "datasource" va valorizzata con la stringa: "NomeDBT" dove: 
* NomeDTB corrisponde al nome assegnato nel costruttore della propria classe che deriva da DBTSlaveBuffered
    * Nel nostro esempio il nome del DBT è "DBTBoxCollections":
```
//-----------------------------------------------------------------------------	
DBTBoxCollections::DBTBoxCollections(CRuntimeClass* pClass, CAbstractFormDoc* pDocument)
	:
	DBTSlaveBuffered (
                            pClass, 
                            pDocument, 
                            _NS_DBT("DBTBoxCollections"), 
                            ALLOW_EMPTY_BODY, 
                            CHECK_DUPLICATE_KEY
                         )
{
}
```
