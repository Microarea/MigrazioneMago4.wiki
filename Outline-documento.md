# Prima di iniziare

In questo passo della migrazione completiamo la descrizione del layout grafico dei nostri documenti.
Ora che abbiamo definito in json le Tile Dialog, è arrivato il momento di descrivere le risorse di tipo frame, toolbar e view.

Nella seguente immagine si può vedere come evolve la descrizione del layout da TaskBuilder.net a TaskBuilder4 2.x: il layout che prima veniva descritto in classi C++ nei file UI*.h \ UI*.cpp e *.rc\*.hrc, ora è interamente descritto nei file *.tbjson \ *.hjson.

[[screenshots/DescrizioneLayout.PNG]]

Per completare la definizione del layout useremo EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json.
Alla pagina [EasyStudio Designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx) trovate le istruzioni per l’installazione e l’uso del tool.

Nel corso di questa pagina faremo riferimento al layout del documento Boxes descritto alla pagina [binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati#primi-passi-nel-codice-json).

## Descrizione della View 

Se siete arrivati fino a qui, avrete tradotto in json tutte le istruzioni contenute nelle classi _CTabDialog_, _CTileDialog_ e _CBodyEdit_.

Il documento Boxes si presenta ancora con lo stesso layout di Mago.net:

[[screenshots/BoxesNoOutline.png]]

Iniziamo ad analizzare quali saranno gli elementi grafici che costituiranno la View del nostro documento.
Il layout dovrà contenere:
* un Tile Group che andrà a contenere una o più Tile Dialog con i dati di testa
* un Tile Manager che andrà a contenere uno o più Tile Group

La risorsa Tile Manager nasce per contenere elementi di tipo Tile Group che sono di fatto contenitori di Tile Dialog. 
Essendo la classe _CTileManager_ una derivazione della classe _CTabManager_, supporta ancora l'inserimento degli oggetti _CTabDialog_.

Nella seguente figura viene illustrato, sotto forma di tree, la composizione finale della nostra View:

[[screenshots/StrutturaView.png]]

Vediamo qui di seguito come abbiamo fatto a produrre questa struttura.

Apriamo Easy Studio Designer e ci posizioniamo nel pannello laterale “Form Explorer”.
Selezioniamo il nome della cartella contenente i file json del nostro documento Boxes:

[[screenshots/Inizio.png]]

I file che vediamo descrivono le risorse già presenti in Mago.net.

In Mago.net il file IDD_BOXES è associato alla View principale di documento e contiene gli AddLink dei campi di testa.
In Mago4 la View non deve contenere AddLink di campi ma solo risorse di tipo Tile Group e Tile Manager.

Per questo motivo dobbiamo creare una nuova risorsa di tipo Tile Dialog in cui spostare i campi presenti nell'attuale versione della View.

### Creazione di una risorsa di tipo Tile Dialog

Ci posizioniamo nel pannello laterale “Form Explorer" e seguiamo queste semplici istruzioni:  
* selezioniamo il nodo Boxes 
* con il tasto destro del mouse selezioniamo la voce "Add"

Si aprirà una maschera in cui ci vengono richieste le informazioni relative al nome e al tipo di risorsa da creare:
* nel campo "Form name" va indicato l'id da assegnare alla nuova risorsa
* nel campo "new" va indicato il tipo di risorsa json da generare
* il campo "from HRef" si usa invece quando si vuole estendere la definizione di una risorsa già definita in un altro file json

Nel nostro caso, creiamo una nuova risorsa di tipo "Tile Standard" a cui assegniamo come id "IDD_TD_BOXES".

[[screenshots/NewTile.png]]

Per spostare i campi dalla risorsa "IDD_BOXES" a quella aperta appena creata "IDD_TD_BOXES", occorre avere entrambe le maschere aperte.

### Apertura di un'altra istanza di EasyStudio Designer

Dal pannello "Forms Explorer":
* selezionare la maschera che si vuole aprire in un'altra istanza di EasyStudio Designer. Nel nostro caso ci posizioniamo sul nodo IDD_BOXES.
* con il tasto destro del mouse, selezionare la voce "Open in new Window"

Ora che abbiamo aperte entrambe le maschere, possiamo selezionare tutti i control da "IDD_BOXES", copiarli o tagliarli per poi incollarli in "IDD_TD_BOXES".

La risorsa "IDD_BOXES" può essere eliminata perché il suo tipo non può essere promosso a View.

### Eliminazione di una risorsa json

Dal pannello "Forms Explorer":
* selezionare la risorsa da eliminare, nel nostro caso ci posizioniamo sul nodo IDD_BOXES
* con il tasto destro del mouse, selezionare la voce "Delete"

La risorsa viene eliminata dal File System.

### Generazione della risorsa "View"

Procediamo con la generazione della risorsa di tipo "View" a cui assegneremo come id "IDD_BOXES_VIEW".

[[screenshots/NewView.png]]

La gestione degli elementi grafici di una risorsa "View" viene demandata al pannello laterale di sinistra "Doc Outline".
Da qui potremo aggiungere gli elementi grafici di tipo Tile Manager e Tile Group.

### Inserimento di un Tile Group nella risorsa "View"

Dal pannello "Doc Outline":
* selezionare il nodo relativo alla propria risorsa "View", nel nostro caso su "IDD_BOXES_VIEW"
* con il tasto destro del mouse selezionare la voce "Add new Tile Group"
* assegnare alla nuova risorsa un proprio id, nel nostro caso "IDC_TG_HEADER_BOXES"
* usare il bottone "Refresh" presente nella toolbar del pannello "Doc Outline" per aggiornare i dati

>:information_source: **Nota**: per assegnare un proprio id alla risorsa Tile Group: selezionare la risorsa appena creata, con il tasto destro del mouse selezionare la voce "Properties" e spostarsi sul pannello laterale di destra "Properties". Ricordarsi di usare il bottone "Refresh" della toolbar per aggiornare l'id della risorsa appena modificata.

[[screenshots/AddTileGroup.PNG]]

### Come popolare un Tile Group

Il Tile Group viene popolato da risorse di tipo Tile Dialog. Quest'ultime possono essere descritte nello stesso file in cui viene descritta la "View" oppure in file esterni. Noi preferiamo descrivere le risorse Tile Dialog in file esterni per facilitare la lettura della struttura che si sta dando alla View. 

Inoltre a questo punto avremo già definito tutte le Tile Dialog in file esterni, per cui è arrivato il momento di inserirle nella risorsa View. Vediamo quindi come fare.

Dal pannello "Doc Outline":
* selezionare il nodo corrispondente ad un oggetto di tipo Tile Group, nel nostro caso "IDC_TG_HEADER_BOXES"
* con il tasto destro del mouse, selezionare la voce "Add" 
* scegliere "Tile from File System" per aggiungere il riferimento ad una risorsa Tile Dialog, nel nostro caso sarà identificata da IDD_TD_BOXES

[[screenshots/AddTileFromFileSystem.PNG]]


Procediamo con la descrizione della View. Dobbiamo inserire la risorsa Tile Manager.

### Inserimento di un Tile Manager nella risorsa "View"

Dal pannello "Doc Outline":
* selezionare il nodo relativo alla propria risorsa "View", nel nostro caso su "IDD_BOXES_VIEW"
* con il tasto destro del mouse, selezionare la voce "Add" 
* scegliere "New Tile Manager" 

Il Tile Manager contiene oggetti di tipo Tile Group. Per popolarlo di nuovi Tile Group, basterà ripetere quanto descritto in precedenza nella sotto sezione "Inserimento di un Tile Group nella risorsa "View"" ma questa volta posizionandoci sul nodo del Tile Manager.

Popoliamo il Tile Manager con due nuovi Tile Group. 

[[screenshots/AddTileGrpInTileMng.PNG]]

I due nuovi Tile Group li chiamiamo:
* IDC_TG_COLLECTION a cui aggiungiamo il riferimento alla tile dialog descritta nel file IDD_BOX_COLLECTIONS
* IDC_TG_ENTRIES a cui aggiungiamo il riferimento alla tile dialog descritta nel file IDD_BOX_ENTRIES

Con queste azioni stiamo traducendo le seguenti istruzioni C++ che potremo quindi rimuovere dal nostro codice:

````
//==============================================================================
//	CBoxesTabber
//==============================================================================
IMPLEMENT_DYNCREATE(CBoxesTabber, CTabManager)
//-----------------------------------------------------------------------------
void CBoxesTabber::Customize()
{
	AddDialog(RUNTIME_CLASS(CBoxCollectionsTabDlg),	IDD_BOX_COLLECTIONS); 
	AddDialog(RUNTIME_CLASS(CBoxEntriesTabDlg),	IDD_BOX_ENTRIES);
}
````

Una volta arrivati fino a qui, abbiamo descritto il layout della View.

In questa pagina abbiamo creato le seguenti nuove risorse tbjson e hjson:
* IDD_BOXES_VIEW
* IDD_TD_BOXES

Ricordiamoci di aggiungere nel file hjson che sta insieme ai sorgenti, le inclusioni ai rispettivi file hjson.

## Definizione della risorsa di tipo "Frame"

Generiamo infine l'ultimo file json che racchiuderà tutti gli elementi grafici che compongono il layout.

Il nostro documento usa la classe C++ _CMasterFrame_. Questa è stata definita in json dalla piattaforma di Task Builder.
Per questo motivo non dovremo creare una nuova risorsa di tipo "Frame" ma basterà fare riferimento a quella già definita da TaskBuilder. 

Qui di seguito trovate l'elenco delle risorse di tipo "Frame" che potete usare:

| href | Quale classe sostituisce|
|    :--    |     :--  | 
| M.Framework.TbGes.TbGes.IDD_MASTER_FRAME | _CAbstractFormDoc_ | 
| M.Framework.TbGes.TbGes.IDD_BATCH_FRAME | Batch Document | 
| M.Framework.TbGes.TbGes.IDD_WIZARD_FRAME | _CWizardFormDoc_ | 
| M.Framework.TbGes.TbGes.IDD_FINDER_FRAME | _CFinderDoc_ | 
| M.Framework.TbGes.BSP.IDD_BSP_FRAME | _CBusinessServiceProviderObj_ | 
| M.Framework.TbGes.TbActivityDocument.IDD_TB_ACTIVITY_FRAME | _CTBActivityDocument_ | 

Ci posizioniamo nel pannello laterale “Form Explorer" e creiamo una nuova risorsa per la descrizione della nostra Frame:  
* selezioniamo il nodo Boxes 
* con il tasto destro del mouse selezioniamo la voce "Add"

Dalla finestra di inserimento della nuova risorsa:
* nel menu "Type", selezioniamo "from HRef"
* scegliere quale risorsa si vuole usare, nel nostro caso scegliamo "IDD_MASTER_FRAME"

[[screenshots/NewFrameFromHRef.png]]

La risorsa di tipo Frame contiene la descrizione degli oggetti Toolbar e View.
Ecco perché questo file viene chiamato contenitore, perché collega tutti i file finora creati.

Aggiungiamo quindi il riferimento alla risorsa View "IDD_BOXES_VIEW", questa volta usando l'editor di codice json:

```json
{
  "href": "M.Framework.TbGes.TbGes.IDD_MASTER_FRAME",
  "type": 40,
  "width": 438,
  "height": 381,
  "items": [
    {
      "href": "IDD_BOXES_VIEW"
    }
  ]
}
```

Nel nostro esempio, il documento Boxes non aggiungeva alcun bottone alla toolbar predefinita. Per cui la descrizione del layout del documento Boxes è conclusa.

Possiamo controllare le nostre classi C++ di View e Frame e verificare di aver tradotto tutte le istruzioni in json. Dopodiché possiamo procedere con l'eliminazione delle suddette.


## Personalizzazione della Toolbar

La Toolbar, come la View, è una risorsa json descritta come elemento appartenente all'oggetto "Frame". 

````
{
    "href": "M.Framework.TbGes.TbGes.IDD_MASTER_FRAME",
    "items": [
    {
      "href": "IDD_MY_TOOLBAR"
    },
    {
      "href": "IDD_MY_VIEW"
    }
  ]
}
````

Sempre per facilitare la lettura del file json, sfruttiamo il tag "href" per descrivere i singoli oggetti in file esterni. 

In Mago4 la Toolbar è un oggetto di tipo Tabbed Toolbar. Questo vuol dire che possiamo avere da una a più Toolbar in ogni documento.

Generalmente in Mago4 si hanno a disposizione le seguenti Toolbar:
* quella principale
* quella degli strumenti

Analizziamo come viene definita la Tabbed Toolbar nella risorsa "IDD_MASTER_FRAME" corrispondente alla classe _CMasterFrame_:

````
{
	"id": "IDD_MASTER_FRAME",
	"name": "Master",
	"type": "Frame",
	"category": "DataEntry",
	"x": 0,
	"y": 0,
	"width": 438,
	"height": 381,
	"items": [
		{
			"href": "M.Framework.TbGes.TbGes.IDD_EXTDOC_TOOLBAR"
		}
	]
}
````
La descrizione della Tabbed Toolbar viene descritta nel file esterno "M.Framework.TbGes.TbGes.IDD_EXTDOC_TOOLBAR".
Essa è identificata dall'id "IDD_EXTDOC_TOOLBAR" ed è di tipo "TabbedToolbar".

La Tabbed Toolbar "IDD_EXTDOC_TOOLBAR" viene descritta in json con le seguenti due Toolbar:
* "Main", identificata dall'id "ID_EXTDOC_TOOLBAR_MAIN" e di tipo "Toolbar"
* "Tools, identificata dall'id "ID_EXTDOC_TOOLBAR_TOOLS" e di tipo "Toolbar"

Se vogliamo aggiungere un bottone, dobbiamo prima decidere in quale di queste due toolbar lo vogliamo posizionare.

Supponiamo di voler aggiungere un bottone alla toolbar principale, in json non dovremo far altro che estendere la descrizione della risorsa identificata da "ID_EXTDOC_TOOLBAR_MAIN" e aggiungere un elemento di tipo "ToolbarButton":

````c++
{
    "id" : "ID_EXTDOC_TOOLBAR_MAIN",
    "items" : [
       {
         // Qui descrivo il bottone in json
       }
    ] 
}
````

Ma nulla ci vieta di aggiungere una terza Tabbed Toolbar! In questo caso dovremo personalizzare l'oggetto json identificato dall'id "IDD_EXTDOC_TOOLBAR" ed aggiungere un elemento di tipo "TabbedToolbar".

Ma quando non mi riferisco ad un oggetto "Frame" già definito in Task Builder?

In questo caso, nella descrizione della Frame andrà indicata la descrizione di un nuovo oggetto di tipo "TabbedToolbar" contenente uno o più oggetti di tipo "Toolbar" che riempiremo con elementi di tipo "ToolbarButton". 

## Registrazione del documento 

L'ultimo passo consiste nel cambiare la registrazione del documento Boxes nel file interface.

Non dobbiamo più fare riferimento alle classi programmative di View e Frame. Procediamo quindi nel commentare o rimuovere la seguente istruzione:
````
REGISTER_MASTER_TEMPLATE (szDefaultViewMode, DBoxes, CMasterFrame, CBoxesView)
````
La macro REGISTER_MASTER_TEMPLATE viene sostituita dalla macro **REGISTER_MASTER_JSON_TEMPLATE**, che al posto di prendere in input le classi relative alla Frame e View, prende in input il file json che descrive tutto il layout del documento. Quindi la registrazione del documento diventa:

````
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DBoxes, IDD_BOXES)
````

# Conclusione
Una volta effettuate tutte le operazioni indicate in questa pagina, si può pensare ad una riorganizzazione del layout. Per maggiori dettagli andare alla pagina [[Concetti generali sulla gestione del Layout|Concetti generali sulla gestione del Layout]].




