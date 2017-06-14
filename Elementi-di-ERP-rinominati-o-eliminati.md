Riportiamo un elenco **NON COMPLETO E NON ESAUSTIVO** delle principali modifiche ai nomi od eleminazioni di elementi dai sorgenti di ERP.

### `IDC_RW_` / `IDC_BE_`
In TaskBuilder.net era necessario distinguere gli `IDC` dei controlli presenti nelle Row View e quelli corrispondenti alle colonne del Body Edit. Di conseguenza poteva essere necessario intercettare un evento (es.: `ON_EN_VALUE_CHANGED`) su entrambe i controlli.

in TaskBuilder Studio questa distinzione non è più necessario, quindi c'è un solo `IDC` per Row View e Body Edit.  
Nei sorgenti di ERP le coppie di `IDC` sono state rinominate rimuovendo `BE` e `RW`:
````
IDC_RW_XXX  - IDC_BE_XXX  =>  IDC_XXX
````
### `#include <Locations\*>`
In Mago4 la gestione delle Ubicazioni (cartella `Locations`) è stata eliminata, quindi ogni riferimento al corrispondnete codice sorgente deve essere eliminato.
