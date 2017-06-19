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
Per poter registrare il proprio DataObj si possono usare le seguenti macro:
1) DECLARE_VAR_JSON
2) DECLARE_VAR_JSON_WITH_PREFIX

Nel nostro esempio, per registrare il membro di classe "m_ImageBox", aggiungiamo nel metodo "OnAttachData" di "CAbstractFormDoc" la seguente istruzione: 

```
//-----------------------------------------------------------------------------
BOOL DBoxes::OnAttachData()
{
      DECLARE_VAR_JSON(ImageBox);
      return TRUE;
}
```

In questo modo ora è possibile descrivere in json il binding tra la risorsa e il DataObj "m_ImageBox":

```
"binding" : 
{
     "datasource" : "ImageBox"
}
```

Trovate alla seguente pagina 
[Registrazione delle variabili json](https://github.com/Microarea/MigrazioneMago4/wiki/Registrazione-delle-variabili-json)  ulteriori dettagli sull'uso delle macro di registrazione.

