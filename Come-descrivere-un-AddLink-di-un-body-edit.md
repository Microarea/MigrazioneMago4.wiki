Vediamo come descrivere in json la seguente istruzione di AddLink di un Body Edit:

```Markdown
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

```Markdown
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

         