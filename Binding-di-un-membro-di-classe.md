Vediamo come descrivere in json un AddLink di un membro di classe come il seguente:

```Markdown
AddLink
(
	IDC_DOC_BMP_STATUS_BOX,
	_NS_LNK("ImgOk"),
	SDC(m_ImageBox),
	RUNTIME_CLASS(CPictureStatic)
);
```

In formato tbjson, si traduce come segue:

```Markdown
{
         "binding" : {
            "datasource" : "ImageBox"
         },
         "type" : "Label",
         "controlClass" : "PictureStatic",
         "bitmap" : true,
         "group" : true,
         "id" : "IDC_DOC_BMP_STATUS_BOX",
         "width" : 11,
         "height" : 12,
         "x" : 76,
         "y" : 23
}
```

Quando il DataObj è un membro di classe, tale campo deve essere registrato nel metodo virtuale "OnAttachData" della classe in cui viene dichiarato. La registrazione consiste nell'assegnazione di un codice univoco di tipo stringa con il quale identificare il corrispondente DataObj all'interno del file json. 
Per poter registrare il proprio DataObj si possono usare le seguenti macro:
1) DECLARE_VAR_JSON, richiamabile nelle classi che derivano da CAbstractFormDoc
2) DECLARE_VAR_JSON_WITH_PREFIX, richiamabile nelle classi che derivano da CBSP e CClientDoc

Tornando al nostro esempio, per registrare il membro di classe "m_ImageBox", aggiungiamo nel metodo "OnAttachData" di "CAbstractFormDoc" la seguente istruzione: 

```
//-----------------------------------------------------------------------------
BOOL DBoxes::OnAttachData()
{
      DECLARE_VAR_JSON(ImageBox);
      return TRUE;
}
```

In questo modo possiamo aggiungere in json il binding con questo DataObj:

```
"binding" : 
{
     "datasource" : "ImageBox"
}
```

La macro DECLARE_VAR_JSON prende come parametro in input il nome del campo dichiarato nel .h senza il prefisso "m_". Questa macro aggiunge ad un array gestito dal framework, l'associazione tra la stringa e il DataObj.

La seconda macro DECLARE_VAR_JSON_WITH_PREFIX ha gli stessi effetti della prima ma prende in input tre parametri:
1) una stringa che verrà concatenata al nome del DataObj
2) il nome del DataObj senza il prefisso "m_"
3) il puntatore al documento su cui effettuare la registrazione del DataObj che potrà corrispondere a: 
   * m_pServerDocument, quando il DataObj è dichiarato in una classe derivante da "CClientDoc"
   * m_pCallerDoc, quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato sul documento chiamante
   * GetDocument(), quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato in una finestra separata dal documento chiamante

Vediamo qui un esempio d'uso della seconda macro DECLARE_VAR_JSON_WITH_PREFIX nel caso di un Client Document di esempio "CDMyTest":

```
//-----------------------------------------------------------------------------
BOOL CDMyTest::OnAttachData()
{	
	DECLARE_VAR_JSON_WITH_PREFIX(_T("CDMyTest"), ImageBox, GetServerDocument());
	return TRUE;
}
```

