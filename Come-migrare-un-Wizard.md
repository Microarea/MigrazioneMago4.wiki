# Migrazione Wizard

1) La classe del documento che prima derivava da _CAbstractFormDoc_, dovrà ora derivare da _CWizardFormDoc_
2) Il layout è definito interamente in json
3) Registrare nel file interface il documento collegato al relativo file json

Vediamo nel dettaglio questi passi.

# Il layout è definito interamente in json

Creare un file IDD_MY_WIZARD_FRAME.tbjson che descrive la frame e andrà a sostituire la classe che prima derivava da CWizardBatchFrame

```Json
{
  "href": "M.Framework.TbGes.TbGes.IDD_WIZARD_FRAME",
  "wizard": true,
  "stepper": true,
  "name": "SaslFatturazioneWizardFrame",
  "items": [
    {
      "href": "IDD_SASLFATTURAZIONE_WIZARD"
    }
  ]
}
```

Creare un file IDD_MY_WIZARD_VIEW.tbjson che descrive la view e andrà a sostituire la classe che derivava da CWizardFormView


```Json
{
  "id": "IDD_MY_WIZARD_VIEW",
  "type": 1, //View
  "text": "Benvenuti nel wizard",
  "name": "MyName",
  "child": true,
  "items": [
    {
      "id": "IDC_WIZARD_TAB",
      "type": 16, //Tabber
      "name": "TabberName",
      "wizard": true,
      "items": [
        {
          "href": "IDD_WIZARD_TAB_DIALOG"
        }
      ]
    }
  ]
}
```

Creare un file IDD_WIZARD_TAB_DIALOG.tbjson che descrive la Wizard Tab Dialog e andrà a sostituire la classe che prima derivava da CWizardTabDialog. Nel layout della Wizard Tab Dialog ora aggiungiamo il Tile Group e non facciamo più gli AddLink ai campi.

```Json
{
  "id": "IDD_WIZARD_TAB_DIALOG",
  "type": 66, //View
  "name": "MyName",
  "text": "MyText",
  "items": [
    {
      "id": "IDC_TILE_GROUP",
      "type": "TileGroup",
      "name": "MyName",
      "text": "MyText",
      "layoutType": 4, /*VBOX*/
      "ownsPane": true,
      "items": [
        {
          "href": "IDD_TILE_DIALOG"
        }
      ]
    }
  ]
}
```


Creare un file IDD_TILE_DIALOG.tbjson che descrive la Tile Dialog che andrà inserita nel Tile Group contenuto nella Wizard Tab Dialog descritta in json al passo precedente.


```Json
{
  "id": "IDD_TILE_DIALOG",
  "type": "Tile",
  "text": "MyText",
  "width": 250,
  "height": 250,
  "child": true,
  "name": "MyName",
  "size": 2,
  "items": [
   {
             // Descrizione Add Link
   },
   {
             // Descrizione Add Link
   }
  ]
}
```

## Registrazione documento 
	
Modificare la registrazione del proprio documento fatta nel file interface. Non vanno più indicate le classi C++ che descrivono il layout di View e Frame perché non esistono più. Al suo posto dovrà essere indicato il nome del file json che descrive l'intero layout di documento.
 
```c++	
REGISTER_MASTER_JSON_TEMPLATE
(
    szDefaultViewMode,
    BDMyWizard,
    IDD_MY_WIZARD_FRAME
)
```