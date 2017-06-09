Ecco un elenco di altri possibili errori di compilazione.


### error C2440: 'type cast': cannot convert from 'void (__thiscall [mia funzione]::* )(void *)' to 'INT_PTR_VOIDPTR'	
Può accadere per i metodi elencati nella `TB_EVENT_MAP`. La tipologia `INT_PTR_VOIDPTR` in VS 2010 permetteva di associare anche metodi che tornavano `void`, mentre il prototipo è definito con il tipo di ritorno pari ad `int`.  
In VS 2015 questo non è più possibile.

*Soluzione*  

Cambiare il tipo di ritorno in `int`, tornare un valore qualsiasi (es.: 0) se questo non interessa.

### error C2065: 'CrossRefPersonalizationObjects': undeclared identifier
In Mago.net questa classe consentiva di personalizzare la chiave di collegamento degli oggetti collegati tramite le Cross References. 

*Soluzione*  

Attualmente questa funzionalità non è disponibile in Mago4.

