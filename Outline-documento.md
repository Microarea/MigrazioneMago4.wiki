In questo passo della migrazione completiamo la descrizione del layout grafico dei nostri documenti
introducendo l’uso di un "contenitore", un file tbjson, che elenca gli elementi che compongono l’interfaccia del documento, frame, toolbar, view, ecc.

Non sarà più necessario dichiarare ed implementare nei verticali, classi C++ che gestiscono gli elementi grafici descritti dai file json, infatti l’ultimo passaggio sarà l’eliminazione dai file Ui<MioDocmuneto>* della dichiarazione ed implementazione delle View, Toolbar, TabDialog, Tabber, ecc.

[[screenshots/DescrizioneLayout.PNG]]

Quello che vedremo in questa pagina è un esempio di creazione della struttura dell’interfaccia di un documento attraverso l’uso di EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json.
Potete seguire tutte tutti le istruzioni necessarie per l’installazione e l’uso del tool, nella seguente pagina: http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx.

L’esempio è stato realizzato partendo da una applicazione realizzata in Taskbuilder.net, per la quale sono stati eseguiti i primi 2 passaggi indicati nella sezione “Come effettuare la migrazione”, nella documentazione “Migrazione da TB.net a TB Studio” (https://github.com/Microarea/MigrazioneMago4/wiki ), in realtà i passi che seguono possono essere applicati in generale per la creazione di un nuovo documento realizzato con TB Studio.

Il documento che useremo è Boxes, realizzato con Taskbuilder.net, la sua struttura è formata dai seguenti elementi:  
* IDD_BOXES che conteneva tutti i dati di testa del documento ed un tabber;
* IDD_BOX_COLLECTIONS (scheda collezioni), IDD_BOX_ENTRIES (scheda movimenti) che sono relative a due tabdialog, agganciate al tabber.

Questo è l’aspetto del documento prima di effettuare le modifiche.


[[screenshots/BoxesNoOutline.png]]

La struttura finale dell’interfaccia sarà descritta da un insieme di file json, nidificati attraverso l'utilizzo del tag href, nel seguente modo:

[[screenshots/StrutturaView.png]]

È importante evidenziare che in questo esempio abbiamo scelto di suddividere la descrizione della interfaccia in tanti file, uno per ogni TileDialog (IDD_BOX_COLLECTIONS, IDD_BOX_ENTRIES), uno per il TileManager (IDD_BOXES_TABBER) uno per la View (IDD_BOXES_VIEW), in realtà questo non è obbligatorio, si potrebbe utilizzare un unico file all’interno del quale al posto di un elenco di referenze ad altri file descrittivi, ci sarebbe la descrizione dell’intera interfaccia.

Aprite Easy Studio Designer e Posizionatevi nel pannello destro e cercate nell’albero della finestra “Form Explorer” la vostra applicazione.

[[screenshots/Inizio.png]]

Nella nostra struttura IDD_BOXES è associato alla View principale di documento:

````
//-----------------------------------------------------------------------------
IMPLEMENT_DYNCREATE(CBoxesView, CMasterFormView)

//-----------------------------------------------------------------------------
BEGIN_MESSAGE_MAP(CBoxesView, CMasterFormView)
	//{{AFX_MSG_MAP(CBoxesView)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

//-----------------------------------------------------------------------------
CBoxesView::CBoxesView()
	:
	CMasterFormView(_NS_VIEW("CBoxesView"), IDD_BOXES)
{}
````

Come anticipato abbiamo effettuato parte della migrazione utilizzando il tool M4Controls-CE (https://github.com/Microarea/M4Controls-CE), il tool converte IDD_BOXES che era di tipo  View , in Tile, quando,  come nel nostro caso, la View conteneva nella BuildDataControlLinks() degli addlink, nel nostro caso ci sono gli AddLink dei dati di testa.

Il primo passo, per pulizia, sarà la creazione di una Tile (IDD_TD_BOXES) che conterrà tutti dati di testa, alla creazione selezioniamo come tipo “Tile_Standard”, nella seguente pagina c’è un esempio di creazione di una Form passo passo :  http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner-YourFirstJsonForm.ashx :

[[screenshots/NewTile.png]]

Spostiamo gli elementi grafici di testa nella Tile nuova ed infine possiamo eliminare la Tile di partenza, in genere nei sorgenti del nostro ERP utilizziamo la seguenti naming  convention:

* ````IDD_<NomeDocumento>: per descrivere il contenitore principale;````
* ````IDD_<NomeDocumento>_VIEW: per la descrizione della View````;
* ````IDD_<NomeDocumento> _TOOLBAR: per indicare gli oggetti Toolbar````;
* ````IDD_TG_<NomeDocumento> : per indicare gli oggetti Tile Group````;
* ````IDD_TD_<NomeDocumento> : per indicare gli oggetti Tile Dialog````;

Ora ci occupiamo di creare la View,  tasto destro sul nodo del documento scegliamo Add, selezioniamo il nome della nuova Tile e selezioniamo come tipo “View”:

[[screenshots/NewView.png]]

Dentro la alla View aggiungiamo un tile group che contiene la tile di testa IDD_TD_BOXES. 

[[screenshots/AddTileGroup.PNG]]

Nel pannello delle proprietà impostiamo il nome al tile group IDC_TG_HEADER_BOXES, e adesso aggiungiamo la tile creata poco sopra:

[[screenshots/AddTileFromFileSystem.PNG]]

Nel riquadro code dell’editor apparirà la reference alla Tile:

[[screenshots/AddTileToTileGroupCodeEditor.png]]

Ora non resta che inserire Selettore, in TaskBuilder.Net, usavamo una derivazione di  CTabManager:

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
In TaskBuilder4 utilizziamo CTileManager, quindi provvediamo all’inserimento:

[[screenshots/AddTileGrpInTileMng.PNG]]

Ed infine abbiamo inserito le due Tile agganciate alle due schede, abbiamo ottenuto la descrizione delle View completa in json:

[[screenshots/StrutturaView.png]]

Passiamo ora alla definizione del contenitore, come spiegato prima, tasto destro sul nome progetto, Add, inseriamo il nome dell’elemento, si può scegliere a questo punto se generare un contenitore nuovo ( scegliendo nella sezione Type new )  oppure se si desidera estenderne una già definita in TaskBuilder.

Nell’interface del progetto:
````
BEGIN_DOCUMENT (_NS_DOC("Boxes"), TPL_NO_PROTECTION)
  REGISTER_MASTER_TEMPLATE   (szDefaultViewMode,	 DBoxes, CMasterFrame,	CBoxesView)
  REGISTER_BKGROUND_TEMPLATE (szBackgroundViewMode,DBoxes)
END_DOCUMENT ()
````
Per il documento DBoxes era stata scelta la classe CMasterFrame quindi alla creazione selezioniamo IDD_MASTER_FRAME:
[[screenshots/NewFrameFromHRef.png]]

Nel riquadro in basso:

````
  "href": "M.Framework.TbGes.TbGes.IDD_MASTER_FRAME",
  "type": "Frame",
  "items": [
    {
      "href": "IDD_BOXES_VIEW"
    }
  ]
}
````




Quello che vedremo in questa pagina è un esempio di creazione della struttura dell’interfaccia di un documento attraverso:
 

Ora modifichiamo il file Comics\Comics\Documents\UIBoxes.hjson per includere i file hjson di tutte le  risorse create nell’editor.

Ancora un ultimo passo cambiare la registrazione del documento nell’interface e includere il file Comics\Comics\Documents\UIBoxes.hjson:

````
BEGIN_DOCUMENT (_NS_DOC("Boxes"), TPL_NO_PROTECTION)
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DBoxes, IDD_BOXES)
REGISTER_BKGROUND_TEMPLATE	(szBackgroundViewMode,	DBoxes)
END_DOCUMENT()
````

A questo punto possiamo far pulizia nel sorgente eliminando la definizione ed implementazione della CMasterFormView, CTabManager, CBodyEdit e CTabDialog nel nostro caso abbiamo eliminato anche il file UIBoxes.cpp e. h perche' non contenevano piu' nulla.

Una volta effettuate tutte le operazioni indicate in questa pagina, si puo pensare ad una riorganizzazione della interfaccia, per affrontare tale argomento si puo' leggere: [[Concetti generali|Concetti generali sulla gestione del Layout]]
















