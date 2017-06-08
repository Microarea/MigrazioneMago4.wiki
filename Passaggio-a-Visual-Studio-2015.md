## Impostazione delle cartelle di lavoro per Visual Studio 2015 
Prima di migrare le solution dei sorgenti, dobbiamo preparare Visual Studio 2015 a lavorare con i giusti percorsi di compilazione. Chiudiamo tutte le istanze di Visual Studio 2015 e creiamo un file con estensione `.props` per ogni applicazione ([https://msdn.microsoft.com/it-it/library/669zx6zc.aspx](https://msdn.microsoft.com/it-it/library/669zx6zc.aspx)).  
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
## Migrazione delle Solution da VS 2010 a VS 2015 
Le solution realizzate con Visual Studio 2010 non possono essere aperte con Visual Studio 2015: devono essere migrate. Aprendo una vecchia solution da Visual Studio 2015, partirà uno strumento di migrazione automatica che proporrà di migrare tutti i progetti.  
Apriamo la nostra solution ed eseguiamo l’operazione; vi consigliamo di mantenere l’opzione che esegue anche il backup dei file modificati.  
Al termine controlliamo eventuali errori e avvertimenti forniti dalla finestra di riepilogo finale: i progetti devono essere tutti convertiti senza errori.

> :information_source: **Nota**: qualora si sia installato il Visual Studio versione inglese e Language Pack Ita, 
> potrebbe verificarsi un problema di incompatibilità che impedisce di impostare le “Proprietà” 
> dei progetti C++ dal Visual Studio. Per risolvere il problema è necessario disinstallare il 
> Language Pack Ita.

### Associazione del file .Props alla solution 
Una volta che la solution è aperta e caricata, dobbiamo associarle il nuovo file `.props` allo scopo di compilare. Nel menu del Visual Studio selezioniamo la voce Property Manager.

[[screenshots/VisualStudioProps-1.png]]

Verranno visualizzati i progetti della solution. Selezioniamoli e con il tasto destro del mouse scegliamo la voce *Add Existing Property Sheet…*

[[screenshots/VisualStudioProps-2.png]]

E quindi selezioniamo il nuovo file `<MyApp.Props>` creato al punto precedente. Ora i percorsi di compilazione devono essere corretti.

### Modifiche ai file di progetto (`.vcxproj`)
Nel nuovo ambiente tutti i progetti devono essere modificati in alcune proprietà e settaggi. Andiamo ora nel menu del tasto destro del mouse del primo progetto e selezioniamo la voce Proprietà. L’elenco delle variazioni da apportare devono essere sia nella sezione Debug che nella sezione Release del Configuration Manager:

Configuration Properties | Setting Name | Value | Notes
-------------------------|--------------|-------|------
C++, Language        | Treat WChar_t as Built In Type | Yes (/Zc:wchar_t)	
C++, Command Line    | Additional Option Box | /Zm180	
C++, Code Generation | Enable String Pooling | Yes (/GF) | Solo per i progetti mixed mode
Linker, General      | Additional Library Directories | ;$(TBOCLib) | aggiungere il nuovo path all’esistente e verifica di avere il seguente valore: $(OutDir);%(AdditionalLibraryDirectories);$(TBOCLib) 
Linker, Input        | Additional Dependencies | TbGes.lib | cancellare tutti i riferimenti a TBGenlib.lib, TBGenlibUI.lib, TBOleDB.lib, TbWoormEngine.lib e lasciare solo TbGes.lib in sostituzione
Debugging            | Command | C:\Dev4\Apps\TbAppManager \debug\TbAppManager.exe | Il file eseguibile da usare in debug ha cambiato nome da Mago.net a TbAppManager.

