In questa pagina vi forniremo le istruzioni da seguire per personalizzare un Body Edit in json dal vostro Client Document.

Il Body Edit in Mago.net corrisponde ad un oggetto descritto in C++ mentre adesso viene descritto in json come una risorsa di tipo "BodyEdit".

Partiamo da questo esempio: abbiamo un Client Document definito nella classe C++ _CDSaleDocumentInventoryAccountingTransaction_ che aggiunge una colonna al Body Edit delle righe dei documenti di vendita.

In Mago.net la personalizzazione viene gestita in C++ nel metodo CustomizeBodyEdit del Client Document:

```c++
//-----------------------------------------------------------------------------
void CDSaleDocumentInventoryAccountingTransaction::CustomizeBodyEdit(CBodyEdit* pBE)
{
	if (!pBE->IsKindOf(RUNTIME_CLASS(CSaleDocBodyEditRows)))
		return;

	CSaleDocBodyEditRows* pDetailBE  = (CSaleDocBodyEditRows*)pBE;
	TSaleDocDetail*       pDetailDoc = (TSaleDocDetail*) pBE->GetDBT()->GetRecord();

	ColumnInfo* pColInfo = pDetailBE->AddColumn 
	(
		_NS_CLN("ActualRetailPrice"), 
		_TB("Current Retail Price Phase1"), 
		0,	
		IDC_SALE_DOC_ACTUALRETAILPRICE,	
		&(pDetailDoc->f_ActualRetailPrice),	
		RUNTIME_CLASS(CNACurrencyEdit)
	);
	pColInfo->SetStatus(STATUS_HIDDEN | STATUS_GRAYED);
}
```


# Come personalizzare l'oggetto Body Edit

Partendo dall'esempio illustrato nel paragrafo precedente, iniziamo a convertire il codice C++ in json.

* Rimuovete o commentate il codice C++ relativo all'inserimento delle colonne nel Body Edit.

* Create due nuovi file 

IDD_SALE_DOC_BE_RETAIL.hjson

IDD_SALE_DOC_BE_RETAIL.tbjson 

in cui andremo a tradurre l'istruzione di _AddColumn_ appena commentata.
I nuovi file json li inserite nella cartella "JsonForms" all'interno della cartella relativa alla descrizione del vostro Client Document presente in ModuleObjects. Nel nostro caso di esempio, i file li salviamo in: "ERP\InventoryAccounting\ModuleObjects\CDSaleDocumentInventoryAccountingTransaction\JsonForms".

Vediamo cosa deve contenere il file IDD_SALE_DOC_BE_RETAIL.tbjson.

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare l'oggetto Body Edit presente nei documenti di vendita.

Cerchiamo nel file interface del modulo Sales, la registrazione dei documenti di vendita.
Guardando il terzo parametro della macro REGISTER_MASTER_JSON_TEMPLATE, notiamo che tutti i documenti di vendita, eccetto il documento di trasferimento tra depositi, usano il layout descritto nel file IDD_SALE_DOCUMENT.

L'oggetto Body Edit viene descritto all'interno della Tile Dialog con titolo "Righe". Apriamo il file IDD_TD_SALE_DOC_DETAIL.tbjson che descrive la Tile Dialog delle Righe e recuperiamo l'id del Body Edit:

```json
"id": "IDC_DOC_BODY_DETAIL"
```

Una volta individuato l'id della risorsa da personalizzare, in questo caso IDC_DOC_BODY_DETAIL, possiamo procedere con la descrizione delle colonne da aggiungere.

Usiamo il tag "items" per fornire la descrizione json degli elementi che vogliamo aggiungere al Body Edit. 
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "BodyEdit" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "ColTitle". Il contenuto del nostro file sarà il seguente: 

```json
{
  "id": "IDC_DOC_BODY_DETAIL",
  "items": [
    {
      "binding" : {
        "datasource" : "Detail.NewCol"
      },
      "controlClass": "StringEdit",
      "id": "IDC_SALE_DOC_NEW_COL",
      "text": "Title",
      "name": "Name",
      "type": "ColTitle",
      "hidden": true,
      "grayed": true
    }
  ]
}
```

* Ora che abbiamo completato la descrizione json, dobbiamo registrare questa personalizzazione nel file ClientDocumentObjects.xml presente nella cartella ModuleObject:

```xml
<ClientForms>
 <ClientForm 
   name="D.ERP.InventoryAccounting.CDSaleDocumentInventoryAccountingTransaction.IDD_SALE_DOC_BE_RETAIL"
   server="IDD_SALE_DOCUMENT" />
</ClientForms>
```

Con questa registrazione, si definisce il collegamento tra:
* il nuovo file tbjson creato contenente la descrizione della nostra personalizzazione
* il file tbjson più esterno contenente la descrizione del layout del server document

Nel tag "name" indichiamo il namespace del nuovo file json che descrive la nostra personalizzazione.

Nel tag "server" indichiamo l'ultimo token del namespace del file json che descrive il layout del server document.

