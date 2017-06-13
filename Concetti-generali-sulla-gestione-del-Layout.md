## Prima di iniziare

In queste pagine affronteremo alcuni concetti generali sulla gestione del layout delle finestre. Partendo dal dimensionamento delle finestre di base (le tiles) verranno affrontate le logiche principali degli algoritmi di riposizionamento e ridimensionamento degli oggetti grafici. Vedremo anche quali sono le principali impostazioni che li governano e come possono essere modificate.

## Dimensionamento delle finestre data entry

Le dimensioni sono in principio dinamicamente adattabili in funzione dello schermo, comunque si parte da una disposizione di default di questo tipo:

IMG

### Dimensionamento delle tiles

Le dimensioni sono in principio dinamicamente adattabili in funzione dello schermo. Le tiles possono essere dichiarate STANDARD, MINI, WIDE, LARGE o AUTOFILL. Il tipo AUTOFILL occupa tutto lo spazio disponibile, mentre per gli altri tipi ci sono dimensioni minime e massime per altezza e larghezza. (le dimensioni di partenza vengono comunque poi modificate in funzione del layout, vedi dopo). Le dimensioni riportate sono in dialog units. La dimensione da disegnare nell’editor non comprende lo spazio del titolo, che viene aggiunto dopo.

IMG

L’altezza della tile viene determinata sulla base del control visibile più basso. Si puo’ quindi sfruttare questa funzionalità per posizionare nelle ultime righe i campi visibili solo in certe configurazioni.
Nelle tiles STANDARD la parte statica è opzionale. Nelle tiles di tipo MINI la parte statica normalmente non è presente.

## Gestione del Layout

I layout servono a disporre un gruppo di elementi sullo schermo secondo una regola precisa. Con “elementi” si intende di norma oggetti di classe CTileDialog, ma non solo. Gli elementi vengono tra loro raggruppati all’interno di Container; è il Container ad applicare la regola di layout e disporre secondo questa gli elementi in esso contenuti, nello spazio ad esso assegnato. Un Container può a sua volta essere un elemento racchiuso da un Container esterno, e così via senza limiti di nesting.

IMG

Gli elementi che possono essere disposti secondo un layout all’interno di un container sono:
* TileDialog
* TilePanel
* Container
* TileGroup
* TileManager
* TabManager 
* Bodyedit

Gli elementi che al loro interno gestiscono un Container, e che quindi possono applicare delle regole di layout agli elementi che contengono, sono:
* Container
* TileGroup 
* TilePanel
* View

## Tipi di layout

Ogni Container applica agli elementi in esso contenuti una regola di layout, da impostare con la chiamata SetLayoutType(). I LayoutType disponibili sono i seguenti.

### Il Formato Colonnare: COLUMN

Gli elementi vengono disposti in un formato multi-colonna, dove la larghezza di ogni colonna è quella predefinita dell’elemento, mentre l’altezza dipende dal contenuto. Se l’ampiezza disponibile non è sufficiente a contenere tutte le colonne, quelle eccedenti vengono portate su una riga successiva, e così via.
Specificando il parametro SetLayoutAlign (STRETCH) (default), altezza e larghezza di ogni colonna viene proporzionata in modo da non lasciare spazi vuoti sul layout. Specificando il parametro SetLayoutAlign (BEGIN)  le colonne non saranno ridimensionate.

IMG

### Il Vertical e l’Horizontal Box: HBOX / VBOX

Questi due tipi di layout si comportano in modo identico, solo in due direzioni diverse: HBOX dispone il suo contenuto orizzontalmente, VBOX verticalmente.
Gli elementi vengono disposti orizzontalmente (verticalmente) nello spazio riservato al Container. Il layout divide opzionalmente lo spazio orizzontale (verticale) tra gli elementi in esso contenuti tramite un parametro di “flex” applicato a ciascuno di essi; ogni elemento con un indice di “flex” verrà ridimensionato orizzontalmente (verticalmente) secondo il valore di “flex” rapportato alla somma di tutti gli elementi che hanno un valore di “flex” indicato. (Es.: se tre elementi hanno flex pari a 2, 2, 1 rispettivamente, lo spazio disponibile sarà diviso in 5 parti, assegnandolo in proporzione alla flex).
Tutti gli elementi con indice di “flex” pari a 0 non saranno ridimensionati orizzontalmente (verticalmente).
L’altra dimensione degli elementi (verticale per HBOX, orizzontale per VBOX) può essere modificata specificando il parametro di SetLayoutAlign come segue:

* BEGIN : gli elementi vengono allineati nella parte alta (sinistra) del Container.
* MIDDLE : gli elementi vengono centrati verticalmente (orizzontalmente) nel Container.
* END: gli elementi vengono allineati nella parte bassa (destra) del Container.
* STRETCH : gli elementi vengono ridimensionati per riempire l’intera altezza (larghezza) disponibile nel Container.
* STRETCHMAX : gli elementi vengono ridimensionati rendendoli tutti pari al più alto (largo).


IMG

## Regole di Ridimensionamento delle Tiles
Rispetto alle dimensioni iniziali indicate nel file .RC, le tile vengono ridimensionate per effetto del layout.
L’ area statica
L’area statica (se presente) viene ridimensionata solo alla creazione della tile, in funzione delle descrizioni localizzate. La larghezza viene impostata in modo uniforme nello stesso tile group, per contenere la più larga tra le descrizioni localizzate; viene comunque mantenuta tra un minimo ed un massimo (circa +/- 20% della dimensione standard, ci sono appositi parametri in DefaultTheme.config). L’area statica non viene mai ridimensionata durante l’uso. 
Ridimensionamento verticale
In fase di creazione la tile viene resa alta quanto basta a contenere il control non nascosto più in basso. In funzione del layout potrà essere resa più alta, ma per default non più bassa di tale dimensione.
Nel caso il layout richieda un’altezza inferiore, i control saranno quindi tagliati (o compariranno le scrollbar sulla view). Per variare questo comportamento (es.: tile che contiene un BodyEdit), impostare SetMinHeight(0). 
Volendo potrà essere impostato anche un valore fisso per SetMinHeight() (espresso in pixel).

### Ridimensionamento orizzontale
In fase di creazione la tile viene resa larga in corrispondenza della sua tipologia (STANDARD, MINI, WIDE). In funzione del layout potrà essere resa più larga o più stretta. Per default il ridimensionamento avviene entro certi limiti: +/- 20% della dimensione di partenza. (Nota: se allargata oltre il massimo la tile apparirà comunque visivamente più larga, anche se la sua client area non verrà estesa) 
I control che terminano vicino al bordo destro (entro 15 pixel, parametro di DefaultTheme.config) verranno considerati “ancorati” al bordo e si ridimensioneranno di conseguenza.
Per consentire alla tile di allargarsi oltre il default, (es.: in caso di campi descrittivi che possono essere utili se allargati in tutto lo spazio disponibile), è possibile impostare SetMaxWidth(FREE).
Viceversa, per impedire alla tile di allargarsi o restringersi rispetto al suo disegno, impostare SetMaxWidth(ORIGINAL). (Nota: come detto, visivamente la tile sembrerà allargarsi, ma la sua client area resterà fissa e i control non si ridimensioneranno). 
Volendo potrà essere impostato anche un valore fisso per SetMaxWidth() (espresso in pixel).

