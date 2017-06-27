
In questa pagina vediamo in come effetuare il binding dei dati utilizzando [EasyStudio designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx).

Se abbiamo seguito i passi proposti in questa pagina [Migrazione da TB.net a TB Studio](https://github.com/Microarea/MigrazioneMago4/wiki) a questo punto del porting i file json generati non contengono nessun rifermento al binding del dato, il primo passo per arricchire il file e' la promozione del control :

[[screenshots/EasyStudioJSonPrCtrl.png]]

nella sezione Code Editor infatti per il  controllo in esame non sono indicati elementi per il binding del dato, la promozione inserisce l'attributo  "controlClass", per cui il file Json sara' il seguente:

````{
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

