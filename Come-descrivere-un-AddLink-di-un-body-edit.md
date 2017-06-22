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
           "text": "Body Edit",
           "x": 0,
           "y": 0,
           "width": 500,
           "height": 116,
           "controlClass": "BodyEdit",
           "name": "BoxCollections",
           "binding": {
              "datasource": "DBTBoxCollections"
           }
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

Una volta valorizzato il tag "datasource", tutte le colonne che inserirete nel vostro Body Edit erediteranno il nome del DBT. In questo modo non dovrete replicare il nome del DBT per tutte le colonne che volete visualizzare in griglia, per loro basterà indicare il nome SQL del campo.

Per aggiungere le colonne al Body Edit, dobbiamo definire il tag "items". 
Questo tag corrisponde ad una lista di oggetti, infatti il suo contenuto deve essere racchiuso tra parentesi quadre []. Il contenuto di questa lista sarà la descrizione di tutti i DataObj che volete visualizzare come colonne di griglia.

Nel nostro esempio, completeremo la descrizione del Body Edit vista in precedenza aggiungendo il tag "items" con la lista delle colonne:

```Json
{
           "id": "IDC_BOX_COLLECTIONS_BODY_EDIT",
           "type": "BodyEdit",
           "text": "Body Edit",
           "x": 0,
           "y": 0,
           "width": 500,
           "height": 116,
           "controlClass": "BodyEdit",
           "name": "BoxCollections",
           "binding": {
              "datasource": "DBTBoxCollections"
           },
           "items": [
           {
                "type": "ColTitle",
                "controlClass": "StringEdit",
                "id": "IDC_BOX_COLLECTIONS_COLLECTION",
                "text": "Collezione",
                "name": "Collection",
                "binding": {
                        "datasource": "Collezione",
                        "hotLink": "HKLCollections",
                        "hotLinkNS": "Comics.Comics.Dbl.Collections",
                        "mustExistData": true,
                        "enableAddOnFly": false
                            }
           },
           {
                "type": "ColTitle",
                "controlClass": "StringStatic",
                "id": "IDC_BOX_COLLECTIONS_COLLECTION_DESCRI",
                "text": "Descrizione Collezione",
                "name": "CollectionDescription",
                "binding": {
                        "datasource": "HKLCollections.Collezione"
                },
                "chars": 64,
                "rows": 2
           }
           ]
 }
```