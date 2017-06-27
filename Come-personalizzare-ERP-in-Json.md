In questa pagina ci soffermiamo sulle personalizzazioni di Mago via Client Document.

Ai seguenti link trovate i principali tipi di personalizzazioni:
* [[Aggiungere un Tile Group in un Tile Manager|Personalizzazione di un Tile Manager]]
* [[Aggiungere una Tile Dialog in un Tile Group|Personalizzazione di un Tile Group]]
* [[Aggiungere un bottone ad una Toolbar|Personalizzazione della Toolbar]]
* [[Aggiungere colonne ad un Body Edit|Personalizzazione di un Body Edit]]


Noterete che in tutti i tipi di personalizzazione, i passi da seguire sono a grandi linee i seguenti:

1) Creare un nuovo file tbjson in cui tradurre l'istruzione C++ con la quale personalizzate il server document
2) Modificare il file ClientDocumentObjects.xml presente nella cartella ModuleObject della vostra personalizzazione. In questo file dovrete registrare la vostra personalizzazione indicando la corrispondenza tra il nuovo file json creato al passo precedente e il file json che descrive il layout del server document

Nel caso in cui la vostra personalizzazione riguardasse un sottoinsieme di una famiglia di classi, ricordatevi di usare nel file json creato al passo 1 il seguente tag:

```json
"activation": "Defined('myVar')"
```

La funzione "Defined('myVar')" prende in input una variabile myVar di tipo booleano che va dichiarata, valorizzata e registrata nel proprio Client Document. In questo modo, si è certi che la parte grafica descritta in json verrà caricata solo sul server document sul quale si è registrato il proprio Client Document e non su tutta la famiglia.

Andare alla pagina [Personalizzazione della Toolbar](https://github.com/Microarea/MigrazioneMago4/wiki/Personalizzazione-della-Toolbar#come-personalizzare-la-toolbar-in-json) per vedere un esempio di applicazione di questo tag.
