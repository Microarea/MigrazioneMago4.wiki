# Prima di iniziare

In questo passo della migrazione completiamo la descrizione del layout grafico dei nostri documenti.
Introduciamo l’uso di un "contenitore", un file tbjson, che elenca gli elementi che compongono l’interfaccia del documento, frame, toolbar, view, ecc.

[[screenshots/DescrizioneLayout.PNG]]

Non sarà più necessario dichiarare ed implementare classi C++ per descrivere gli elementi grafici del documento. Questi verranno definiti interamente in json.

L'ultimo passaggio consiste nella rimozione delle classi che definiscono View, Toolbar, TabDialog, Tabber, ecc.
Per completare la definizione in json del layout useremo EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json.
Alla pagina [EasyStudio Designer](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx) trovate le istruzioni per l’installazione e l’uso del tool.

Faremo riferimento al layout del documento Boxes descritto alla pagina [binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati#primi-passi-nel-codice-json).

## Descrizione della View 

Se siete arrivati fino a qui, avrete tradotto in json tutte le istruzioni contenute nelle classi _CTabDialog_, _CTileDialog_ e _CBodyEdit_.

Il documento Boxes si presenta ancora con lo stesso layout di Mago.net:

[[screenshots/BoxesNoOutline.png]]

Iniziamo ad analizzare quali saranno gli elementi grafici che costituiranno la View del nostro documento.
Il layout dovrà contenere:
* un Tile Group per contenere una o più Tile Dialog con i dati di testa
* un Tile Manager per contenere uno o più Tile Group che a loro volta conterranno una o più Tile Dialog con i dati delle ex Tab Dialog 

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

Facciamo quindi un click con il tasto destro del mouse sul nodo Boxes e selezioniamo la voce Add.

Creiamo una nuova risorsa di tipo "Tile Standard" che chiameremo IDD_TD_BOXES.

[[screenshots/NewTile.png]]

Torniamo al pannello "Forms Explorer" e selezioniamo il nodo IDD_BOXES.
Con il tasto destro del mouse questa volta selezioniamo la voce "Open in new Window" per aprire la risorsa in una nuova istanza di EasyStudio Designer.

Ora che abbiamo aperte entrambe le maschere, possiamo selezionare tutti i control da IDD_BOXES e spostarli in IDD_TD_BOXES.

A questo punto cancelliamo la risorsa IDD_BOXES dal pannello "Forms Explorer". Basta selezionare il nodo IDD_BOXES e selezionare la voce "Delete" dal tasto destro del mouse.

Creiamo una nuova risorsa, questa volta di tipo "View" e la chiamiamo IDD_BOXES_VIEW.

[[screenshots/NewView.png]]

Possiamo aggiungere un Tile Group e un Tile Manager alla risorsa appena creata dal pannello laterale di sinistra "Doc Outline".

Posizionarsi sul nodo IDD_BOXES_VIEW e con il tasto destro del mouse selezionare la voce "Add new Tile Group".


[[screenshots/AddTileGroup.PNG]]


Selezionare la risorsa appena creata, con il tasto destro del mouse selezionare la voce "Properties" e spostarsi sul pannello laterale di destra "Properties" per impostare l'id al Tile Group "IDC_TG_HEADER_BOXES".

Ritornare sul pannello "Doc Outline" e fare click sul bottone "Refresh" della toolbar per aggiornare l'id della risorsa appena modificata.

Selezionare il nodo "IDC_TG_HEADER_BOXES" relativo al Tile Group, con il tasto destro del mouse selezionare la voce "Add" e scegliere "Href from File System" per aggiungere il riferimento alla tile dialog IDD_TD_BOXES descritta precedentemente.


[[screenshots/AddTileFromFileSystem.PNG]]

Procediamo con la descrizione della View. Aggiungiamo la risorsa relativa al Tile Manager.

Come già fatto per il Tile Group, torniamo sul nodo della View IDD_BOXES_VIEW.

Con il tasto destro del mouse selezionare la voce "Add" e scegliere "New Tile Manager". Ripetere quanto già fatto per la risorsa Tile Group per l'assegnazione dell'id.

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

Una volta arrivati fino a qui, otteniamo il risultato presentato all'inizio della sezione.

Dobbiamo ricordarci di aggiungere i riferimenti ai nuovi file creati. Quindi modifichiamo il file Comics\Comics\Documents\UIBoxes.hjson per includere i file hjson di tutte le  risorse create nell’editor.

## Definizione del file "contenitore"

Generiamo infine l'ultimo file json che sarà quello che conterrà la descrizione di tutto il layout.

Dal pannello laterale "Forms Explorer", aggiungiamo al nostro documento una nuova risorsa che chiameremo IDD_BOXES.

Dalla finestra di inserimento della nuova risorsa, nel menu "Type", selezioniamo "from HRef" e scegliamo di estendere la descrizione della Frame "IDD_MASTER_FRAME" definita in Task Builder.
Questo perché il nostro documento Boxes usava la classe CMasterFrame.

[[screenshots/NewFrameFromHRef.png]]

La risorsa di tipo Frame contiene la descrizione degli oggetti Toolbar e View.
Ecco perché questo file viene chiamato contenitore, perché collega tutti i file finora creati.

Per facilità di lettura abbiamo descritto la View nel file esterno IDD_BOXES_VIEW.
Aggiungiamo quindi il riferimento a questo file. 

Dal pannello "Doc Outline", selezionare il nodo IDD_BOXES_VIEW: con il tasto destro del mouse selezionare la voce "Add", scegliere "HRef from File System" e selezionare il file IDD_BOXES_VIEW.

Il codice json prodotto è il seguente:

````json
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
````

A questo punto la descrizione del layout del documento Boxes è conclusa.

Possiamo controllare le nostre classi C++ di View e Frame e verificare di aver tradotto tutte le istruzioni in json. Dopodiché possiamo procedere con l'eliminazione delle suddette.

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

Ora modifichiamo il file Comics\Comics\Documents\UIBoxes.hjson per includere i file hjson di tutte le  risorse create nell’editor.

Ancora un ultimo passo cambiare la registrazione del documento nell’interface e includere il file Comics\Comics\Documents\UIBoxes.hjson:

````
BEGIN_DOCUMENT (_NS_DOC("Boxes"), TPL_NO_PROTECTION)
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DBoxes, IDD_BOXES)
REGISTER_BKGROUND_TEMPLATE	(szBackgroundViewMode,	DBoxes)
END_DOCUMENT()
````

A questo punto possiamo far pulizia nel sorgente eliminando la definizione ed implementazione della CMasterFormView, CTabManager, CBodyEdit e CTabDialog nel nostro caso abbiamo eliminato anche il file UIBoxes.cpp e. h perche' non contenevano piu' nulla.

Una volta effettuate tutte le operazioni indicate in questa pagina, si puo pensare ad una riorganizzazione della interfaccia, per affrontare tale argomento si puo' leggere: [[Concetti generali sulla gestione del Layout|Concetti generali sulla gestione del Layout]]




>:information_source: **Nota**: In genere nei sorgenti ERP utilizziamo le seguenti naming convention:
* ````IDD_<NomeDocumento>: per descrivere il contenitore principale;````
* ````IDD_<NomeDocumento>_VIEW: per la descrizione della View````;
* ````IDD_<NomeDocumento> _TOOLBAR: per indicare gli oggetti Toolbar````;
* ````IDD_TG_<NomeDocumento> : per indicare gli oggetti Tile Group````;
* ````IDD_TD_<NomeDocumento> : per indicare gli oggetti Tile Dialog````;







