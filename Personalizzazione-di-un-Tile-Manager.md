# Prima di iniziare

In questa pagina vi forniremo le istruzioni da seguire per migrare l'inserimento di una Tab Dialog nel tabber di un documento di Mago.

Il tabber in Mago.net corrispondeva ad un oggetto descritto in C++ del tipo CTabManager. 
Invece ora il tabber è un oggetto descritto in json che contiene al suo interno uno o più Tile Group.

Partiamo da questo esempio: abbiamo un Client Document definito nella classe C++ _CDCollectionItems_ che aggiunge una Tab Dialog all'anagrafica degli Articoli di Mago. 

In Mago.net la personalizzazione viene gestita in C++ nel metodo Customize del Client Document:

```C++
//-----------------------------------------------------------------------------
void CDCollectionItems::Customize()
{
	AddTabDialog
	(
		IDD_COLLECTION_ITEMS_TAB_DLG, 
		RUNTIME_CLASS(CCollectionItemsTabDlg), 
		_NS_TABMNG("ItemsTileManager")
	);
}
```

Fate attenzione che, a causa del porting a Mago4, non sono più garantite le corrispondenze dei namespace tra le risorse Mago.net e Mago4. 
Di conseguenza potreste non visualizzare alcune vostre personalizzazioni solo perché il namespace del tabber è cambiato, come nell'esempio appena fornito. 

Per visualizzare velocemente la vostra Tab Dialog prima di iniziare il porting, potreste semplicemente commentare o rimuovere il terzo parametro dell'istruzione AddTabDialog che diventa:


```C++
//-----------------------------------------------------------------------------
void CDCollectionItems::Customize()
{
	AddTabDialog
	(
		IDD_COLLECTION_ITEMS_TAB_DLG, 
		RUNTIME_CLASS(CCollectionItemsTabDlg)
	);
}
```

In questo modo la Tab Dialog verrà visualizzata nel primo tabber che trova nel layout del server document.


# Come personalizzare un tabber in json

Partendo dall'esempio illustrato nel paragrafo precedente, iniziamo a convertire il codice C++ in json.

Descrivete in json la vostra Tab Dialog. Questo equivale a:
* tradurre le istruzioni di AddLink del codice C++ in codice json come spiegato alla pagina 
[Binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati)
* promuovere la vostra Tab Dialog in una risorsa json di tipo "tile"

* Una volta descritta in json la risorsa, rimuovete o commentate il codice C++ relativo all'inserimento della Tab Dialog _CCollectionItemsTabDlg_.

* Create un nuovo file di formato tbjson in cui andremo a tradurre l'istruzione di _AddTabDialog_ appena commentata.
Il nuovo file json lo inserite nella cartella in cui sono già presenti i json relativi alla Tab Dialog _CCollectionItemsTabDlg_.

Vediamo cosa deve contenere questo file che chiamiamo IDD_COLLECTION_ITEMS.tbjson.

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare il tabber presente nell'anagrafica degli Articoli. 
Cerchiamo nel file interface del modulo Items, la registrazione del nostro Server Document **DItems**:

```c++
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DItems, IDD_ITEMS)
```

Dalla seguente registrazione, capiamo dal terzo parametro della macro REGISTER_MASTER_JSON_TEMPLATE che il file IDD_ITEMS.tbjson descrive il layout dell'anagrafica articoli. 
Il Tile Manager viene solitamente definito nel file json che descrive la "View", per cui apriamo il file IDD_ITEMS_VIEW.tbjson e recuperiamo l'id del tabber da personalizzare: 

```
"id": "IDC_ITM_TABDLG_MISC"
```

Una volta definito l'id della risorsa da personalizzare, nel tag "items" dovremo fornire la descrizione json degli elementi che vogliamo aggiungere al Tile Manager. 
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "TileManager" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "TileGroup". Quindi aggiungiamo le seguenti descrizioni: 

```
{
  "id": "IDC_ITM_TABDLG_MISC",
  "items": [
    {
      "type": "TileGroup", // tipo risorsa
      "id": "IDD_TG_COLLECTION_ITEMS", 
      "hint": "Collections", 
      "icon": "Image.Comics.Comics.Images.25x25.Collections.png",
      "layoutType": 4 /*VBOX*/, 
      "width": 300,
      "height": 300
    }
  ]
}
```

Arrivati fino a qui, abbiamo semplicemente inserito un nuovo Tile Group vuoto nel tabber degli Articoli. Per inserire la nostra Tab Dialog, dovremo aggiungere il tag "items" nella descrizione del Tile Group e aggiungere il riferimento al file json in cui abbiamo descritto la Tab Dialog _CCollectionItemsTabDlg_.


```c++
{
  "id": "IDC_ITM_TABDLG_MISC",
  "items": [
    {
      "type": "TileGroup",
      "id": "IDD_TG_COLLECTION_ITEMS",
      "name": "Collections",
      "hint": "Collections",
      "icon": "Image.Comics.Comics.Images.25x25.Collections.png",
      "layoutType": 4 /*VBOX*/,
      "width": 300,
      "height": 300,
      "items": [ 
        {
          "href": "D.Comics.Comics.CDCollectionItems.IDD_COLLECTION_ITEMS_TAB_DLG" 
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

Nel tag "name" indichiamo il namespace del nuovo file json che descrive la nostra personalizzazione.

Nel tag "server" indichiamo l'ultimo token del namespace del file json che descrive il layout del server document.