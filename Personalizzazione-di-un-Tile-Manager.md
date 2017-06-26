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

Vediamo cosa deve contenere questo file che abbiamo chiamato IDD_COLLECTION_ITEMS.tbjson:

```c++
{
  "id": "IDC_ITM_TABDLG_MISC", // qui si definisce l'id della risorsa che si vuole personalizzare
  "items": [ // qui si definiscono le risorse che si vogliono aggiungere
    {
      "type": "TileGroup", // tra le graffe inizio a descrivere la risorsa di tipo TileGroup
      "id": "IDD_TG_COLLECTION_ITEMS",
      "items": [ 
        {  // inserisco nel tile group il riferimento ad un file esterno in cui descrivo la risorsa di tipo tile
          "href": "D.Comics.Comics.CDCollectionItems.IDD_COLLECTION_ITEMS_TAB_DLG" 
        }
      ],
      "width": 300,
      "height": 300
    }
  ]
}
```

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare il tabber presente nell'anagrafica degli Articoli. 
Cerchiamo nel file interface del modulo Items, la registrazione del nostro Server Document **DItems**:

	
```c++
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DItems, IDD_ITEMS)
```

Dalla seguente registrazione, sappiamo che nel file IDD_ITEMS.tbjson troveremo la descrizione del layout dell'anagrafica articoli. Il Tile Manager viene solitamente aggiunto nel file json che descrive la "View", per cui apriamo il file IDD_ITEMS_VIEW e recuperiamo l'id assegnato al tabber.

Una volta definito l'id della risorsa da personalizzare, nel tag "items" dovremo fornire la descrizione json degli elementi che vogliamo aggiungere al Tile Manager. 
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "TileManager" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "TileGroup". 
A loro volta, le risorse di tipo "TileGroup" avranno anche loro un proprio tag "items" nel quale andremo a descrivere risorse di tipo "Tile".



