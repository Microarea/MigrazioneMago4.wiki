Nonostante la solution dell’applicazione abbia compilato correttamente, suggeriamo di applicare subito alcune modifiche al proprio codice allo scopo di supportare alcune nuove funzionalità.  
TaskBuilder Studio e Mago4 implementano alcune nuove caratteristiche e ne hanno modificate alcune altre, analizziamo in dettaglio le principali.

## TBGuid obbligatorio sulle tabelle di tipo master
Diventa ora indispensabile avere un campo univoco, detto `TBGuid`, in ogni tabella di tipo master. La gestione di tale campo è completamente demandata al framework una volta che si registra una tabella come master. Una tabella è master quando su di essa sarà definito un `DBTMaster` con o senza dei `DBTSlave` o `DBTSlaveBuffered`. Per indicare che una tabella è master è necessario utilizzare l’attributo `mastertable = ’true’` nel suo corrispondente nodo di definizione contentuo nel file `DatabaseObjects.xml` del modulo di appartenenza.
Esempio per la tabella `MA_CustomersSuppliers` definita nel modulo `ERP.CustomersSuppliers`
````xml
<DatabaseObjects>
  <Signature>CustomersSuppliers</Signature>
     <Release>400</Release>
     <Tables>
       <Table namespace="ERP.CustomersSuppliers.Dbl.MA_CustSupp" mastertable="true">
         <Create release="1" createstep="1" />
       </Table>
````
Grazie a questo attributo In fase di creazione o aggiornamento del database la console controlla per queste tabelle l’esistenza o meno del campo `TBGuid`. Se non esiste lo crea. In ogni caso è necessario effettuare l’aggiornamento del database per le righe con `TBGuid` vuoto o `NULL`. Al momento l’aggiornamento viene eseguito solo per database SqlServer utilizzando la semplice istruzione: 
````sql
UPDATE MA_CustSupp 
SET MA_CustSupp.TbGuid = NEWID() 
WHERE MA_CustSupp.TbGuid IS NULL OR MA_CustSupp.TbGuid = 0x00 
````
Mentre per Oracle non viene fatto nulla, essendo il campo `TBGuid` di tipo stringa, l’aggiornamento record per record sarebbe troppo oneroso. 
Questo permette al programmatore di non dover più inserire dentro lo script di creazione o update della tabella la gestione del campo `TBGuid`.
In fase di `BindRecord` del `SqlRecord` corrispondente alla tabella viene effettuato in maniera automatica il bind della colonna `TBGuid` senza più l’onere di scrivere `BIND_TB_GUID`.
Rimane comunque la retrocompatibilità con la versione precedente. Ovvero si può continuare a gestire manualmente il campo `TBGuid` ma diventa obbligatorio gestirlo per le tabelle di tipo master altrimenti verrà visualizzato il seguente errore a runtime:

     The table %s must have the attribute mastertable='true'.
     Please modify its table node description in the DatabaseObjects.xml 
     of the module %s and then run the 'Create or upgrade company database structure' 
     procedure in Administration Console



## Client Document che Personalizzano Tab Managers 

Una delle personalizzazioni più comuni fatta con TaskBuilder.Net è l’aggiunta di una Tab Dialog ad un Tab Manager esistente di Mago.  
TaskBuilder Studio supporta ancora gli oggetti della vecchia interfaccia `CTabManager` e `CTabDialog`, tuttavia il codice sorgente di Mago4 non li utilizza più.  
La classe `CTileManager` è usata in sostituzione, ed è di fatto derivata dall’oggetto `CTabManager`. Per questo motivo, il metodo `CClientDoc::AddTabDialog` che si usava per personalizzare i tab manager via client document, è ancora in grado di funzionare.

Non ci sono interventi necessari se non si specificava il parametro `strTabMngRTName`, ossia ci si collegava al primo (spesso l'unico) Tab Manager della form.

In caso contrario l'aggiunta si può effettuare solo indicando in un apposito file JSON di configurazione l'identificativo stringa del TileManager che si personalizza; questo argomento viene trattato nella sezione dedicata al passaggio al codice json.

Tramite il parametro `nsSelectorImage` si può indicare il namespace dell’immagine da usare nella bottoniera verticale del tile manager, in questo modo:
````C++
AddTabDialog
  (
    IDD_CUSTOMERCONTRACT_CUSTOMERCONTRACT,
    RUNTIME_CLASS(CustomerContractCustomerContractTabDlg),
    _T(""), -1, 0, ERPIcon(szIconDocumentOK, TILEMNG)
  );
````

## Client Document che personalizzano Bodyedits 
La classe `CBodyEdit` di Task Builder implementa la nuova interfaccia grafica ed alcune nuove funzionalità, ma è rimasta sostanzialmente invariata. Si troverà qualche modifica nella gestione delle immagini, nella gestione delle nuove toolbar e nelle totalizzazioni, ma il processo di personalizzazione da Client Document è rimasto quello delle versioni .Net.

È consigliabile comunque controllare i metodi `CClientDoc::CustomizeBodyedit` e `Customize` del proprio codice sorgente. Se contiene delle `if` o dei controlli su `Runtime Class` o `namespace` dei Bodyedit personalizzati, bisogna essere sicuri che questi non siano stati cambiati.  
Nei sorgenti di ERP solo il codice delle batch è stato ampiamente ristrutturato, pertanto non si dovrebbero rilevare grosse differenze, ma è consigliabile effettuare un controllo.

Vanno quindi adeguate le istruzioni di `if` che utilizzano `pBodyEdit->GetRuntimeClass()` oppure `pBodyEdit->GetNamespace()` laddove il codice di ERP ne ha modificato le derivazioni di classe o la composizione di namespace.  
Per ulteriori dettagli è necessario riferirsi al codice di ERP a cui ci si collegava. 


# Passi successivi

Quanto fatto finora ha permesso di convertire la solution ottenendo un codice compilabile; non è ancora possibile eseguire la propria applicazione, in quanto le risorse grafiche sono definite nel vecchio formato RC.
Il prossimo passo, infatti, sarà quello di passare al formato TB Json.
 
> :warning: **Attenzione!** le prime versioni di TaskBuilder Studio 2.x potrebbero ancora mostrare 
> retrocompatibilità con le risorse definite tramite RC, e quindi caricarle anche in assenza 
> dei `.tbjson` nella versione desktop. Tale formato è comunque **deprecato** e non ne è garantito 
> in nessun modo il corretto funzionamento, neanche per la versione desktop. 

Possiamo a questo punto continuare con il prossimo argomento: [[Dal formato rc al json]].


