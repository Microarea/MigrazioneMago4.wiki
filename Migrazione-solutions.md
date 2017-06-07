# Migrazione solutions
La migrazione delle solutions consiste nel passaggio a Visual Studio 2015 e all’adattamento del proprio codice sorgente ad alcune modifiche introdotte in TaskBuilder Studio e nei sorgenti di ERP.
## Visual Studio 2015
Help sul passaggio a Visual Studio 2015
Link al documento di Bruna per il passaggio a Visual Studio 2015

## Cambiamenti introdotti dalla nuova piattaforma di Task Builder
La piattaforma di Task Builder introduce i seguenti cambiamenti:
* Adattamento ad eventuali inclusioni e dipendenze da ERP
* TBGuid obbligatorio sulle tabelle di tipo master

### Adattamento ad eventuali inclusioni e dipendenze da ERP
In ERP non esistono più i file con estensione `.rc` e `.hrc`. Sono anche stati ….

### TBGuid obbligatorio sulle tabelle di tipo master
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

