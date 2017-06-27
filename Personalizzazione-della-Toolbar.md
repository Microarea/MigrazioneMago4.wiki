# Prima di iniziare

In questa pagina vi forniremo le istruzioni da seguire per migrare l'inserimento di un bottone nella toolbar di documento.

La toolbar in Mago.net corrisponde ad un oggetto descritto in C++ mentre adesso viene descritta in json come una risorsa di tipo "Toolbar".

Partiamo da questo esempio: abbiamo un Client Document definito nella classe C++ _CDComicsReceipt_ che aggiunge un bottone alla toolbar del documento di vendita di Ricevuta Fiscale di Mago. 

In Mago.net la personalizzazione viene gestita in C++ nel metodo Customize del Client Document:

```C++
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

Le immagini in Mago4 sono in formato "png", per cui dovrete convertire il loro formato.
Se volete, potete cercare nella cartella "ERP\Core\Files\Images" un'immagine alternativa.


# Come personalizzare la toolbar in json

Partendo dall'esempio illustrato nel paragrafo precedente, iniziamo a convertire il codice C++ in json.

* Rimuovete o commentate il codice C++ relativo all'inserimento del bottone ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED.

* Rimuovete o commentate le definizioni dei tooltip dei bottoni che il tool RC2Json ha riportato nel file hjson che sta insieme ai sorgenti. Nel nostro caso elimineremo il seguente codice:

``` C++
//-------------------------------------------------------------------
//Strings:
//-------------------------------------------------------------------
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

* Create due nuovi file 

IDD_COMICS_SEARCH_RECEIPT.hjson

IDD_COMICS_SEARCH_RECEIPT.tbjson 

in cui andremo a tradurre l'istruzione di _AddButton_ appena commentata.
I nuovi file json li inserite nella cartella "JsonForms" all'interno della cartella relativa alla descrizione del vostro Client Document presente in ModuleObjects. Nel nostro verticale di esempio, i file li salviamo in: "Standard\Applications\Comics\Comics\ModuleObjects\CDComicsReceipt\JsonForms".

Vediamo cosa deve contenere il file IDD_COMICS_SEARCH_RECEIPT.tbjson.

Il file inizia definendo l'id della risorsa che si vuole personalizzare. 
Nel nostro caso vogliamo personalizzare la toolbar presente nel documento di vendita "Ricevuta Fiscale".
Cerchiamo nel file interface del modulo Sales, la registrazione del nostro Server Document **DReceipt**:

```c++
REGISTER_MASTER_JSON_TEMPLATE (szDefaultViewMode, DReceipt, IDD_SALE_DOCUMENT)
```

Dalla seguente registrazione, capiamo dal terzo parametro della macro REGISTER_MASTER_JSON_TEMPLATE che il file IDD_SALE_DOCUMENT.tbjson descrive il layout della Ricevuta Fiscale. 

>:information_source: **Nota**: Siccome il file IDD_SALE_DOCUMENT.tbjson descrive il layout di tutti i documenti di vendita, escluso il documento di Trasferimento tra depositi, dovremo ricordarci di usare il tag "activation" per abilitare la visibilità del bottone solo quando è attivo il Client Document. In altre parole, questo tag servirà a visualizzare il bottone solo nella Ricevuta Fiscale e non i tutti i documenti che usano il layout definito nel file IDD_SALE_DOCUMENT.tbjson.

La toolbar viene definita in json quando si descrive la risorsa di tipo "Frame".
Nei documenti di ERP, nella maggior parte dei casi, si fa riferimento alle risorse json di tipo "Frame" definite in Task Builder. Vi elenchiamo le principali qui di seguito:

| href | descrizione |
|    :--    |     :--  | 
| IDD_MASTER_FRAME | frame usata nelle derivazioni da _CAbstractFormDoc_ | 
| IDD_BATCH_FRAME | frame usata nelle derivazioni da _CAbstractFormDoc_ di tipo Batch Document | 
| IDD_WIZARD_FRAME | frame usata nelle derivazioni da _CWizardFormDoc_ | 
| IDD_FINDER_FRAME | frame usata nelle derivazioni da _CFinderDoc_ | 
| IDD_BSP_FRAME | frame usata nelle derivazioni da _CBusinessServiceProviderObj_ | 
| IDD_TB_ACTIVITY_FRAME | frame usata nelle derivazioni da _CTBActivityDocument_ | 

All'interno di questi file, viene gestita da Task Builder la descrizione dell'oggetto Toolbar. Prendiamo come esempio il documento di vendita: il suo layout fa riferimento alla descrizione della frame IDD_MASTER_FRAME.

La toolbar usata nella frame IDD_MASTER_FRAME è descritta nel file esterno "M.Framework.TbGes.TbGes.IDD_EXTDOC_TOOLBAR". A noi interessa recuperare il tag "id":

```json
"id": "IDD_EXTDOC_TOOLBAR"
```

Una volta individuato l'id della risorsa da personalizzare, in questo caso IDD_EXTDOC_TOOLBAR, possiamo procedere con la descrizione del bottone che vogliamo aggiungervi attraverso il nostro Client Document.

