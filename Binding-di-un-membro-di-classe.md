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

Quando il DataObj è un membro di classe, tale campo deve essere registrato nel metodo virtuale "OnAttachData" della classe che lo dichiara. Per registrazione intendiamo l'assegnazione al DataObj di un codice identificativo di tipo stringa da usare nel file json.
Per poter registrare le proprie variabili si possono usare le seguenti macro:
* DECLARE_VAR_JSON, indicata per i campi dichiarati in derivazioni da "CAbstractFormDoc"
* DECLARE_VAR_JSON_WITH_PREFIX, indicata per i campi dichiarati in derivazioni da "CClientDoc" o "CBusinessServiceProviderObj "

La macro DECLARE_VAR_JSON prende come parametro in input una stringa corrispondente al nome del campo dichiarato nel .h senza il prefisso "m_". 
Questa macro aggiunge ad un array gestito dal framework, l'associazione tra la stringa e il DataObj. In questo modo possiamo riferirci al DataObj attraverso la suddetta stringa.

Nel nostro esempio, per registrare il membro di classe "m_ImageBox", aggiungiamo nel metodo "OnAttachData" di "CAbstractFormDoc" la seguente istruzione: 

```
//-----------------------------------------------------------------------------
BOOL DBoxes::OnAttachData()
{
      DECLARE_VAR_JSON(ImageBox);
      return TRUE;
}
```

È ora possibile descrivere in json il binding tra la risorsa "IDC_DOC_BMP_STATUS_BOX" e il DataObj "m_ImageBox":

```
"binding" : 
{
     "datasource" : "ImageBox"
}
```

La  macro DECLARE_VAR_JSON_WITH_PREFIX ha gli stessi effetti della prima ma prende in input tre parametri:
1) un prefisso di tipo stringa
2) il nome del DataObj senza il prefisso "m_"
3) il puntatore al documento su cui effettuare la registrazione del DataObj che potrà corrispondere a: 
   * m_pServerDocument, quando il DataObj è dichiarato in una classe derivante da "CClientDoc"
   * m_pCallerDoc, quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato sul documento chiamante
   * GetDocument(), quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato in una finestra separata dal documento chiamante

Suggeriamo di usare questa macro nei Client Document e\o BSP per evitare duplicazioni nelle registrazioni delle variabili. L'array delle variabili json contiene le registrazioni di tutti i membri di classe a partire dal server document ad arrivare a tutti i Client Document e BSP. Per questo motivo per evitare conflitti, abbiamo pensato di aggiungere un prefisso alla registrazioni delle variabili definite nei Client Document e BSP.

Prendiamo come esempio un Client Document che chiameremo "CDMyTest" collegato al documento "DBoxes" dell'esempio precedente. Supponiamo che anche qui sia definito il membro di classe:
```
DataStr m_ImageBox;
```
Per evitare problemi di duplicazione del campo "m_ImageBox" di Client Document con la registrazione del campo "m_ImageBox" del Server Document, possiamo usare la macro DECLARE_VAR_JSON_WITH_PREFIX nel seguente modo:
```
//-----------------------------------------------------------------------------
BOOL CDMyTest::OnAttachData()
{	
	DECLARE_VAR_JSON_WITH_PREFIX(_T("CDMyTest"), ImageBox, GetServerDocument());
	return TRUE;
}
```
