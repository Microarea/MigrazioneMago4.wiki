# Outline documento

In seguito del passaggio all’uso dei file .tbjson  per descrivere il layout grafico dei nostri documenti è stato introdotto l’uso di un “contenitore”,  un file .tbjson che elenca gli elementi che compongono l’interfaccia del documento, frame, toolbar, view, ecc.

[[screenshots/DescrizioneLayout.PNG]]

Quello che vedremo in questa pagina è un esempio di creazione della struttura dell’interfaccia di un documento attraverso l’uso di EasyStudio Designer, lo strumento inserito in TaskBuilder Studio per creare o modificare file Json.
Potete seguire tutte tutti le istruzioni necessarie per l’installazione e l’uso del tool, nella seguente pagina: http://www.microarea.it/MicroareaHelpCenter/RefGuide-TBS-EasyStudioDesigner.ashx.

L’esempio è stato realizzato partendo da una applicazione sviluppata con Taskbuilder.net, per la quale sono stati eseguiti i primi 2 passaggi indicati nella sezione “Come effettuare la migrazione”, nella documentazione “Migrazione da TB.net a TB Studio” (https://github.com/Microarea/MigrazioneMago4/wiki ), in realtà i passi che seguono possono essere applicati in generale per la creazione di un nuovo documento realizzato con TB Studio.

Il documento che useremo è Boxes, realizzato con Taskbuilder.net, la sua struttura è formata dai seguenti elementi:  
* IDD_BOXES che conteneva tutti i dati di testa del documento ed un tabber;
* IDD_BOX_COLLECTIONS (scheda collezioni), IDD_BOX_ENTRIES (scheda movimenti) che sono relative a due tabdialog, agganciate al tabber.



