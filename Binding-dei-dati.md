# Prima di iniziare
In questa pagina presentiamo i vari step da seguire per riuscire ad eliminare tutto il codice inserito nei metodi:
* BuildDataControlLinks
* Customize

# Primi passi nel codice json

Prenderemo come esempio un semplice documento dal nome "Boxes" il cui layout viene definito in una classe derivata da CMasterFormView e contiene:
* alcuni AddLink di campi in testa
* un AddLink di un CTabManager con due tab dialog:
  * la prima CTabDialog, che chiameremo "Collections", ha un body edit
  * la seconda CTabDialog, che chiameremo "Entries", anch'essa ha un body edit

Nella seguente immagine potete vedere come si presenta il documento in stile Mago.net con la piattaforma di Mago4:

[[screenshots/BoxesNoOutline.png]]


Partiamo dai file json generati al passo precedente con il tool RC2Json-CE.

Il layout del documento "Boxes" veniva descritto nel file "UIBoxes.rc" dalle seguenti risorse:
* IDD_BOXES: associata alla classe CMasterFormView 
* IDD_BOX_COLLECTIONS: associata alla prima CTabDialog inserita nel CTabManager
* IDD_BOX_ENTRIES: associata alla seconda CTabDialog inserita nel CTabManager

Lo strumento RC2Json ha generato i corrispondenti file in formato .tbjson:
* IDD_BOXES
* IDD_BOX_COLLECTIONS
* IDD_BOX_ENTRIES

Il passaggio al formato json ci permette di sfruttare un linguaggio sintatticamente più ricco. Possiamo arricchire i file generati precedentemente dal tool con specifici tag dedicati alle informazioni che prima gestivamo nel codice C++.

