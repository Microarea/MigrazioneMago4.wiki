## Impostazione delle Cartelle di Lavoro del Visual Studio 2015 
Prima di migrare le solution dei sorgenti, dobbiamo preparare il Visual Studio 2015 a lavorare con i giusti percorsi di compilazione. Chiudiamo tutte le istanze di Visual Studio 2015 e creiamo un file con estensione `.props` per ogni applicazione ([https://msdn.microsoft.com/it-it/library/669zx6zc.aspx](https://msdn.microsoft.com/it-it/library/669zx6zc.aspx)).  
Per comodità possiamo utilizzare il file di proprietà di ERP come modello, quindi copiamo il file
````
C:\dev4\Standard\Applications\ERP\ERP.props 
````
in
````
C:\dev4\Standard\Applications\<My App>\<My App>.props
````
Con un editor di testo o xml, apriamo il file e nella sezione `<PropertyGroup>` aggiungiamo in fondo una riga per la nostra applicazione. La sintassi è la seguente:
````
<MyApp>$(TBApps)\MyApp</MyApp>
````
Salviamo e chiudiamo.
