Il processo di migrazione del layout consiste nei seguenti passi:
* generazione dei file in formato tbjson\hjson a partire dai file rc\hrc presenti in Solution
* descrizione del layout in json ovvero tutte la classi C++ che descrivono l'interfaccia grafica dovranno essere tradotte in Json
* modifica alla registrazione del documento che dovrà puntare ad un file json in sostituzione alle classi di Frame e View

Nel corso di questa guida ci baseremo su un'applicazione realizzata con la piattaforma TaskBuilder.net che chiameremo "Comics".

Prenderemo come esempio un semplice documento dal nome "Boxes" il cui layout viene definito in una classe derivata da _CMasterFormView_ e contiene:
* alcuni AddLink di campi in testa
* un AddLink di un CTabManager con due tab dialog:
  * la prima CTabDialog, che chiameremo "Collections", ha un body edit
  * la seconda CTabDialog, che chiameremo "Entries", anch'essa ha un body edit

Nella seguente immagine potete vedere come si presenta il documento in stile Mago.net con la piattaforma di Mago4:

[[screenshots/BoxesNoOutline.png]]


Iniziamo ad analizzare nel dettaglio le vari fasi del porting.

1) Partiamo dalla generazione delle risorse json. Alla pagina [dal formato rc al json](https://github.com/Microarea/MigrazioneMago4/wiki/dal-formato-rc-al-json) troverete le istruzioni per usare un tool che andrà a generare tanti file tbjson\hjson quanti sono i vostri rc\hrc.

2) Una volta create le risorse json, si possono iniziare a tradurre le istruzioni C++ nel nuovo formato. 
Alla pagina [outline documento](https://github.com/Microarea/MigrazioneMago4/wiki/Outline-documento) troverete le indicazioni per convertire in json gli oggetti Frame, View e Toolbar.
Cambiando infine la registrazione del documento, non vedrete più il layout descritto dalle classi C++ ma quello descritto dai file json.

3) Il cuore della migrazione riguarda il binding dei dati. Questa parte deve essere fatta sulle singole tab dialog o tile dialog. Alla pagina [binding dei dati](https://github.com/Microarea/MigrazioneMago4/wiki/Binding-dei-dati) trovate le istruzioni per tradurre le istruzioni di AddLink, AddColumn e le restanti.
Mano a mano che procedete con il porting di una tab\tile dialog, aggiungetela alla vostra View descritta in json. In questo modo potrete testare il risultato del vostro lavoro poco alla volta.




