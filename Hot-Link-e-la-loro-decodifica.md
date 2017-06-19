Vediamo come descrivere in json un AddLink di un DataObj con Hot Link come il seguente:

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
               "mustExistData" : true,
               "name" : "HKLPaymentTerms",
               "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms"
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
         "anchor" :  "COL1"
}
```

I tag json coinvolti nel binding dell'Hot Link sono racchiusi nel tag "binding". Concentriamoci quindi in questa sezione di codice:

```Markdown

"binding" : {
     "buttonId" : 0,
     "datasource" : "SaleOrder.Payment",
     "hotLink" : {
         "mustExistData" : true,
         "name" : "HKLPaymentTerms",
         "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms"
      }
}
```

Come già visto nella sezione precedente, il binding di un campo di un SqlRecord ci porta ad aggiungere la descrizione json: 

```
"datasource" : "SaleOrder.Payment"
```

HKLPaymentTerms* m_pHKLPaymentTerms;
La descrizione dell'Hot Link viene così gestita nel tag "hotLink" dentro al quale possiamo inserire diverse tipi di informazioni. Partiamo dai tag obbligatori, senza i quali il motore json non riuscirebbe a creare l'istanza dell'Hot Link che andrebbe a sostituire quella gestita nel codice C++:
* "name", stringa da noi scelta per identificare questa istanza di Hot Link. Noi abbiamo mantenuto il nome della variabile programmativa senza il prefisso "m_p", quindi se questo Hot Link corrisponde alla variabile "m_pHKLPaymentTerms", il nome da noi scelto è "HKLPaymentTerms"
* "namespace", stringa corrispondente al namespace alla classe dell'Hot Link. Nel nostro caso inseriamo il namespace alla classe HKLPaymentTerms


"hotLink" : {
         "mustExistData" : true,
         "name" : "HKLPaymentTerms",
         "namespace" : "ERP.PaymentTerms.Dbl.PaymentTerms"
      }
}

In presenza di Hot Link
Nel documento quando si esegue l’Attach dell’Hot Link, gli va assegnato un ulteriore parametro corrispondente al nome dell’Hot Link. Come Naming Convention seguiremo la regola di assegnare il nome del campo senza m_p. 
Esempio: Attach(m_pHKLStorage, _T("HKLStorage"));
Per il binding di un hot link, inserire per la proprieta’ DataSource il nome dell’hot link e il nome del campo .sql da mostrare a video.

## Campo descrittivo di un Hot Link
Inserire per la proprietà DataSource il nome assegnato allo step precedente all'istanza dell’Hot Link e il campo descrittivo da usare.

