# Prima di iniziare

In questa pagina affrontiamo la descrizione json delle risorse di tipo frame, toolbar e view.

Nella seguente immagine si può vedere come evolve la descrizione del layout da TaskBuilder.net a TaskBuilder4 2.x: il layout che prima veniva descritto in classi C++ nei file UI*.h \ UI*.cpp e *.rc\*.hrc, ora è interamente descritto nei file *.tbjson \ *.hjson.

[[screenshots/DescrizioneLayout.PNG]]

Useremo EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json, per la generazione dei file json che andranno a sostituire le classi di View, Frame e Toolbar.
Alla pagina [EasyStudio Designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx) trovate le istruzioni per l’installazione e l’uso del tool.

Nel corso di questa pagina faremo riferimento al layout del documento Boxes descritto alla pagina [[Migrazione ai file json]].

## Registrazione del documento 

La registrazione del documento collega la parte di business logic a quella visuale. 
Per poter associare al proprio documento il layout descritto in json, dovremo modificare tale registrazione. Anziché indicare le classi programmative C++ corrispondenti alla View e alla Frame, indicheremo il file json che descrive il layout completo del documento. Questo file è quello che vedremo in dettaglio nella sotto sezione [[Outline-documento#definizione-della-risorsa-di-tipo-frame]].

Procediamo quindi con la modifica del file interface per commentare o rimuovere la seguente istruzione:
````
REGISTER_MASTER_TEMPLATE (szDefaultViewMode, DBoxes, CMasterFrame, CBoxesView)
````

Questa macro dovrà essere sostituita con la seguente: **REGISTER_MASTER_JSON_TEMPLATE**

Nel nostro esempio diventerà:
````
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DBoxes, IDD_BOXES)
````

## Descrizione della View 

Il layout del documento Boxes è quello definito in Mago.net:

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

Quando avrete affrontato la migrazione descritta alla pagina [[Binding dei dati]], avrete migrato le vostre Tab Dialog in oggetti json di tipo Tile Dialog. A quel punto potete popolare i Tile Group.

Supponiamo di avere la Tile Dialog con id IDD_TD_BOXES completamente descritta in json nel file IDD_TD_BOXES.tbjson \ .hjson. Vediamo come possiamo inserirla nel nostro layout.

Dal pannello "Doc Outline":
* selezionare il nodo corrispondente ad un oggetto di tipo Tile Group, nel nostro caso "IDC_TG_HEADER_BOXES"
* con il tasto destro del mouse, selezionare la voce "Add" 
* scegliere "Tile from File System" per aggiungere il riferimento ad una risorsa Tile Dialog descritta in un file esterno, nel nostro caso IDD_TD_BOXES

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
* IDC_TG_COLLECTION
* IDC_TG_ENTRIES


Per popolare questi Tile Group occorre affrontare la migrazione delle Tab Dialog:
* IDD_BOX_COLLECTIONS 
* IDD_BOX_ENTRIES 

Quando avremo descritto in json le Tab Dialog, potremo inserirle all'interno dei Tile Group e rimuovere le classi C++:
* CBoxesTabber
* CBoxCollectionsTabDlg
* CBoxEntriesTabDlg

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

Si consiglia di migrare una Tab Dialog alla volta, inserirla nella struttura della View e verificare poco alla volta il risultato ottenuto.

Giunti a questo punto, abbiamo creato un oggetto Json di tipo View con:
* un Tile Group in testa vuoto
* un Tile Manager con due Tile Group vuoti 

La risorsa IDD_BOXES_VIEW.hjson appena creata deve essere inclusa nel file hjson che sta insieme ai sorgenti.

## Definizione della risorsa di tipo "Frame"

Generiamo un altro file json che, a migrazione ultimata, racchiuderà tutti gli elementi grafici che compongono il layout.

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

## Personalizzazione della Toolbar del Body Edit
In Mago.net la toolbar corrisponde ad un oggetto descritto in C++ contenente tutti i bottoni utilizzabili all'interno del documento.

[[screenshots/ToolbarMagoNet.png]]

In Mago4, invece, viene descritta in json come una risorsa di tipo "Toolbar".
Inoltre, alcuni bottoni sono stati spostati in una toolbar di Body Edit per rendere graficamente più intuitivo il collegamento tra bottone e tabella su cui si sta lavorando.

[[screenshots/ToolbarBEMago4.png]]

In questa sezione vi forniremo le istruzioni per l'inserimento di un bottone nella toolbar di un Body Edit utilizzando come esempio il file IDD_BOM_TOOLBAR_COMPONENT.tbjson.

Per prima cosa creare un nuovo file *.tbjson in cui andremo ad inserire la descrizione della toolbar.

Il file dovrà essere inserito nella cartella “JsonForms” all’interno della quale è presente il file del Body Edit da modificare (es. ERP\BillOfMaterials\ModuleObjects\BillOfMaterials\JsonForms).

Attraverso il tag “type” si andrà a specificare che l’elemento da inserire sarà di tipo “Toolbar”, invece Il tag “item” verrà utilizzato per indicare tutti gli oggetti che andranno a comporre la toolbar. Nel caso preso in esame saranno definiti uno o più elementi di tipo “ToolbarButton”.

Il contenuto del file IDD_BOM_TOOLBAR_COMPONENT.tbjson sarà il seguente:
````
{
  "type": "Toolbar", // toolbar del bodyedit
  "items": [
     …,
    {
      "icon": "Image.Framework.TbFrameworkImages.Images.25x25.Tree.png",
      "id": "ID_BOM_AUX_BOM_NAVIGATION",
      "name": "OpenBOMNavigation",
      "text": "Navigation",
      "hint": "Open BOM Navigation",
      "type": "ToolbarButton"
    }, …
}
````
La descrizione sopra indicata va a sostituire l’aggiunta tramite codice del bottone alla toolbar del Body Edit:
````c++
pBtn = m_HeaderToolBar.AddButton(_NS_BE_TOOLBAR_BTN("OpenBOMNavigation"),
                                 ID_BOM_AUX_BOM_NAVIGATION,
                                 TBIcon(szIconTree, MINI), 
                                 _TB("Navigation"), 
                                 _TB("Open BOM Navigation"));
````

Completata la descrizione in json si potrà procedere con l’inserimento nel Body Edit della toolbar.

Nel file *.hjson di documento (es. UIBillsOfMaterials.hjson), contenente tutte le #include ai file *.hjson e le #define degli IDD e IDC utilizzati, andare ad inserire la #define dell’IDD della toolbar.

Nel nostro esempio avremo:
````c++
#define  IDD_BOM_TOOLBAR_COMPONENT  GET_IDD(IDD_BOM_TOOLBAR_COMPONENT, D.ERP.BillOfMaterials.BillOfMaterials)
````

Nel file in cui viene descritto il Body Edit, all’ interno della sezione “item” inserire il riferimento all’IDD della toolbar.

Il contenuto del file IDD_BOM_COMPONENTS.tbjson sarà il seguente:

````
…
      "controlClass": "BodyEdit",
      "name": "BOMComponents",
      "binding": {
        "datasource": "BOMComponents"
      },
      "rowView": "IDD_BOM_RW_COMPONENTS",
      "items": [
        {
          "href": "IDD_BOM_TOOLBAR_COMPONENT"
        },
        …
        ] 
…    
````
I bottoni della toolbar possono essere abilitati e disabilitati a seconda delle necessità utilizzato il metodo EnableButton().

Nel nostro esempio avremo:
````c++
CBEButton* pBtn = m_smartBEComponents->m_HeaderToolBar.FindButton(ID_BOM_AUX_BOM_NAVIGATION);
if (pBtn)
   pBtn->EnableButton(bEnable);

````
Le immagini in Mago4 sono in formato "png", per cui dovrete convertire il loro formato. Se volete, potete cercare nella cartella "ERP\Core\Files\Images" un'immagine alternativa.

Inoltre, per una più approfondita analisi dei tag json utilizzati per la descrizione dei bottoni vedere : https://github.com/Microarea/MigrazioneMago4/wiki/Personalizzazione-della-Toolbar#come-personalizzare-la-toolbar-in-json


# Conclusione
Una volta effettuate tutte le operazioni indicate in questa pagina e concluso la parte relativa al Binding dei dati, si può pensare ad una riorganizzazione del layout. Per maggiori dettagli andare alla pagina [[Concetti generali sulla gestione del Layout|Concetti generali sulla gestione del Layout]].




