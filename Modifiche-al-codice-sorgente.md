Nonostante la solution dell’applicazione abbia compilato correttamente, suggeriamo di applicare subito alcune modifiche al proprio codice allo scopo di supportare alcune nuove funzionalità.  
TaskBuilder Studio e Mago4 implementano alcune nuove caratteristiche e ne hanno modificate alcune altre, analizzaimo in dettaglio le principali.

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


## Barre degli Strumenti Personalizzate (Toolbars)
Passando alla libreria di controlli BCGSoft, la barra degli strumenti ha perso la sua derivazione dalla classe CToolbar di MFC ed è diventata un controllo particolare chiamato `CBCGPTabbedToolbar` contenente tabs e `CBCGPToolbar` (toolbar a tab). La visualizzazione delle tab è comandata dal tasto Switch.  
Questa migrazione rende necessario rivedere il processo di personalizzazione relativo e adeguarne le istruzioni. Vediamo una breve sintesi dei cambiamenti.

TaskBuilder Studio crea in automatico una `CBCGPTabbedToolbar` e 3 toolbar in 3 tab: `Main` (la ex `PrimaryToolbar`), `Aux` e `Tools` (la ex `AuxToolbar`). Sono tutte tecnicamente estendibili nel metodo virtuale `
````
CxxxxFrame::OnCustomizeTabbedToolBar(CTBTabbedToolbar* pTabbedBar)
````
e identificabili grazie al metodo
````
CTBToolBar* pToolBar = m_pTabbedToolBar->FindToolBar([nome toolbar]); // es. szToolbarNameMain
````
È inoltre possibile aggiungerne delle nuove con il metodo 
````
CMasterFrame::CreateEmptyToolBar([nome toolbar], [titolo toolbar]). 
````
È possibile personalizzare le toolbar aggiungendo `Edit`, `Combo` e `Label` come nelle versioni precedenti, tuttavia, i controlli da aggiungere hanno cambiato derivazione e fisionomia.  
È cambiata infine la gestione delle drop down.

Per i vari tipi e le relative sintassi, rimandiamo al codice sorgente di Mago4 che consente di avere un notevole numero di esempi e di tipi di personalizzazione.
È necessario inoltre ricordare che nella nuova interfaccia di Mago4 i bottoni disabilitati NON sono visibili. 

Per adeguare il proprio codice alla nuova gestione è necessario quindi applicare le modifiche descritte di seguito.  
Non facendolo le proprie personalizzazioni non avranno effetto, le toolbar visualizzate saranno solo quelle standard.

Occorre sostituire l’implementazione del metodo `CxxxxFrame::CreatePrimaryToolbar` con il metodo equivalente `CxxxxFrame::OnCustomizeTabbedToolBar(CTBTabbedToolbar* pTabbedBar)`. 

Per quanto riguarda il metodo `CxxxxFrame::CreateAuxToolbar()`, per aiutare la migrazione è stata temporaneamente tenuta una specie di gestione di retrocompatibilità che consente di creare la toolbar con le vecchie istruzioni; il contenuto di questa viene travasata nella nuova tabbed toolbar alla sezione “Aux”.  
Questa gestione, tuttavia, è solo temporanea e non gestisce tutte le istruzioni possibili. Sconsigliamo di utilizzarla e di passare al nuovo metodo di `OnCustomizeTabbedToolBar`.

>:information_source: **Nota**: mentre il metodo `AddButton` nella `CreateAuxToolbar` gestisce ancora le immagini da risorsa (rc), il metodo `AddButton` disponibile nella `OnCustomizeTabbedToolBar` prevede il passaggio alla gestione delle immagini su file system e l’uso delle istruzioni `TbIcon` e `ERPIcon`. È necessario inoltre sottolineare che le immagini di TaskBuilder Studio e di Mago4 sono già passate alla nuova gestione e non sono più disponibili come risorsa.

I metodi `AddButton` e `SetDropDown` sono ancora presenti sostanzialmente con le medesime caratteristiche, tuttavia hanno cambiato l’ordine e il tipo dei parametri riguardanti la gestione immagini. 

I metodi di personalizzazione da Client Document `AddButton` sono sostanzialmente gli stessi e sono stati attrezzati per aggiungere i bottoni nella nuova struttura. Il parametro `sToolbarName` viene usato per discriminare la toolbar da personalizzare.  
Verificate che l’aggiunta avvenga usando il nome della toolbar desiderata.

## Client Document che Personalizzano Tab Managers 

Una delle personalizzazioni più comuni fatta con TaskBuilder.Net è l’aggiunta di una Tab Dialog ad un Tab Manager esistente di Mago.  
TaskBuilder Studio supporta ancora gli oggetti della vecchia interfaccia `CTabManager` e `CTabDialog`, tuttavia il codice sorgente di Mago4 non li utilizza più.  
La classe `CTileManager` è usata in sostituzione, ed è di fatto derivata dall’oggetto `CTabManager`. Per questo motivo, il metodo `CClientDoc::AddTabDialog` che si usava per personalizzare i tab manager via client document, è ancora in grado di funzionare.

Non ci sono interventi necessari se non si specificava il parametro `strTabMngRTName`, ossia ci si collegava al primo (spesso l'unico) Tab Manager della form.

In caso contrario l'aggiunta si può effettuare solo indicando in un apposito file JSON di configurazione l'identificativo stringa del TileManager che si personalizza; questo argomento viene trattato nella sezione dedicata al [[Passaggio a .tbjson]].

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

> :warning: **Attenzione!** le prime versioni di TaskBuilder Studio 2.x potrebbero ancora mostrare 
> retrocompatibilità con le risorse definite tramite RC, e quindi caricarle anche in assenza 
> dei `.tbjson` nella versione desktop. Tale formato è comunque **deprecato** e non ne è garantito 
> in nessun modo il corretto funzionamento, neanche per la versione desktop. 

Prima di proseguire, tuttavia, è necessario considerare che per ora è stata solo convertita la solution ottenendo un codice compilabile ed eseguibile.  
Non sono state applicate nessuna delle caratteristiche del nuovo ambiente di sviluppo: i nostri documenti avranno l’interfaccia delle versioni di Mago.net! Poiché Mago4 ha cambiato la sua veste, probabilmente vedremo una “spiacevole mescolanza” composta dalla vecchia e dalla nuova interfaccia. Questo quindi non è il vero punto di arrivo, prima dobbiamo tuffarci nel prossimo argomento. 


