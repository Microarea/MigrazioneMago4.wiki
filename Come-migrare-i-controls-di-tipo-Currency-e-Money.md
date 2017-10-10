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


