# Prima di iniziare

**L'oggetto Hot Link deve essere usato solo ai fini di visualizzazione del dato. Per tutti gli altri usi legati alla business logic si deve usare l'oggetto di tipo Table Reader.**

Il processo di migrazione dell'Hot Link si basa prevalentemente sulle seguenti attività:
* traduzione in json dell'associazione tra risorsa grafica e relativo Hot Link, in questo modo demandiamo al motore json la creazione e la gestione dell'istanza di Hot Link
* pulizia del codice per la rimozione delle istanze di Hot Link perché non più necessarie. Dal momento che l'Hot Link viene creato e gestito dal motore json, non serve più l'istanza definita nel proprio codice C++. Se si avesse bisogno dell'istanza di Hot Link creata dal motore json, si può usare il seguente metodo generico

```
template<class T> T* GetHotLink(const CString& sName) { return (T*)GetHotLink(sName, RUNTIME_CLASS(T)); }
```
Vedremo un esempio di utilizzo nella sezione successiva.

**Con la piattaforma TaskBuilder 2.x ogni volta che cambia il DataObj associato all'HotLink, a basso livello viene memorizzato che su questo Hot Link alla prima UpdateDataView occorre invocare il metodo di FindRecord.**
Di conseguenza non occorre più richiamare il metodo di FindRecord nel proprio codice.

# Traduzione in json

Vediamo come descrivere in json il seguente AddLink con Hot Link, preso come esempio dagli Ordini di Vendita di Mago.net:

```Markdown
AddLink 
(
	IDC_SALESORDER_TST_PYMTTERM,						
	RDC(GetHeader(), f_Payment),					
	RUNTIME_CLASS(CStrCombo), 	
	GetDocument()->m_pHKLPaymentTerms, 	
	NO_BUTTON
);
```

In formato tbjson, si traduce come segue:

```Markdown
{
         "binding" : {
            "buttonId" : 0,
            "datasource" : "SaleOrder.Payment",
            "hotLink" : {
               "name" : "HKLPaymentTerms",
               "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms",
               "mustExistData" : true
            }
         },
         "type" : "Combo",
         "controlCaption" : "Payment",
         "controlClass" : "StringComboDropDown",
         "id" : "IDC_SALESORDER_TST_PYMTTERM",
         "vScroll" : true,
         "width": 62,
         "height" : 12,
         "auto" : true,
         "x" :  101,
         "y" :  2
}
```

I tag json coinvolti nel binding dell'Hot Link sono racchiusi all'interno del tag "hotLink":

```Markdown
"hotLink" : {
     "name" : "HKLPaymentTerms",
     "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms",
     "mustExistData" : true
}
```
In Mago.net questa risorsa era associata all'istanza:
```
HKLPaymentTerms* m_pHKLPaymentTerms;
```
Il nostro obiettivo è quello di eliminare tutte le occorrenze del puntatore m_pHKLPaymentTerms. Quindi per fare funzionare tutto come prima, dobbiamo fornire al codice json tutte le informazioni necessarie affinché sia in grado di creare a basso livello lo stesso Hot Link.

Nel tag "hotLink" aggiungiamo le seguenti informazioni:
* "name", stringa da noi scelta per identificare questa istanza di Hot Link. Noi abbiamo mantenuto il nome della variabile programmativa senza il prefisso "m_p". Nel nostro esempio assegniamo il nome "HKLPaymentTerms" visto che il nome del puntatore era "m_pHKLPaymentTerms".
* "namespace", stringa corrispondente al namespace alla classe dell'Hot Link registrato nel file: ERP\PaymentTerms\ReferenceObjects\PaymentTerms.xml

La descrizione json dell'Hot Link può essere ampliata con i seguenti attributi:
* "mustExistData", tag non obbligatorio che sostituisce la chiamata al metodo MustExistData(BOOL bExist)
* "enableAddOnFly", tag non obbligatorio che sostituisce la chiamata al metodo EnableAddOnFly(BOOL bEnable)

Ampliamo la descrizione del tag "binding" per completare la descrizione json del nostro AddLink di partenza:

```Markdown
"binding" : 
{
     "buttonId" : 0,
     "datasource" : "SaleOrder.Payment",
     "hotLink" : 
     {
           "name" : "HKLPaymentTerms",
           "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms",
           "mustExistData" : true
     }
}
```

Il tag "buttonId" : 0 traduce l'opzione NO_BUTTON.

Come già visto nella sezione precedente, il binding di un campo di un SqlRecord si descrive nel tag "datasource" indicando il nome del DBT e il nome SQL del campo:
```
"datasource" : "SaleOrder.Payment"
```

A questo punto possiamo pulire il nostro codice eliminando le seguenti istruzioni perché tradotte in json:
* m_pHKLPaymentTerms = new HKLPaymentTerms();
* Attach(m_pHKLPaymentTerms); 
* m_pHKLPaymentTerms->MustExistData(TRUE);
* m_pHKLPaymentTerms->EnableAddOnFly(TRUE);

Se vi rimangono nel codice particolari gestioni dell'Hot Link, potrete accedere all'istanza creata dal motore json con il seguente metodo:

```C++
GetHotLink<HKLPaymentTerms>(L"HKLPaymentTerms")
```

Il metodo generico ```GetHotLink``` viene definito sul tipo della classe dell'Hot Link e prende come parametro il nome assegnato nel codice json nel tag "name" dell'Hot Link.

Vi informiamo che non sarà più necessario chiamare il metodo di FindRecord per gli Hot Link. 
La piattaforma si occuperà di aggiornare il record ogni volta che cambia il DataObj associato all'Hot Link.

