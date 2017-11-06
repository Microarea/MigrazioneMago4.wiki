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
La classe CBusinessServiceProviderFrame è definita dal seguente file json: M.Framework.TbGes.BSP.IDD_BSP_FRAME.

Vediamo i passi necessary per abilitare la c;asse di prova e vederne il funzionamento:
Abilitazione della status tile Credit Limit in ordine di vendita o documento di vendita.
* Da Administration Console abilitare il modulo Credit Limit.
* Modificare un cliente e abilitare la gestione Credit Limit in: Tile group “Payment Data”, Tile Dialog “Credit Limit”, abilitare il flag “Enable Management”.
* Aprire un ordine di vendita o un doc. di vendita, inserire il cliente su cui abbiamo attivato la gestione Fidi. 
* Salvare e verificare che la status tile sia diventata cliccabile. 

La classe CBusinessServiceProviderJSonView definita in TB che non e’ altro che una derivazione di CJsonFormView, da implementare solo quando non si riesce ad esprimere tutto in JSon. 
Quando viene derivata, e' necessario inserire la registrazione nel costruttore del BSP sul serverDocument come nel seguente esempio:
```
    m_pCallerDoc->RegisterControl(IDD_ITEM_DATA_VIEW, RUNTIME_CLASS(CItemDataPaneView));
```
Il metodo ***GetBSP *** messo a disposizione dalla nuova classe CBusinessServiceProviderJSonView, prende in input il namespace del ClientDocument che viene creato a basso livello dal BSP. 
Il namespace del ClientDocument si ottiene dalla concatenazione del namespace del BSP + la stringa “ClientDoc”, il namespace del BSP si puo' recuperare dalla registrazione del BSP in ModuleObjects\DocumentObjects.xml.

Ecco un esempio di reimplementazione del metodo GetBSP():
```
//-----------------------------------------------------------------------------
CItemData* CItemDataPaneView::GetBSP()
{
   return (CItemData*) __super::GetBSP(_NS_CD_BSP("ERP.Inventory.Components.ItemDataClientDoc"));
}
```

### Registrazione membri di classe

La registrazione delle variabili usate nei file JSon vanno fatte nel metodo OnAttachDocument(): 

1. Quando i BSP vengono visualizzati sotto forma di Popup: in tal caso verranno disegnate allo scatenarsi di un determinato evento, ad es. il click sulla status tile. Solo allora il BSP a basso livello esegue una RunDocument e visualizza la view. In questo caso vuol dire che nel file interface tale BSP è stato registrato in un documento di tipo CBusinessServiceProviderDoc. Le registrazioni delle variabili dovranno quindi essere fatte in questo metodo:

```
// Viene chiamata dal documento di UI una volta che si e' correttamente aperto
// reimplementabile per fare azioni personalizzate su questo evento
virtual void AttachUIDoc	(CBusinessServiceProviderDoc* pUIDoc);
```
2. Quando invece il BSP non viene registrato nell’interface, le registrazioni delle variabili possono essere fatte nel metodo OnAttachData() per esempio:
```
BOOL CCreditLimitViewer::OnAttachData()
void CCreditLimitViewer::AttachUIDoc(CBusinessServiceProviderDoc* pUIDoc)
```

La macro da usare per la registrazione delle variabili è 
```
DECLARE_VAR_WITH_PREFIX_BSP_JSON
``` 
Che permette di aggiungere un prefisso al nome del membro di classe dichiarato nel BSP e garantire l’univocità dei nomi registrati tra bsp e documento chiamante.

### Gestione del BSP nel documento
Una volta che il documento istanzia il BSP, il ciclo di vita di quest’ultimo verrà gestito dal documento stesso, questo significa che è importante non eseguire eventuali SAFE_DELETE sulle variabili utilizzate per istanziare il BPS.

Le classi derivate dalla CAbstractFormDoc avranno a disposizione un metodo che potrà essere utilizzato per risalire all’istanzia del BSP tramite namespace.
Di seguito un esempio di utilizzo del metodo:
```
//----------------------------------------------------------------------------
BOOL CCrossReferencesSettingView::OnPrepareAuxData()
{
m_pBSP=(CrossReferencesViewer*)((CAbstractFormDoc*)m_pDocument)
->GetBSP(_NS_CD_BSP("ERP.Core.Components.CrossReferencesViewer"));

	return __super::OnPrepareAuxData();
}
```





