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
Nel tag "hotLink" aggiungiamo le seguenti informazioni che permetteranno al motore json di creare e gestire a basso livello il nostro Hot Link:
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

## Campo descrittivo di un Hot Link


Vediamo come descrivere in json il seguente AddLink che riporta la descrizione dell'Hot Link HKLPaymentTerms:

```Markdown
AddLink 
(
	IDC_SALESORDER_TST_PYMTTERMDESCRI, 		
	_NS_LNK("PymtTermDescri"), 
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
È importante evidenziare che la risorsa che visualizza la decodifica dell'Hot Link deve essere inserita dopo la descrizione della risorsa con l'Hot Link. Infatti se la inserissimo prima, il motore json farebbe notare che non esiste ancora l'istanza dell'Hot Link che si sta cercando di decodificare.
Si può notare dal codice json che la decodifica dell'Hot Link viene descritta in json solo con l'uso del tag 

```Markdown
"binding" : {
            "datasource" : "HKLPaymentTerms.Description"
         }

```
Nel tag "datasource" va indicata una stringa così strutturata:
* "HKLPaymentTerms", nome identificativo dell'istanza dell'Hot Link assegnata nella descrizione della risorsa IDC_SALESORDER_TST_PYMTTERM
* "Description", nome SQL del campo che si vuole mostrare nella decodifica

