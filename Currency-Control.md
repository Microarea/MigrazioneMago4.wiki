# Eliminare i controls di tipo Currency
Ci occuperemo in questa sezione di tutti i parsed control che derivano da i seguenti tipi:
* CCurrencyEdit
* CCurrencyStatic
* CCurrencyCombo

sia di tipo contabilizzabile che non.

## Implementazione
### Documenti derivati da CCurrencyDoc, CCurrencyFinderDoc, CCurrencyTBActivityDoc

Questi control variano il numero dei decimali in base al CurrencyManager ad essi collegato.
Mentre nella versione precedente di Mago, questo valore era iniettato nel control direttamente tramite il puntatore al CurrencyManager, ora per uniformità con i controls di tipo Money, il numero dei decimali deve essere preso da una variabile conosciuta dal motore JSon.

Sono state introdotte quindi 4 nuove variabili  JSon.
* **CurrencyDecimal** Indica il numero di decimali per i campi monetari di testa del documento
* **NACurrencyyDecimal** Indica il numero di decimali per i campi monetari non contabilizzabili di testa del documento
* **CurrencyDecimalDetail** Indica il numero di decimali per i campi monetari delle righe di documento
* **NACurrencyDecimalDetail** Indica il numero di decimali per i campi monetari non contabilizzabili delle righe di documento

Prendiamo come esempio il seguente AddLink di Mago.Net

```C++
	AddLink 
	(
		IDC_DOC_CHARGES_CASHONDELIVERY,	
		RDC(pQueue, f_CashOnDeliveryCharges), 		
		RUNTIME_CLASS(CCurrencyEdit)
	);
```
Il rispettivo codice da scrivere nel file tbJson è il seguente:

```JSon
    {
      "anchor": "IDC_DOC_CHARGES_CASHONDELIVERY_STATIC",
      "autoHScroll": true,
      "binding": {
        "datasource": "Charges.CashOnDeliveryCharges"
      },
      "controlClass": "MoneyEdit",
      "numberDecimal": "{{CurrencyDecimal}}",
      "height": 12,
      "id": "IDC_DOC_CHARGES_CASHONDELIVERY",
      "type": "Edit",
      "width": 68
    },
```

Come si può notare la classe **CCurrencyEdit** è stata sostituita dagli elementi del JSon

**"controlClass" : "MoneyEdit"**

e

**"numberDecimal": "{{CurrencyDecimal}}"**

### Documenti con proprio CurrencyManager

Per tutti i documenti che utlizzano un proprio CurrencyManager (vedi ad esempio alcune procedure batch), è necessario creare un legame tra una variabile JSon e il numero di decimali presente nel CurrencyManager locale.


Prendiamo come esempio il seguente AddLink di Mago.Net

```C++
	CCurrencyEdit* pCtrl; 
	pCtrl = (CCurrencyEdit*) AddLink
	(
		IDC_EXIGIBILITY_DOCTOT,
		RDC(pRec, f_TotalDocAmount),
		RUNTIME_CLASS(CCurrencyEdit)
	);	
	pCtrl->AttachCurrencyMng(&GetDocument()->m_CurrencyManager);
```
Il rispettivo codice da scrivere nel file tbJson è il seguente:

```JSon
    {
      "id": "IDC_EXIGIBILITY_DOCTOT",
      "type": 13,
      "width": 68,
      "height": 12,
      "autoHScroll": true,
      "controlClass": "MoneyEdit",
      "numberDecimal": "{{CurrencyDecimal}}",
      "binding": {
        "datasource": "TaxExigibility.TotalAmount"
      },
      "controlCaption": "Total",
      "anchor": "COL1"
    },
```

mentre nel C++ è da aggiungere questo codice nell'OnAttachData

```C++
	DECLARE_VAR(L"CurrencyDecimal", m_CurrencyManager.GetCurrencyDecimal());
	DECLARE_VAR(L"NACurrencyDecimal", m_CurrencyManager.GetNACurrencyDecimal());
```


## Tabella di conversione Classe C++ / JSon
Classe C++ | controlClass | numberDecimal
------------ | ------------- | ------------
CAMoneyEdit | MoneyEdit | MoneyDecimal
CNAMoneyEdit | MoneyEdit | NAMoneyDecimal
CAMoneyStatic | MoneyStatic | MoneyDecimal
CNAMoneyStatic | MoneyStatic | NAMoneyDecimal
CAMoneyCombo | MoneyCombo | MoneyDecimal
CNAMoneyCombo | MoneyCombo | NAMoneyDecimal