>:information_source: **Nota**: gli Hot Link sono oggetti puramente visuali. Tutti gli usi di Hot Link per funzioni di Business Logic vanno cambiati. Al posto degli Hot Link in questi casi dovrete usare i Table Reader. 


## Decodifica dell'Hot Link

Vediamo come descrivere in json il seguente AddLink per la visualizzazione della descrizione dell'Hot Link "HKLPaymentTerms":

```C++
AddLink 
(
	IDC_SALESORDER_TST_PYMTTERMDESCRI, 		
	_NS_LNK( "PymtTermDescri" ), 
	SDC(m_pHKLPaymentTerms->GetRecord()->f_Description),	
	RUNTIME_CLASS(CStrStatic)
);
```

In formato tbjson, si traduce come segue:

```Markdown
{
         "binding" : {
            "datasource" : "HKLPaymentTerms.Description"
         },
         "type" : "Label",
         "controlClass" : "StringStatic",
         "group" : true,
         "id" : "IDC_SALESORDER_TST_PYMTTERMDESCRI",
         "noPrefix" : true,
         "border" : true,
         "width" : 158,
         "height" : 12,
         "x" :  156,
         "y" :  2

}
```
È importante evidenziare che la risorsa con la decodifica dell'Hot Link deve essere inserita dopo la risorsa che definisce l'Hot Link. Se così non fosse, il motore json farebbe notare che non esiste ancora l'istanza dell'Hot Link che si sta cercando di decodificare.
La decodifica dell'Hot Link viene descritta in json nel tag "datasource" con la concatenazione delle seguenti stringhe:
* "HKLPaymentTerms", nome identificativo dell'istanza dell'Hot Link assegnato nel tag "name" all'interno del tag "hotLink"
* "." carattere separatore
* "Description", nome SQL del campo che si vuole mostrare nella decodifica

Si possono gestire in json tutte le decodifiche degli Hot Link, comprese quelle degli Hot Link usati nei Body Edit e quelle più complesse perché risultato di una concatenazione tra stringhe. 

## Descrizioni complesse m_xxx = GetCompleteName()

Non è più necessario definire un membro di documento "m_" solo per visualizzare la decodifica di un Hot Link. 

Nel seguente esempio vedremo come abbiamo eliminato l'uso del campo _m_CustDescription_ dal documento “Ordine di Vendita" usato per visualizzare la descrizione del codice cliente. 

Eliminiamo la definizione e gli usi del membro di classe _m_CustDescription_:

 ~~DataStr m_CustDescription;~~

Modifichiamo la classe SqlRecord collegata all’Hot Link. Nel nostro caso l’Hot Link è di tipo _HKLCustSupp_ e il SqlRecord su cui si appoggia è _TCustSupp_. In caso di dubbio sulla classe SqlRecord, verificare il tipo restituito dal metodo: 

```
TCustSupp* GetRecord () const;
```
Questa classe deve essere estesa perché dovrà contenere il nuovo campo contenente la decodifica dell'Hot Link. 
Il campo "m_CustDescription" veniva valorizzato dal metodo:
```
HKLCustSupp::GetCompNameComplete(BOOL bWithTaxCode)
```
A seconda del parametro "bWithTaxCode" passato in input, il metodo restituisce la descrizione comprensiva di partita IVA o meno. Di conseguenza i campi da aggiungere al SqlRecord _TCustSupp_ saranno i seguenti:

```
DataStr l_CompNameComplete; 
DataStr l_CompNameCompleteWithTaxNumber;
```

Infine li gestiamo nel metodo di _BindRecord_:

```
LOCAL_STR(_NS_FLD("CompNameComplete"), l_CompNameComplete,LEN_DESCRI_MULTILINE); 
LOCAL_STR(_NS_FLD("CompNameCompleteWithTaxNumber"), l_ CompNameCompleteWithTaxNumber, LEN_DESCRI_MULTILINE);
```

Modifichiamo ora la classe dell’HotLink _HKLCustSupp_ per reimplementare il metodo virtuale _OnPrepareAuxData_. La classe _HKLCustSupp_ è una derivazione di _HKLCommonCustSupp_, per cui scegliamo di modificare la classe padre gestendo il metodo di OnPrepareAuxData() per valorizzare i due nuovi campi aggiunti al SqlRecord:
```
void HKLCommonCustSupp::OnPrepareAuxData()
{
	GetRecord()->l_CompNameComplete = GetCompNameComplete();
	GetRecord()->l_CompNameCompleteWithTaxNumber = GetCompNameComplete(TRUE);
}
```
Possiamo infine aggiungere in json la descrizione della decodifica dell'Hot Link. Al posto di indicare il campo locale "m_CustDescription", indichiamo il nome dell’Hot Link e il nome del campo aggiunto al SqlRecord:

```
"binding" : 
{
     "datasource" : "HKLCustomer.CompNameCompleteWithTaxNumber"
}
```

## Descrizioni di un Hot Link usato in un Body Edit

Gli Hot Link usati nei Body Edit non necessitano più di campi locali di SqlRecord per la loro decodifica. 

Mostriamo qui un esempio di decodifica di un Hot Link usato nelle righe del  documento di vendita “Offerta Cliente”. 
L'hot link è di tipo _HKLTAX_ e viene identificato in json dal nome _HKLTAXDetail_. Per la decodifica basta seguire questi due passi: 

1) modificare il SqlRecord _TCustQuotasDetail_ ed eliminare il campo locale usato solo per la decodifica dell'hot Link _HKLTAXDetail_:
 ~~DataStr l_TaxCodeDescri;~~

2) Nel file json impostare la decodifica richiamando il nome dell'hot Link e il campo SQL che si vuole visualizzare:

```
"binding": { "datasource": "HKLTAXDetail.Description" }
```