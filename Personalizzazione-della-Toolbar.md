# Prima di iniziare

In questa pagina vi forniremo le istruzioni da seguire per migrare l'inserimento di un bottone nella toolbar di documento.

La toolbar in Mago.net corrispondeva ad un oggetto descritto in C++ mentre adesso viene descritta in json.

Partiamo da questo esempio: abbiamo un Client Document definito nella classe C++ _CDComicsReceipt_ che aggiunge un bottone alla toolbar del documento di vendita di Ricevuta Fiscale di Mago. 

In Mago.net la personalizzazione viene gestita in C++ nel metodo Customize del Client Document:

```C++
//-----------------------------------------------------------------------------
void CDComicsReceipt::Customize()
{
	AddButton
	(
		ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED, 
		IMGSET_CREATE_DOCUMENT4, 
		_NS_TOOLBARBTN("RicercatoreFumettiDaConsegnare")
	);
}
```

Le immagini in Mago4 sono in formato "png", per cui dovrete convertirle di formato oppure potrete cercarne un'altra tra quelle già presenti in Mago nella cartella "ERP\Core\Files\Images".


# Come personalizzare la toolbar in json

Partendo dall'esempio illustrato nel paragrafo precedente, iniziamo a convertire il codice C++ in json.

* Rimuovete o commentate il codice C++ relativo all'inserimento del bottone ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED.

* Create un nuovo file di formato tbjson in cui andremo a tradurre l'istruzione di _AddButton_ appena commentata.
Il nuovo file json lo inserite nella cartella in cui sono già presenti i json relativi alla descrizione del layout della popup che verrà aperta al click del vostro bottone. Se invece il vostro bottone non apre nessuna finestra, create una nuova cartella "JsonForms" all'interno della cartella relativa alla descrizione del vostro Client Document presente in ModuleObjects. Nel nostro verticale di esempio, il nuovo file json lo salviamo in: "Standard\Applications\Comics\Comics\ModuleObjects\CDComicsReceipt\JsonForms".

* Rimuovete la definizione di GET_IDS non più necessaria in Mago4

``` C++
//-----------------------------------------------------------------------------------------------------
//Strings:
//-----------------------------------------------------------------------------------------------------
#ifdef _COMICS_COMICSDOCUMENTS_EXT
static UINT IDS_ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED = 
       GET_IDS
       (
              ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED, 
              _TB_STRING("Carica Fumetti\nCarica Fumetti"), 
              L"\\Comics\\Comics\\Documents\\UICDComicsReceipt.hjson"
       );
#endif
```

Vediamo cosa deve contenere questo file che chiamiamo IDD_COMICS_SEARCH_RECEIPT.tbjson.

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare la toolbar presente nel documento di vendita "Ricevuta Fiscale".
Cerchiamo nel file interface del modulo Sales, la registrazione del nostro Server Document **DReceipt**:

```c++
REGISTER_MASTER_JSON_TEMPLATE (szDefaultViewMode, DReceipt, IDD_SALE_DOCUMENT)
```

Dalla seguente registrazione, capiamo dal terzo parametro della macro REGISTER_MASTER_JSON_TEMPLATE che il file IDD_SALE_DOCUMENT.tbjson descrive il layout della Ricevuta Fiscale.
La toolbar viene aggiunta in json quando si sta descrivendo la risorsa di tipo "Frame".
Nei documenti gestionali, nella maggior parte dei casi, facciamo riferimento agli oggetti "Frame" definiti da Task Builder:

```
"href": "M.Framework.TbGes.TbGes.IDD_MASTER_FRAME"
"href": "M.Framework.TbGes.TbGes.IDD_FINDER_FRAME"
"href": "M.Framework.TbGes.TbGes.IDD_WIZARD_FRAME"
"href": "M.Framework.TbGes.TbGes.IDD_BATCH_FRAME"
"href": "M.Framework.TbGes.BSP.IDD_BSP_FRAME"
"href": "M.Framework.TbGes.TBActivityDocument.IDD_TB_ACTIVITY_FRAME"
```

Queste risorse json aggiungono riferimento alla toolbar di default.
Ad esempio, 

```
"items": [
	   {
		"href": "M.Framework.TbGes.TbGes.IDD_EXTDOC_TOOLBAR"
	   }
	]
```

Nella maggior parte dei documenti di Mago, la toolbar di un documento è descritta in json da Task Builder. Nei file json gestionali ne aggiungiamo il riferimento solo quando abbiamo la necessità di aggiungere altri bottoni a quelli di default.


 viene solitamente definito nel file json che descrive la "View", per cui apriamo il file IDD_ITEMS_VIEW.tbjson e recuperiamo l'id del tabber da personalizzare: 

```
"id": "IDC_ITM_TABDLG_MISC"
```

Una volta definito l'id della risorsa da personalizzare, nel tag "items" dovremo fornire la descrizione json degli elementi che vogliamo aggiungere al Tile Manager. 
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "TileManager" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "TileGroup". Quindi aggiungiamo le seguenti descrizioni: 

```
{
  "id": "ID_EXTDOC_TOOLBAR_MAIN",
  "items": [
      {
        "id": "ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED",
        "text": "Carica Fumetti",
        "type": "MenuItem"
      }
  ]
}
```

* Ora che abbiamo completato la descrizione json, dobbiamo registrare questa personalizzazione nel file ClientDocumentObjects.xml presente nella cartella ModuleObject:


```xml
<ClientForms>
    <ClientForm 
          name="D.Comics.Comics.CDCollectionItems.IDD_COLLECTION_ITEMS" 
          server="IDD_ITEMS"
    />
</ClientForms>
```

Con questa registrazione, si definisce il collegamento tra:
* il nuovo file tbjson creato contenente la descrizione della nostra personalizzazione
* il file tbjson più esterno contenente la descrizione del layout del server document

