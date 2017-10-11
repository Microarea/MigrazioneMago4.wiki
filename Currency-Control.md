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

```
AddLink
(
    IDC_MAN_ORD_COST_COMPEXPECTED,
    _NS_LNK("ExpectedMaterialCost"),
    SDC(m_ExpectedMaterialCost),
    RUNTIME_CLASS(CNAMoneyStatic)
);
```
Il rispettivo codice da scrivere nel file tbJson è il seguente:

```JSon
      {
         "anchor" : "COL1",
         "binding" : {
            "datasource" : "ExpectedMaterialCost"
         },
         "border" : true,
         "controlCaption" : "Material",
         "controlClass" : "MoneyStatic",
         "numberDecimal": "{{NAMoneyDecimal}}",
         "group" : true,
         "height" : 12,
         "id" : "IDC_MAN_ORD_COST_COMPEXPECTED",
         "name" : "ExpectedMaterialCost",
         "type" : "Label",
         "width" : 68
      },
```

Come si può notare la classe **CNAMoneyStatic** è stata sostituita dagli elementi del JSon

**"controlClass" : "MoneyStatic"**

e

**"numberDecimal": "{{NAMoneyDecimal}}"**

## Tabella di conversione Classe C++ / JSon
Classe C++ | controlClass | numberDecimal
------------ | ------------- | ------------
CAMoneyEdit | MoneyEdit | MoneyDecimal
CNAMoneyEdit | MoneyEdit | NAMoneyDecimal
CAMoneyStatic | MoneyStatic | MoneyDecimal
CNAMoneyStatic | MoneyStatic | NAMoneyDecimal
CAMoneyCombo | MoneyCombo | MoneyDecimal
CNAMoneyCombo | MoneyCombo | NAMoneyDecimal