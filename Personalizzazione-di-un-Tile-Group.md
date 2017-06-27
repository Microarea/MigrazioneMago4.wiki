# Prima di iniziare

Per spiegare come personalizzare un Tile Group, partiamo dall'esempio descritto nel dettaglio alla pagina [Personalizzazione di un Tile Manager](https://github.com/Microarea/MigrazioneMago4/wiki/Personalizzazione-di-un-Tile-Manager).

Le personalizzazioni di un Tile Manager e di un Tile Group sono pressoché identiche, l'unica differenza tra loro consiste nell'avere un elemento grafico in più da descrivere: se si personalizza un Tile Manager si dovrà descrivere un nuovo Tile Group nel quale inserire la propria Tab Dialog. Nel caso della personalizzazione di un Tile Group, basta inserire la propria Tab Dialog dentro ad un Tile Group già definito nel layout del server document.

# Come personalizzare un tile group in json

Descrivete in json la vostra Tab Dialog. Questo equivale a:
* tradurre le istruzioni di AddLink del codice C++ in codice json come spiegato alla pagina 
[Binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati)
* promuovere la vostra Tab Dialog in una risorsa json di tipo "tile"

* Una volta descritta in json la risorsa, rimuovete o commentate il codice C++ relativo all'inserimento della Tab Dialog _CCollectionItemsTabDlg_.

* Create un nuovo file di formato tbjson in cui andremo a tradurre l'istruzione di _AddTabDialog_ appena commentata.
Il nuovo file json lo inserite nella cartella in cui sono già presenti i json relativi alla Tab Dialog _CCollectionItemsTabDlg_.

Vediamo cosa deve contenere questo file che chiamiamo IDD_COLLECTION_ITEMS.tbjson.

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare il tile group "Other Data" presente nell'anagrafica degli Articoli. 
Cerchiamo nel file interface del modulo Items, la registrazione del nostro Server Document **DItems**:

```c++
REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, DItems, IDD_ITEMS)
```

Dalla seguente registrazione, capiamo dal terzo parametro della macro REGISTER_MASTER_JSON_TEMPLATE che il file IDD_ITEMS.tbjson descrive il layout dell'anagrafica articoli. 
Il Tile Manager viene solitamente definito nel file json che descrive la "View", per cui apriamo il file IDD_ITEMS_VIEW.tbjson e recuperiamo l'id del Tile Group da personalizzare: 

```
"id": "IDC_TG_ITEMS_OTHER"
```

Una volta definito l'id della risorsa da personalizzare, nel tag "items" dovremo fornire la descrizione json degli elementi che vogliamo aggiungere al Tile Group.
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "TileGroup" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "Tile". Il contenuto del nostro file json sarà il seguente:

```
{
  "id": "IDC_TG_ITEMS_OTHER",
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