Usiamo il tag "items" per fornire la descrizione json degli elementi che vogliamo aggiungere alla Toolbar. 
Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "Toolbar" e quindi nel tag "items" dovremo definire uno o più oggetti di tipo "ToolbarButton". Il contenuto del nostro file sarà il seguente: 

```json
{
  "id": "ID_EXTDOC_TOOLBAR_MAIN",
  "items": [
    {
      "activation": "Defined('CDComicsbIsActive')",
      "icon": "Image.ERP.Core.Images.25x25.LoadDocument.png",
      "id": "ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED",
      "name": "RicercatoreFumettiDaConsegnare",
      "text": "Carica Fumetti",
      "hint": "Carica Fumetti",
      "type": "ToolbarButton"
    }
  ]
}
```
Vediamo uno per uno i tag json:

| tag| descrizione |
|    :--    |     :--  | 
| activation | Può contenere una condizione di tipo booleano oppure una funzione "Defined('myVar')" che stabilisce quando il bottone deve essere aggiunto alla Toolbar. Nel caso dei Client Document occorre usare la funzione "Defined('myVar')" dove myVar è una variabile di tipo _DataBool_ che viene dichiarata, valorizzata e registrata nel Client Document. | 
| icon | Contiene una stringa relativa al namespace dell'immagine che si vuole assegnare al proprio bottone. | 
| id | ID identificativo del proprio bottone. | 
| name | Contiene una stringa che verrà usata per comporre il namespace del bottone. | 
| text | Contiene una stringa che verrà usata come testo da visualizzare sul bottone. | 
| hint | Contiene una stringa che verrà usata come tooltip del bottone. | 
| type | Nel caso del bottone di Toolbar, questo tag viene valorizzato con la parola chiave "ToolbarButton". | 


Il file IDD_COMICS_SEARCH_RECEIPT.hjson contiene la dichiarazione delle risorse coinvolte nel tbjson:

```xml
#pragma once
#include <TbNameSolver\TBResourcesMap.h>
#define IDD_COMICS_SEARCH_RECEIPT 
        GET_IDD(IDD_COMICS_SEARCH_RECEIPT, D.Comics.Comics.CDComicsReceipt)
#define ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED 
        GET_ID(ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED)
```

* Ora che abbiamo completato la descrizione json, dobbiamo registrare questa personalizzazione nel file ClientDocumentObjects.xml presente nella cartella ModuleObject:


```xml
  <ClientForms>
    <ClientForm 
        name="D.Comics.Comics.CDComicsReceipt.IDD_COMICS_SEARCH_RECEIPT" 
        server="IDD_SALE_DOCUMENT"/>
  </ClientForms>
```

Con questa registrazione, si definisce il collegamento tra:
* il nuovo file tbjson creato contenente la descrizione della nostra personalizzazione
* il file tbjson più esterno contenente la descrizione del layout del server document


Nel tag "name" indichiamo il namespace del nuovo file json che descrive la nostra personalizzazione.

Nel tag "server" indichiamo l'ultimo token del namespace del file json che descrive il layout del server document.


# Personalizzare un bottone dropdown di Toolbar

Nel nostro esempio, abbiamo aggiunto da Client Document un bottone relativo ad un travaso chiamato "Carica Fumetti" al documento di vendita di Ricevuta Fiscale. 

Con la revisione della UX di Mago4, tutti i travasi sono organizzati nel bottone di Toolbar "Carica" di tipo dropdown.
Per seguire la filosofia di Mago4, potremmo quindi personalizzare il bottone "Carica" piuttosto che aggiungere un nuovo bottone alla toolbar. Vediamo qui di seguito come fare.

Partiamo dalle istruzioni descritte in dettaglio al paragrafo precedente. L'unica sostanziale differenza la troviamo nel contenuto del file IDD_COMICS_SEARCH_RECEIPT.tbjson che descrive il tipo di personalizzazione da apportare al layout del server document. 

In questo caso andremo a personalizzare il bottone "Carica" identificato dall'id ID_INVOICE_DOC_LOAD_DOCUMENT. 

Una volta definito l'id della risorsa da personalizzare, nel tag "items" dovremo fornire la descrizione json degli elementi che vogliamo aggiungere al Toolbar Button. Il tag "items" corrisponde ad una lista di elementi. Il tipo di questi elementi dipende dal tipo di risorsa su cui si lavora. In questo caso la risorsa è un oggetto di tipo "ToolbarButton" con attiva la seguente proprietà

```
"isDropdown": true
```

quindi nel tag "items" dovremo definire uno o più oggetti di tipo "MenuItem". 

Il contenuto del nostro file IDD_COMICS_SEARCH_RECEIPT.tbjson sarà il seguente:

```json
{
  "id": "ID_INVOICE_DOC_LOAD_DOCUMENT",
  "items": [
    {
      "activation": "Defined('CDComicsbIsActive')",
      "id": "ID_RECLASS_BTN_RESEARCH_COMICS_TO_BE_DELIVERED",
      "text": "Carica Fumetti",
      "type": "MenuItem"
    }
  ]
}
```