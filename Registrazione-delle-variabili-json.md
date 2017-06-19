Per poter registrare le proprie variabili definite nelle classi derivate da CAbstractFormDoc, CClientDoc o CBusinessServiceProviderObj si possono usare le seguenti macro:
1) DECLARE_VAR_JSON
2) DECLARE_VAR_JSON_WITH_PREFIX

La macro DECLARE_VAR_JSON prende come parametro in input una stringa corrispondente al nome del campo dichiarato nel .h senza il prefisso "m_". 
Questa macro aggiunge ad un array gestito dal framework, l'associazione tra la stringa e il DataObj. In questo modo possiamo riferirci al DataObj attraverso la suddetta stringa.

La seconda macro DECLARE_VAR_JSON_WITH_PREFIX ha gli stessi effetti della prima ma prende in input tre parametri:
1) un prefisso di tipo stringa
2) il nome del DataObj senza il prefisso "m_"
3) il puntatore al documento su cui effettuare la registrazione del DataObj che potrà corrispondere a: 
   * m_pServerDocument, quando il DataObj è dichiarato in una classe derivante da "CClientDoc"
   * m_pCallerDoc, quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato sul documento chiamante
   * GetDocument(), quando il DataObj è dichiarato in una classe derivante da "CBusinessServiceProviderObj" ed è visualizzato in una finestra separata dal documento chiamante

Questa macro viene usata nei Client Document e nei BSP per evitare casi di nomi duplicati tra membri di classe del server document e quelli dichiarati nei Client Document o BSP. Visto che l'array in cui vengono registrate le nostre variabili, non ammette stringhe duplicate, abbiamo pensato di assegnare dei prefissi 



Vediamo qui un esempio d'uso della seconda macro DECLARE_VAR_JSON_WITH_PREFIX nel caso di un Client Document di esempio "CDMyTest":

```
//-----------------------------------------------------------------------------
BOOL CDMyTest::OnAttachData()
{	
	DECLARE_VAR_JSON_WITH_PREFIX(_T("CDMyTest"), ImageBox, GetServerDocument());
	return TRUE;
}
```