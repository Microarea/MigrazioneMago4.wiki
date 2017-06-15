In seguito del passaggio all’uso dei file .tbjson  per descrivere il layout grafico dei nostri documenti è stato introdotto l’uso di un "contenitore", un file .tbjson che elenca gli elementi che compongono l’interfaccia del documento, frame, toolbar, view, ecc.
[[screenshots/DescrizioneLayout.PNG]]

Quello che vedremo in questa pagina è un esempio di creazione della struttura dell’interfaccia di un documento attraverso l’uso di EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json.
Potete seguire tutte tutti le istruzioni necessarie per l’installazione e l’uso del tool, nella seguente pagina: http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx.

L’esempio è stato realizzato partendo da una applicazione realizzata in Taskbuilder.net, per la quale sono stati eseguiti i primi 2 passaggi indicati nella sezione “Come effettuare la migrazione”, nella documentazione “Migrazione da TB.net a TB Studio” (https://github.com/Microarea/MigrazioneMago4/wiki ), in realtà i passi che seguono possono essere applicati in generale per la creazione di un nuovo documento realizzato con TB Studio.

Il documento che useremo è Boxes, realizzato con Taskbuilder.net, la sua struttura è formata dai seguenti elementi:  
* IDD_BOXES che conteneva tutti i dati di testa del documento ed un tabber;
* IDD_BOX_COLLECTIONS (scheda collezioni), IDD_BOX_ENTRIES (scheda movimenti) che sono relative a due tabdialog, agganciate al tabber.

Questo è l’aspetto del documento prima di effettuare le modifiche.

[[screenshots/BoxesNoOutline.png]]

Quello che realizzeremo creazione del file contenitore per l’interfaccia, registrazione ed eliminazione del sorgente che definiva ed implementava la View e la Frame di documento.

L’interfaccia sarà descritta nel seguente modo:

[[screenshots/StrutturaView.png]]

È importante evidenziare che in questo esempio abbiamo scelto di suddividere la descrizione della interfaccia in tanti file, uno per ogni TileDialog (IDD_BOX_COLLECTIONS, IDD_BOX_ENTRIES), uno per il TileManager (IDD_BOXES_TABBER) uno per la View (IDD_BOXES_VIEW), in realtà questo non è obbligatorio, si potrebbe utilizzare un unico file all’interno del quale al posto di un elenco di referenze ad altri file descrittivi, ci sarebbe la descrizione dell’intera interfaccia.

# Primi passi
Aprite Easy Studio Designer e Posizionatevi nel pannello destro e cercate nell’albero della finestra “Form Explorer” la vostra applicazione.

[[screenshots/Inizio.png]]

Nella nostra struttura IDD_BOXES è associato alla View principale di documento:









