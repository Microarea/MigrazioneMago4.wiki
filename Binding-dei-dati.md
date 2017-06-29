# Prima di iniziare
In questa pagina presentiamo i vari step da seguire per eliminare le classi C++ che descrivono il layout dei nostri documenti.

Il nostro obiettivo è quello di descrivere il layout di un documento interamente nei file tbjson.
Vedremo qui di seguito come tradurre in json le istruzioni di AddLink e AddColumn. 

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
2. potete lavorare su ogni singola risorsa json usando l'editor di Task Builder Studio. Maggiori dettagli li trovate alla pagina [Json Editor](https://github.com/Microarea/MigrazioneMago4/wiki/Easy-Studio-Json-Designer). Oppure senza usare l'editor, si può lavorare direttamente sul codice json. Fate attenzione al fatto che il linguaggio json è case sensitive.

Se scegliete la prima strada, lo strumento M4Controls-CE vi proporrà un primo aggiornamento dei file tbjson con i tag relativi al binding dei dati. Dopo averlo usato, dovrete confrontare il risultato proposto dal tool con il vostro codice C++. 

Se scegliete la seconda strada, avete modo di visualizzare ogni maschera attraverso l'editor Json. Con l'editor potrete estendere i vostri file sfruttando un'interfaccia grafica che vi permette di visualizzare la maschera e cambiarne le proprietà.

Indipendentemente dalla strada che sceglierete di seguire, prima di eliminare ogni singola riga di codice, vi consigliamo di verificare di aver tradotto in json tutte le proprietà definite in C++.

# Binding dei dati

Dobbiamo eliminare ogni singolo AddLink dal codice C++, per cui iniziamo a vedere come tradurre la seguente istruzione:

```C++
AddLink
(
	IDC_BOXES_CREATION_DATE,
	RDC(pMasterRecord, f_CreationDate),
	RUNTIME_CLASS(CDateEdit)
);
```

In formato tbjson diventa:

```Json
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

Il tag "type" pilota il tipo di oggetto grafico che il motore json deve creare. 
Nel nostro AddLink di esempio, il dato è un campo modificabile dall'utente, per cui il tag lo valorizziamo come segue usando il tipo "Edit":

```Json
"type" : "Edit"
```

Nel caso in cui il dato non fosse modificabile dall'utente (es. la descrizione di un Hot Link), il tag andrà valorizzato come segue usando il tipo "Label":

```Json
"type" : "Label"
```

Siccome gli oggetti grafici sono numerosi, vi proponiamo di visitare la seguente pagina per la visualizzazione di tutti i tipi supportati dal motore json:
[Elenco degli oggetti Json](https://github.com/Microarea/MigrazioneMago4/wiki/Elenco-degli-oggetti-Json)


## TAG "controlClass"
Il tag "controlClass" deve essere valorizzato per tutti gli oggetti di tipo _CParsedCtrl_ e permette di associare all'oggetto grafico il tipo di control che deve essere creato per ospitare il nostro DataObj.

Nel nostro AddLink di esempio il dato è di tipo _CDateEdit_, per cui il tag lo valorizziamo come segue:

```Json
"controlClass" : "DateEdit"
```
Trovate tutte le registrazioni delle classi  da usare nel tag "controlClass" nel file: 
`"TaskBuilder\Framework\TbGenlib\TbGenlibInterface.cpp"`

Per chi non avesse la visibilità di questo file, consigliamo di visitare la pagina [registrazioni delle classi CParsedCtrl](https://github.com/Microarea/MigrazioneMago4/wiki/Registrazioni-delle-classi-CParsedCtrl) in cui mettiamo a disposizione l'associazione tra le classi derivate da CParsedCtrl e il nome che le identifica nella sintassi json.

Nel caso in cui aveste derivato una vostra classe da CParsedCtrl, dovete registrarla in modo che possiate richiamarla nel codice json.

Prendiamo come esempio la classe ```CAccDateEdit``` definita in:
`"ERP\Accounting\Components\AccountingControls.h"`
Per poterla usare in json, abbiamo dovuto registrarla nel file di interface che trovate in:
`"ERP\Accounting\Components\AccountingComponentsinterface.cpp"` 

La registrazione è stata fatta nel seguente modo:
 
```C++
BEGIN_REGISTER_CONTROLS() 
// Qui iniziamo a registrare le classi che derivano da CParsedCtrl
	BEGIN_CONTROLS_TYPE(DataType::Date) 
	// Qui registriamo tutte le classi che derivano da CDateEdit
		REGISTER_EDIT_CONTROL
		(
			AccDateEdit, 
			_T("Accounting Date Edit"), 
			CAccDateEdit, 
			FALSE
		)
	END_CONTROLS_TYPE()
