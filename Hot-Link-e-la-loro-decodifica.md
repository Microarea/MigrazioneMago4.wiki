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

I tag json coinvolti nel binding dell'Hot Link sono racchiusi nel tag "hotLink" dentro il tag "binding". Concentriamoci ora sul tag "hotLink":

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
Una volta che avremo tradotto in json tutte le caratteristiche legate a questo Hot Link, potremo procedere con l'eliminazione della definizione e di tutti gli usi del puntatore m_pHKLPaymentTerms dal codice C++.  
Nel tag "hotLink" aggiungiamo le seguenti informazioni che permetteranno al motore json di creare un'istanza del nostro Hot Link a basso livello:
* "name", stringa da noi scelta per identificare questa istanza di Hot Link. Noi abbiamo mantenuto il nome della variabile programmativa senza il prefisso "m_p". Nel nostro esempio assegniamo il nome "HKLPaymentTerms" visto che il nome del puntatore era "m_pHKLPaymentTerms".
* "namespace", stringa corrispondente al namespace alla classe dell'Hot Link registrato nel file: ERP\PaymentTerms\ReferenceObjects\PaymentTerms.xml

La descrizione json dell'Hot Link può essere ampliata con i seguenti attributi:
* "mustExistData", tag non obbligatorio che sostituisce la chiamata al metodo MustExistData(BOOL bExist)
* "enableAddOnFly", tag non obbligatorio che sostituisce la chiamata al metodo EnableAddOnFly(BOOL bEnable)

Ampliamo la descrizione del tag "binding" per completare la descrizione json del nostro AddLink di partenza:

```Markdown
"binding" : {
            "buttonId" : 0,
            "datasource" : "SaleOrder.Payment",
            "hotLink" : {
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

## Decodifica dell'Hot Link

Vediamo come descrivere in json il seguente AddLink che riporta la descrizione dell'Hot Link "HKLPaymentTerms":

```Markdown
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

## Descrizioni complesse

Non è più necessario definire un membro di documento "m_" solo per visualizzare la decodifica di un Hot Link. 
Nel seguente esempio vedremo come abbiamo eliminato l'uso del campo _m_CustDescription_ dal documento “Ordine di Vendita" usato per visualizzare la descrizione del codice cliente. 

1) Eliminiamo la definizione e gli usi del membro di classe _m_CustDescription_:

 ~~DataStr m_CustDescription;~~

2) Dobbiamo ora intervenire sulla classe _SqlRecord _collegata all’Hot Link. Nel nostro caso l’Hot Link è di tipo _HKLCustSupp _e il SqlRecord su cui si appoggia è _TCustSupp_. In caso di dubbio sulla classe SqlRecord, verificare il tipo restituito dal metodo: 

```
TCustSupp* GetRecord () const;
```
Aggiungiamo alla classe _TCustSupp _un nuovo membro di classe locale. 
Il campo "m_CustDescription" veniva valorizzato dalla stringa restituita dal metodo "GetCompNameComplete(BOOL bWithTaxCode)" della classe _HKLCustSupp_. Tale metodo a seconda del parametro in input restituisce la descrizione comprensiva di partita IVA o meno, per cui aggiungiamo alla classe _TCustSupp_ due nuovi campi locali:

```
DataStr l_CompNameComplete; 
DataStr l_CompNameCompleteWithTaxNumber;
```

Li aggiungiamo nel metodo di _BindRecord_:

```
LOCAL_STR(_NS_FLD("CompNameComplete"), l_CompNameComplete,	LEN_DESCRI_MULTILINE); 
LOCAL_STR(_NS_FLD("CompNameCompleteWithTaxNumber"), l_ CompNameCompleteWithTaxNumber,	LEN_DESCRI_MULTILINE);
```

3) Ora possiamo modificare la classe dell’HotLink _HKLCustSupp _reimplementando il metodo virtuale _OnPrepareAuxData_. La classe _HKLCustSupp _è una derivazione di _HKLCommonCustSupp_, per cui abbiamo modificato la classe padre come segue:

nel .h abbiamo aggiunto la dichiarazione del metodo da reimplementare

virtual void	 OnPrepareAuxData	(); 

nel .cpp abbiamo definito i due nuovi campi locali per la memorizzare della descrizione completa con e senza partita IVA:

```
void HKLCommonCustSupp::OnPrepareAuxData()
{
	GetRecord()->l_CompNameComplete = GetCompNameComplete();
	GetRecord()->l_CompNameCompleteWithTaxNumber = GetCompNameComplete(TRUE);
}
```

4) Infine abbiamo aggiunto in json la descrizione della decodifica dell'Hot Link. Al posto di indicare il campo locale "m_CustDescription", indichiamo il nome dell’Hot Link e il nome del campo aggiunto al SqlRecord:

```
"binding" : 
{
     "datasource" : "HKLCustomer.CompNameCompleteWithTaxNumber"
}
```

## Descrizioni di un Hot Link usato in un Body Edit

Gli Hot Link usati nei Body Edit non necessitano più di campi locali di SqlRecord per la loro decodifica. Vediamo qui un esempio della decodifica dell’Hot Link di tipo _HKLTAX _identificato dal nome _HKLTAXDetail_ usato nella griglia di Dettaglio del documento di vendita “Offerta Cliente”:
1) Modifica del SqlRecord TCustQuotasDetail per la rimozione del campo locale 
DataStr l_TaxCodeDescri;

2) Conseguente rimozione di tutti gli usi di tale campo _l_TaxCodeDescri_ come ad esempio della seguente istruzione:

```
m_pDBTDetail->GetCurrent()->l_TaxCodeDescri = 
GetHotLink<HKLTAX>(L"HKLTAXDetail")->GetRecord()->f_Description;

```

3) Modificare il file tbjson dove viene usato il campo TaxCodeDescri e sostituzione con la descrizione fornita dall’Hot Link corrispondente: 

```
"binding": { "datasource": "HKLTAXDetail.Description" }
```