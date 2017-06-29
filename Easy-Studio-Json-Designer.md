In questa pagina vediamo come effetuare il binding dei dati utilizzando [EasyStudio designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx).

Se abbiamo seguito i passi proposti alla pagina [dal formato rc al json](https://github.com/Microarea/MigrazioneMago4/wiki/Dal-formato-rc-al-json), a questo punto del porting, i file json generati non contengono nessun rifermento al binding del dato.

## Promozione di un Control 

Il primo passo per arricchire il file consiste nella promozione del control, azione che trasforma un generico control in un oggetto _CParsedCtrl_ di Task Builder:

[[screenshots/EasyStudioJSonPrCtrl.png]]

Per promuovere una risorsa basta:
* selezionare una o più risorse da promuovere all'interno della maschera
* click sul tasto destro del mouse per selezionare la voce "Promote Generic Control to Parsed Control"


## Assegnazione del tipo di Control

Nella sezione "Code Editor", sul generico control in esame, non sono indicati elementi che ci permettono di gestire il binding del dato. Dopo aver eseguito l'azione di promozione, vedremo comparire il tag json "controlClass" grazie al quale potremo specificare il tipo di _CParsedCtrl_ da assegnare alla risorsa. Il codice json si presenterà come indicato in figura:

````json
"context" : "uicollections",
"height" : 220,
"id" : "IDD_COLLECTIONS",
"items" : [
    {
         "autoHScroll" : true,
         "controlClass" : "StringEdit",
         "height" : 12,
         "id" : "IDC_COLLECTIONS_COLLECTION",
         "type" : "Edit",
         "width" : 93,
         "x" : 7,
         "y" : 19
     }
````

Queste informazioni sono anche consultabili dal pannello laterale delle Proprietà:

[[screenshots/ClassType.png]]

Nel menù a tendina "Class Type" è possibile scegliere una delle possibili classi di controlli offerte dalla piattaforma e da Mago, filtrati in base alla compatibilità con il tipo indicato nell'attributo "type". 

[[screenshots/ClassTypeCombo.png]]

Potrete vedere anche i vostri controlli una volta che li avrete registrati, come spiegato alla pagina [Binding dei dati\Control Class](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati#tag-controlclass).

Prendiamo come esempio la seguente istruzione di AddLink:

````
AddLink
(
	IDC_COLLECTIONS_COLLECTION,
	RDC(pMasterRecord, f_Collection),
	RUNTIME_CLASS(CStrEdit)
);
````
Siccome nell'istruzione di AddLink si assegna il tipo "CStrEdit", il tag json "controlClass" dovrà essere valorizzato con il nome con cui Task Builder ha registrato tale classe. In questo caso:

````
"controlClass" : "StringEdit"
````

Alla pagina [Registrazioni delle classi CParsedCtrl](https://github.com/Microarea/MigrazioneMago4/wiki/Registrazioni-delle-classi-CParsedCtrl) troverete tutte le registrazioni delle classi che derivano da CParsedCtrl messe a disposizione da Task Builder.

## Assegnazione del DataObj

Proseguiamo con l'inserimento del DataObj da assegnare alla risorsa. 

Il binding dei dati in json viene gestito nel tag "datasource".

Per valorizzare correttamente il tag "datasource", dobbiamo distinguere il binding dei dati SQL dai membri di classe. 
Alla pagina [Binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati#tag-binding) troverete maggiori dettagli a riguardo.

Nel nostro esempio, il DataObj è un campo SQL gestito nel DBTMaster del documento.
Per cui dovremo recuperare il nome del DBT e il nome SQL del campo. Nel nostro esempio saranno:
* DBTCollections
* Collezione

Sempre dal pannello laterale delle Proprietà, possiamo assegnare il DataObj alla risorsa, come è illustrato nella seguente immagine:

[[screenshots/BindSqlField.png]]


Nel caso il DataObj fosse un membro di classe, per poter gestire il suo Binding, dovremo registrare il campo nel documento per assegnare un nome con il quale identificarlo dal codice json.

Assumiamo di aver registrato il campo: Data Str m_ImageBox:

```
//-----------------------------------------------------------------------------
BOOL DBoxes::OnAttachData()
{
      DECLARE_VAR_JSON(ImageBox);
      return TRUE;
}
```