Per iniziare questo lavoro si possono seguire due strade:
1. alla pagina [M4Controls-CE](https://github.com/Microarea/M4Controls-CE) mettiamo a vostra disposizione uno strumento in grado di leggere i vostri file C++. Questo strumento propone un primo arricchimento del file json di partenza con le informazioni ricavate dalla lettura dei sorgenti.
2. potete lavorare su ogni singola risorsa json usando l'editor di Task Builder Studio. Maggiori dettagli li trovate alla pagina [Json Editor](https://github.com/Microarea/MigrazioneMago4/wiki/Json-Editor). Oppure senza usare l'editor, si può lavorare direttamente sul codice json.

# Binding dei dati

Dobbiamo eliminare ogni singolo AddLink dal codice C++, per cui iniziamo a vedere come tradurre la seguente istruzione:

```Markdown
AddLink
(
	IDC_BOXES_CREATION_DATE,
	RDC(pMasterRecord, f_CreationDate),
	RUNTIME_CLASS(CDateEdit)
);
```

In formato tbjson diventa:

```Markdown
 {
         "binding" : {
            "datasource" : "DBTBoxes.DataCreazione"
         },
         "type" : "Edit",
         "controlClass" : "DateEdit",
         "width" : 56,
         "height" : 12,
         "id" : "IDC_BOXES_CREATION_DATE",
         "autoHScroll" : true,
         "x" : 362,
         "y" : 24
}
```

Escludendo quei tag che traducono le proprietà già presenti nel formato rc, ci soffermeremo sui seguenti tag che ci permettono di eliminare da codice l'istruzione di AddLink:
* "binding"
* "type"
* "controlClass"

## TAG "binding"
Il tag "binding" ci permette di assegnare alla risorsa grafica il relativo DataObj attraverso la valorizzazione del suo tag interno "datasource". 

A seconda del DataObj che viene registrato con l'azione di AddLink, avremo regole diverse da seguire. Vi proponiamo qui di seguito dei piccoli esempi per ciascun caso:
* [Come descrivere un AddLink di un campo di SqlRecord](https://github.com/Microarea/MigrazioneMago4/wiki/AddLink-di-un-campo-di-SqlRecord)
* [Come descrivere un AddLink di un membro di classe](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-di-un-membro-di-classe)
* [Gestione degli Hot Link e le loro decodifiche](https://github.com/Microarea/MigrazioneMago4/wiki/Hot-Link-e-la-loro-decodifica)
* [Come descrivere un AddLink di un body edit](https://github.com/Microarea/MigrazioneMago4/wiki/Come-descrivere-un-AddLink-di-un-body-edit)


## TAG "type"
Nel tag "type" viene identificato il tipo di risorsa grafica.

Qui viene fornito un elenco delle risorse grafiche disponibili:

todo: vedi #define enum presente in TB

| type | corrispondente in C++ |
|    :--    |    --:    |
|  View  |  testo 2  |
|  Label  |  testo 2  |
|  Button  |  testo 2  |
|  PdfButton  |  testo 2  |
|  BeButton  |  testo 2  |
|  BeButtonRight  |  testo 2  |
|  SaveFileButton  |  testo 2  |
|  Image  |  testo 2  |
|  Group  |  testo 2  |
|  Radio  |  testo 2  |
|  Check  |  testo 2  |
|  Combo  |  testo 2  |
|  Edit  |  testo 2  |
|  Toolbar  |  testo 2  |
|  ToolbarButton  |  testo 2  |
|  Tabber  |  testo 2  |
|  Tab  |  testo 2  |
|  BodyEdit  |  testo 2  |
|  Radar  |  testo 2  |
|  HotLink  |  testo 2  |
|  Table  |  testo 2  |
|  ColTitle  |  testo 2  |
|  Cell  |  testo 2  |
|  List  |  testo 2  |
|  CheckList  |  testo 2  |
|  Tree  |  testo 2  |
|  TreeNode  |  testo 2  |
|  Menu  |  testo 2  |
|  MenuItem  |  testo 2  |
|  ListCtrl  |  testo 2  |
|  ListCtrlItem  |  testo 2  |
|  ListCtrlDetails  |  testo 2  |
|  Spin  |  testo 2  |
|  StatusBar  |  testo 2  |
|  SbPane  |  testo 2  |
|  MainMenu  |  testo 2  |
|  AuxRadarToolbar  |  testo 2  |
|  Frame  |  testo 2  |
|  RadarFrame  |  testo 2  |
|  PrintDialog  |  testo 2  |
|  Dialog  |  testo 2  |
|  PropertyDialog  |  testo 2  |
|  GenericWndObj  |  testo 2  |
|  RadarHeader  |  testo 2  |
|  FileDialog  |  testo 2  |
|  BETreeCell  |  testo 2  |
|  MultiChart  |  testo 2  |
|  TreeAdv  |  testo 2  |
|  TreeNodeAdv  |  testo 2  |
|  MailAddressEdit  |  testo 2  |
|  WebLinkEdit  |  testo 2  |
|  AddressEdit  |  testo 2  |
|  TreeAdv  |  testo 2  |
|  EasyBuilderToolbar  |  testo 2  |
|  FloatingToolbar  |  testo 2  |
|  MSCombo  |  testo 2  |
|  UploadFileButton  |  testo 2  |
|  ProgressBar  |  testo 2  |
|  CaptionBar  |  testo 2  |
|  RadioGroup  |  testo 2  |
|  Panel  |  testo 2  |
|  TabbedToolbar  |  testo 2  |
|  NamespaceEdit  |  testo 2  |
|  Constants  |  testo 2  |
|  Tile  |  testo 2  |
|  TileGroup  |  testo 2  |
|  TileManager  |  testo 2  |
|  TilePanel  |  testo 2  |
|  LayoutContainer  |  testo 2  |
|  HeaderStrip  |  testo 2  |
|  PropertyGrid  |  testo 2  |
|  PropertyGridItem  |  testo 2  |
|  TreeBodyEdit  |  testo 2  |
|  StatusTile  |  testo 2  |
|  HotFilter  |  testo 2  |
|  StatusTilePanel  |  testo 2  |
|  Splitter  |  testo 2  |
|  DockingPane  |  testo 2  |

[Elenco dei tipi json][WndObjType]


## TAG "controlClass"
Nel tag "controlClass" viene riportata l'informazione del tipo di control che deve essere creato.

todo: 
* come si traduce in json 
* come si registrano i control che non sono di TB

# Non tutto si può descrivere in json

todo: parlare dei metodi virtuali di documento:
* OnParsedControlCreated
* ....






