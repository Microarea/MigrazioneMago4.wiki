# Prima di iniziare

Nella nuova versione di M4go abbiamo voluto ridurre il numero di controls derivati in ERP, cercando di utilizzare dove possibile le classi base gestite a livello di piattaforma.

## Eliminare i controls di tipo Money
Ci occuperemo in questa sezione di tutti i parsed control che derivano da i seguenti tipi:
* CMoneyEdit
* CMoneyStatic
* CMoneyCombo

Sono state introdotte 2 nuove variabili conosciute dal motore di rendering JSon.
* **MoneyDecimal** Indica il numero di decimali per i campi monetari
* **NAMoneyDecimal** Indica il numero di decimali per i campi monetari non contabilizzabili

I valori di queste variabili sono presi dalla divisa base dell'azienda.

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