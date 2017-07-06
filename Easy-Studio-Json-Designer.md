In questa pagina vediamo come usare EasyStudio Designer durante la fase di migrazione.

Alla pagina [EasyStudio designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx) troverete le istruzioni necessarie per l’installazione e l’uso di questo strumento.

Se siamo arrivati fino a qui seguendo le istruzioni fornite nelle pagine precedenti, a questo punto del porting, i file json generati non contengono nessun rifermento al binding del dato.

Prima di affrontare il binding dei dati, illustriamo come è possibile creare, cancellare e gestire una risorsa di tipo Tile Dialog.

## Creazione di una risorsa di tipo Tile Dialog

Per creare una risorsa Tile Dialog, posizionarsi nel pannello laterale “Form Explorer" e seguire queste semplici istruzioni:  
* selezionare il nodo del proprio documento
* con il tasto destro del mouse selezionare la voce "Add"

Si aprirà una maschera in cui vengono richieste le informazioni relative al nome e al tipo di risorsa da creare:
* nel campo "Form name" va indicato l'id da assegnare alla nuova risorsa
* nel campo "new" va indicato il tipo di risorsa json da generare
* il campo "from HRef" si usa invece quando si vuole estendere la definizione di una risorsa già definita in un altro file json

Nel nostro esempio, creiamo una nuova risorsa di tipo "Tile Standard" a cui assegniamo come id "IDD_TD_BOXES".

[[screenshots/NewTile.png]]

Se volessimo spostare i campi dalla risorsa "IDD_BOXES" a quella aperta appena creata "IDD_TD_BOXES", occorre avere entrambe le maschere aperte. Per lavorare su due maschere è necessario aprire una nuova istanza di EasyStudio Designer.

## Apertura di un'altra istanza di EasyStudio Designer

Dal pannello "Forms Explorer":
* selezionare la maschera che si vuole aprire in un'altra istanza di EasyStudio Designer. Nel nostro caso ci posizioniamo sul nodo IDD_BOXES.
* con il tasto destro del mouse, selezionare la voce "Open in new Window"

Ora che abbiamo aperte entrambe le maschere, possiamo selezionare tutti i control da "IDD_BOXES", copiarli o tagliarli per poi incollarli in "IDD_TD_BOXES".

## Eliminazione di una risorsa json

Dal pannello "Forms Explorer":
* selezionare la risorsa da eliminare
* con il tasto destro del mouse, selezionare la voce "Delete"

La risorsa viene eliminata dal File System.


Ci concentriamo ora su come gestire il binding dei dati. Vi ricordiamo che le maschere con gli AddLink o AddColumn descritti in json, devono essere di tipo "Tile". Se partite da una maschera con tipo "Panel", cambiate il tipo impostando il valore "Tile" dal pannello delle proprietà.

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


