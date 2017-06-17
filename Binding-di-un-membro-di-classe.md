Quando il DataObj è un membro di classe, il campo deve essere registrato nel metodo virtuale "OnAttachData" della classe CAbstractFormDoc o di CClientDoc. 
Per la registrazione si possono usare le seguenti macro a seconda del tipo di documento su cui si sta lavorando:
1) DECLARE_VAR_JSON, da usare nelle classe che derivano da CAbstractFormDoc 
2) DECLARE_VAR_JSON_WITH_PREFIX, da usare nelle classe che derivano da CBSP e CClientDoc

Nel primo caso, supponiamo di avere il membro di classe m_Item, nel json aggiungiamo il tag:
```
"binding" : 
{
     "datasource" : "Item"
}
```
dove la stringa "Item" per essere riconosciuta dal codice Json deve essere registrata nel metodo "OnAttachData":

```
void OnAttachData()
{
      DECLARE_VAR_JSON(Item)
}
```

La macro DECLARE_VAR_JSON così definita 
```
#define DECLARE_VAR_JSON(a)       DECLARE_VAR(_T(#a), m_##a)
```
prende come parametro in input il nome del campo dichiarato nel .h senza il prefisso "m_". Questa macro aggiunge ad un array gestito dal framework, l'associazione tra la stringa e il DataObj.