END_REGISTER_CONTROLS()
```

Come potete notare, la registrazione avviene tramite l'uso di diverse macro definite in Task Builder. 
In `TaskBuilder\Framework\TbGenlib\InterfaceMacros.h` trovate la dichiarazione delle seguenti macro che possono servirvi per la registrazione delle vostre classi:

* REGISTER_EDIT_CONTROL
* REGISTER_STATIC_CONTROL
* REGISTER_COMBODROPDOWN_CONTROL
* REGISTER_COMBODROPDOWNLIST_CONTROL
* REGISTER_RADIOBN_CONTROL
* REGISTER_CHECKBN_CONTROL
* REGISTER_PUSHBN_CONTROL
* REGISTER_LISTBOX_CONTROL

Nel nostro esempio abbiamo usato la macro `REGISTER_EDIT_CONTROL` per registrare una classe derivata da CParsedEdit. 
Il parametro in input di questa macro identifica il tipo di dato, nel nostro esempio è di tipo `DataType::Date`.

La definizione della classe DataType la trovate in `"TaskBuilder\Framework\TbGeneric\DataObj.h"`.

Se invece usate dei control esterni, vi invitiamo a seguire le istruzioni che trovate alla pagina: [Binding di Control Esterni](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-Control-Personalizzati). 

## TAG "activation"

Il tag "activation" deve essere valorizzato con una condizione di tipo `bool` che definisce quando la risorsa grafica può essere creata. 

Di default il tag è valorizzato a true.

Nel seguente esempio, la risorsa verrà creata solo se il modulo "CreditLimit" di ERP è abilitato:

```Json
"activation" : "ERP.CreditLimit"
```

In caso la condizione non fosse verificata, il control non viene creato e non ci dovremo preoccupare di avere spazi vuoti nella nostra maschera.

In caso di condizioni più complesse si possono usare gli operatori logici di && oppure || per concatenare più espressioni tra loro.

Se la condizione viene gestita in una variabile programmativa, basta seguire le istruzioni fornite alla pagina [binding di un membro di classe](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-di-un-membro-di-classe) per registrare la variabile e usarla nel proprio codice json. 
Nel seguente esempio, ipotizziamo di avere un membro di classe m_bIsEnabled:

```C++
DataStr m_bIsEnabled;
```

Lo registriamo nel metodo di OnAttachData:

```C++
DECLARE_VAR_JSON(bIsEnable)
```

possiamo usare nel codice json per valorizzare il tag nel seguente modo:

```Json
"activation" : "bIsEnabled"
```

## Altri tag

Alla pagina [Correspondance between EasyStudio Properties and Json Tags](http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner-CorrespondancePropertyTagJson.ashx) potete vedere un elenco dei tag json che potete usare a seconda della risorsa grafica che state descrivendo.

# Non tutto si può descrivere in json

La sintassi json è molto ricca ma certe cose rimangono ancora descritte nei file C++.

Sono stati aggiunti nuovi metodi virtuali in cui spostare le istruzioni di codice non gestibili in json per poter eliminare per intero tutte le classi derivate da CTabDialog, CTileDialog e CTileGroup.

I seguenti metodi sono stati aggiunti alle classi CAbstractFormDoc, CAbstractFormView, CBusinessServiceProviderObj, CClientDoc:

* Per chiamare dei metodi specifici dopo l'istruzione di AddLink, basta reimplementare questo metodo:
```C++
virtual void OnParsedControlCreated(CParsedCtrl* pCtrl);
```

Se nel codice C++ dopo l'istruzione di AddLink, abbiamo bisogno di eseguire delle specifiche operazioni sul control, come si può vedere nel seguente esempio:

```C++
CFedStateRegEdit* pFSREdit = (CFedStateRegEdit*) AddLink 
(
       IDC_COMPANY_FEDSTATEREG, 
       RDC(GetCompany(),f_FedStateReg),
       RUNTIME_CLASS(CFedStateRegEdit)
);
pFSREdit->BindFederalState(&GetCompany()->f_FederalState);
```

una volta tradotta in json l'istruzione di AddLink, dovremo spostare tali istruzioni nel nuovo metodo:

```C++
//-----------------------------------------------------------------------------
void DCompany::OnParsedControlCreated(CParsedCtrl* pCtrl)
{
       if (nIDC == IDC_COMPANY_FEDSTATEREG)
       {
              CFedStateRegEdit* pFSREdit = (CFedStateRegEdit*)pCtrl;
              pFSREdit->BindFederalState(&GetCompany()->f_FederalState);
       }
}
```

* Per chiamare dei metodi specifici sulla colonna dopo la sua avvenuta creazione:
```C++
virtual void OnColumnInfoCreated(ColumnInfo* pColInfo);
```

Analogamente a quanto visto nel caso precedente, se abbiamo delle istruzioni eseguite dopo l'istruzione di AddColumn, le dovremo spostare in questo nuovo metodo.

* Per personalizzare un Body Edit o accedere alle sue toolbar di testa e\o di piede:
```C++
virtual void CustomizeBodyEdit(CBodyEdit* pBE);
```

I seguenti metodi sono stati aggiunti alle classi CAbstractFormDoc, CAbstractFormView, CClientDoc:

* Le istruzioni che prima gestivate nel metodo OnPrepareAuxData di una classe derivata da CTabDialog oppure CTileDialog, le potete spostare nel seguente metodo:
```C++
virtual void OnPrepareAuxData(CTileDialog*);
```

* Per la gestione del titolo di una tile collassabile:
```C++
virtual void OnUpdateTitle(CTileDialog*);
```

* Per la gestione dei tooltip relativi ai bottoni inseriti nella toolbar di Body Edit:
```C++
BOOL OnGetToolTipProperties(CBETooltipProperties* pTooltip);
```







