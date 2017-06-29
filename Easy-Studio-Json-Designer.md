In questa pagina vediamo come effetuare il binding dei dati utilizzando [EasyStudio designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx).

Se abbiamo seguito i passi proposti alla pagina [Migrazione da TB.net a TB Studio](https://github.com/Microarea/MigrazioneMago4/wiki), a questo punto del porting, i file json generati non contengono nessun rifermento al binding del dato.
Il primo passo per arricchire il file consiste nella promozione del control, azione che trasforma un generico control in un oggetto _CParsedCtrl_ di Task Builder:

[[screenshots/EasyStudioJSonPrCtrl.png]]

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

Le stesse informazioni sono riportate nel pannello laterale delle Proprietà:
guardando nelle proprieta':

[[screenshots/ClassType.png]]

Nel menu' a tendina e' possibile scegliere una delle possibili classi di controlli offerte dalla piattaforma, da Mago e infine registrati nel verticale (come indicato [qui](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati#tag-controlclass) ), filtrati in base alla compatibilita' con il tipo indicato dall'attributo  "type":

[[screenshots/ClassTypeCombo.png]]

Nel sorgente l'AddLink da sostituire e' la seguente quindi la scelta della class type sara' "String Edit"

````
	AddLink
	(
		IDC_COLLECTIONS_COLLECTION,
		RDC(pMasterRecord, f_Collection),
		RUNTIME_CLASS(CStrEdit)
	);
````

 Procedendo con lo stesso metodo, si prosegue con gli altri controlli.

