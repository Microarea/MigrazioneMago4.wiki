I BSP sono classi che implementano funzionalità particolari, i servizi messi a disposizione possono avere una propria interfaccia grafica oppure essere componenti che si occupano di aggiungere una logica gestionale.

Quando questi BSP hanno una loro interfaccia grafica, si agganciano al documento chiamante attraverso l’inserimento di: 

* Docking pane
* Bottone sulla toolbar di frame
* Bottone sulla toolbar di un body edit
* Finestra popup che si apre al click di una status tile oppure al click di un bottone di toolbar

Le modalità di visualizzazione sono impostate attraverso l’utilizzo del metodo ``SetUIStyle(UIStyle)``, i valori che può assumere l’enumerativo UIStyle sono: NONE (nessuna interfaccia grafica), POPUP (un popup al click su un bottone inserito nella toolbar), BE_POPUP (un popup al click su un bottone inserito nella toolbar di un bodyedit il suo stile dovrà essere BE_POPUP), STATUS_TILE (un popup al click su uno status tile), JSON_PANE.

### Docking pane

Esaminiamo le modifiche da effettuare nel caso di porting di un BSP che aggiunge un Docking Pane ad un insieme di documenti: 

1. Modificare, o se non presente inserire nel costruttore del BSP, la chiamata al metodo SetUIStyle, passandogli come parametro JSON_PANE;
2. Definire in JSon il layout della risorsa grafica collegata al BSP:
   per esempio il file IDD_CROSSREFERENCES_VIEWER_DOCK_PANE.tbjson descrive un oggetto json di tipo docking pane     contenente una view e una toolbar:

```
{
 "id": "IDD_CROSSREFERENCES_VIEWER_DOCK_PANE",
 "type": "DockingPane",
 "text": "Cross References",
 "name": "CrossReferencesViewer",
 "width": 550,
 "items": [
            {
              "href":"M.ERP.Core.UICrossReferencesViewer.IDD_CROSSREFERENCES_VIEWER_TOOLBAR" 
            },
            {
              "href":"M.ERP.Core.UICrossReferencesViewer.IDD_CROSSREFERENCES_VIEWER_VIEW"
            }
          ]
}
```
3.	Il file json creato va inserito nella descrizione del layout di tutti i documenti che istanziano il BSP. Nel caso di Docking Pane, il riferimento al file creato al passo 2 va inserito nella descrizione della Frame del documento chiamante. Per esempio questo BSP si attacca alla finestra della prima nota, per cui modifichiamo il file ERP\Accounting\JsonForms\UIJournalEntries\IDD_JE.tbjson:

```
{
  "href": "M.Framework.TbGes.TbGes.IDD_MASTER_FRAME",
  "items": [
            { "href":"M.ERP.Core.UICrossReferencesViewer.IDD_CROSSREFERENCES_VIEWER_DOCK_PANE" }
           ]
}
```
### Popup su click status tile

Esaminiamo le modifiche necessarie nel caso di porting di BSP che utilizza  una finestra popup che si apre al click della status tile, in questo caso usiamo come riferimento la classe CCreditLimitViewer   descritta  in ERP\CreditLimit\Components\CreditLimitViewer.h.

Il BSP del CreditLimit è particolare perché nell’anagrafica dei Customers viene utilizzato come Docking Pane mentre nei documenti di vendita viene visualizzato al click sulla status tile Credit Limit.

1. Impostare lo stile del BSP come STATUS_TILE modificando, o se non presente inserendo nel costruttore del BSP, la chiamata al metodo SetUIStyle, questo serve per intercettare il click sulla status tile del documento che scatena l’apertura della popup;
2. Fare il porting json delle classi che definiscono la view che viene aperta nel metodo OnShowUI del BSP;
3. Aggiornare la registrazione della frame come segue:
_Prima del porting la registrazione nell'interface appariva:_
```
BEGIN_DOCUMENT (_NS_DOC("CreditLimitViewer"), TPL_NO_PROTECTION)
  REGISTER_MASTER_TEMPLATE(szDefaultViewMode, CBusinessServiceProviderDoc, CBusinessServiceProviderFrame, CreditLimitViewerView)
END_DOCUMENT ()
```
_adesso la registrazione dovra' diventare:_
```
BEGIN_DOCUMENT (_NS_DOC("CreditLimitViewer"), TPL_NO_PROTECTION)
  REGISTER_MASTER_JSON_TEMPLATE(szDefaultViewMode, CBusinessServiceProviderDoc, IDD_CREDIT_LIMIT_VIEWER)
END_DOCUMENT ()
``` 
La classe CBusinessServiceProviderFrame è definita dal seguente file json: M.Framework.TbGes.BSP.IDD_BSP_FRAME

Abilitazione della status tile Credit Limit in ordine di vendita o documento di vendita.
* Da Administration Console abilitare il modulo Credit Limit.
* Modificare un cliente e abilitare la gestione Credit Limit in: Tile group “Payment Data”, Tile Dialog “Credit Limit”, abilitare il flag “Enable Management”.
* Aprire un ordine di vendita o un doc. di vendita, inserire il cliente su cui abbiamo attivato la gestione Fidi. 
* Salvare e verificare che la status tile sia diventata cliccabile. 

(.. working progress..)