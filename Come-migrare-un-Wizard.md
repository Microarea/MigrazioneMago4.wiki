# Migrazione Wizard

* La classe del documento che prima derivava da _CAbstractFormDoc_, dovrà ora derivare da _CWizardFormDoc_
* Il layout è definito interamente in json

Creare un file IDD_XXX_FRAME.tbjson che descrive la frame e andrà a sostituire la classe che prima derivava da CWizardBatchFrame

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

Creare un file IDD_XXX_VIEW.tbjson che descrive la view e andrà a sostituire la classe che derivava da CWizardFormView


```Json
{
  "id": "IDD_XXX_VIEW",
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