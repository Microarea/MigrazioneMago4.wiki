## Impostazioni di  installazione Visual Studio 2017 e Sorgenti
Proponiamo di seguito i componenti che devono esser stati installati in Visual Studio 2017, la configurazione può esser verificata aprendo Vistual Studio Installer, Modify :

[[screenshots/VisualStudioInstaller.png]]

* Universal Windows Platform: 

[[screenshots/1UniversalWindowsPlatflorm.PNG]]

* .Net desktop development:

[[screenshots/2NetDesktopDevelopment.PNG]]

* Desktop development with C++:

[[screenshots/3DesktopDevelopmentC++.PNG]]

* ASP.NET and web development:

[[screenshots/4ASPNetWebDevelopment.PNG]]

* Visual Studio extension development:

[[screenshots/5VSExtensionDevelopment.PNG]]

* .NET Core cross-platform development:

[[screenshots/6NetCoreCrossPlatform.PNG]]

Seguire a questo punto le istruzioni indicate in questa pagina per Istallare e configurare l'ambiente di sviluppo  TaskBuilder Studio [Istallare e configurare l'ambiente di sviluppo  TaskBuilder Studio](http://www.microarea.it/MicroareaHelpCenter/RefGuide-Framework-InstallationGuide40.ashx)

## Impostazioni di  installazione Visual Studio 2017
Le solution realizzate con Visual Studio 2010 e 2015 non possono essere aperte con Visual Studio 2017: devono essere migrate. 

Proponiamo di seguito i passaggi da seguire nel caso in cui si provenga da verticali realizzati con Visual Studio 2010 e con Visual Visual studio 2015.

## Impostazione delle cartelle di lavoro per Visual Studio 2017
Prima di migrare le solution dei sorgenti, dobbiamo preparare Visual Studio 2017 a lavorare con i giusti percorsi di compilazione. Chiudiamo tutte le istanze di Visual Studio 2017 e creiamo un file con estensione `.props` per ogni applicazione ([https://msdn.microsoft.com/it-it/library/669zx6zc.aspx](https://msdn.microsoft.com/it-it/library/669zx6zc.aspx)).  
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

## Migrazione delle Solution da VS 2010 a VS 2017
Aprendo una vecchia solution da Visual Studio 2017, partirà uno strumento di migrazione automatica che proporrà di migrare tutti i progetti.  
Apriamo la nostra solution ed eseguiamo l’operazione; vi consigliamo di mantenere l’opzione che esegue anche il backup dei file modificati.  

[[screenshots/LoadingSolutionVS10.png]]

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
General              | Platform Toolset| Visual Studio 2015 (v140)
C++, Language        | Treat WChar_t as Built In Type | Yes (/Zc:wchar_t)	
C++, Command Line    | Additional Option Box | /Zm180	
C++, Code Generation | Enable String Pooling | Yes (/GF) | Solo per i progetti mixed mode
C++, Code Generation | Enable Function-Level Linking | Yes (/Gy+) | Necessario per la funzione di 'Edit and Continue'
Linker, General      | Additional Library Directories | ;$(TBOCLib) | aggiungere il nuovo path all’esistente e verifica di avere il seguente valore: $(OutDir);%(AdditionalLibraryDirectories);$(TBOCLib) 
Linker, Input        | Additional Dependencies | TbGes.lib | cancellare tutti i riferimenti a TBGenlib.lib, TBGenlibUI.lib, TBOleDB.lib, TbWoormEngine.lib e lasciare solo TbGes.lib in sostituzione
Debugging            | Command | C:\Dev4\Apps\TbAppManager \debug\TbAppManager.exe | Il file eseguibile da usare in debug ha cambiato nome da Mago.net a TbAppManager.

>:information_source: **Nota per le referenze a progetti c# nei progetti C++ unmanaged**: fare attenzione a ricontrollare bene le referenze alle versioni del .Net Framework 4.6.1 e ai componenti di terze parti. Qualora si presenti un errore di “incompatibilità” nell’aggiunta di una referenza ad un progetto, suggeriamo di provare ad aprire il .vcxproj con un editor di testo e aggiungere la riga `<TargetFrameworkVersion>v4.6.1</TargetFrameworkVersion>` alla sezione `<PropertyGroup Label="Globals">`.

>:information_source: **Nota per chi migra delle solutions precedenti alle versioni 3.x**: si deve verificare che la proprietà “Output Directory” (Configuration Properties | General) abbia il valore `$(TBAppsBin)\debug\` per la configurazione di debug e `$(TBAppsBin)\release\` per la configurazione di release.

>:information_source: **Nota per i progetti di installazione**: Visual Studio non supporta più i progetti di setup del Visual Studio 2010. Per questi progetti è necessario fare riferimento alla documentazione Microsoft su Microsoft Visual Studio 2017 Installer Projects [https://visualstudiogallery.msdn.microsoft.com/f1cc3f3e-c300-40a7-8797-c509fb8933b9](https://visualstudiogallery.msdn.microsoft.com/f1cc3f3e-c300-40a7-8797-c509fb8933b9).

A questo punto possiamo provare ad eseguire il primo Rebuild All dell’applicazione. A seconda della tipologia e della natura del codice è molto probabile che avremo degli errori nella finestra di Output.

## Gli errori di compilazione più comuni
Se l’applicazione migrata non compila, probabilmente è per uno dei motivi elencati qui di seguito.
Se gli errori non risultano in questo elenco, si veda [[Altri possibili errori di compilazione]].  
Se il codice non compila a causa di elementi inclusi da `ERP`, si può controllare se fa parte dell'elenco riportato in [[Elementi di ERP rinominati o eliminati]].
>:information_source: **Nota**: siccome è frequente che file inclusi non siano in realtà necessari, si può preventivamente verificare se eliminando la `#include` del file mancante la compilazione va a buon fine.

### Sintassi deprecata nel Visual Studio 2017	
Alcuni errori potrebbero essere collegati alla deprecazione della sintassi tra il Visual Studio 2010 e il Visual Studio 2017.	
Ad es. 
```
CClasse c = CClasse ();
```
*Soluzione*  

Fare riferimento a: [Porting Visual Studio 2017 C++ Issues in Microsoft Documentation](https://msdn.microsoft.com/en-us/library/dn986839.aspx)

### errore C2504: 'CBCGPxxxxx': base class undefined
I controlli BCGSoft sono le classi di base del TaskBuilder Studio. Devono essere inclusi in automatico dal file `stdafx.h` di TaskBuilder.  

*Soluzione*  

Aprire i files `stdafx.h` contenuti nei progetti dell’applicazione e sostituirne l'intero contenuto con questo:
````
#include <ERPPchStub\stdafx.h>
````
Verificare inoltre che le variabili di ambiente `$(TBOCDev)` `$(ERP)` e `$([propria applicazione])` siano aggiunte nelle opzioni di progetto alla voce “C++ | General | Additional Include Directories”.
>:information_source: **Nota**: `[propria applicazione]` corrisponde a quanto indicato nel file `.props`

### errore C2504: CTileGroup / CTileDialog / CTilePanel / CTileManager: base class undefined
Queste sono le nuove classi di UI usate dal codice di Mago.

*Soluzione*  

Aprire i files `stdafx.h` contenuti nei progetti dell’applicazione e sostituirne l'intero contenuto con questo:
````
#include <ERPPchStub\stdafx.h>
````
Verificare inoltre che le variabili di ambiente `$(TBOCDev)` `$(ERP)` e `$([propria applicazione])` siano aggiunte nelle opzioni di progetto alla voce “C++ | General | Additional Include Directories”.
>:information_source: **Nota**: `[propria applicazione]` corrisponde a quanto indicato nel file `.props`

### Files di include mancanti: [nome file].HRC
Questo errore è causato principalmente dalla migrazione dei file di TaskBuilder Studio e di ERP da `.hrc`  a `.hjson`.

*Soluzione*  

Cambiare l’estensione dei file mancanti da `.hrc` a `.hjson`. Fare attenzione al fatto che che i file di UI dei documenti di vendita e di acquisto di ERP sono stati divisi e rinominati.  
Si può controllare se quanto manca fa parte dell'elenco riportato in [[Elementi di ERP rinominati o eliminati]].

### Files di include mancanti: [nome file].H
In Task Builder i file `.h` **non** sono stati cambiati e non hanno cambiato di cartella.  
Questo errore dovrebbe essere collegato alle modifiche dei sorgenti di UI di ERP e ai nuovi oggetti ad essi collegati.

*Soluzione*  

Controllare i nomi dei sorgenti nelle cartelle dei moduli di ERP. Fare attenzione che i file di UI dei documenti di vendita e di acquisto di ERP sono stati divisi e rinominati. Alcune tabelle e classi di gestione del magazzino, inoltre, sono state modificate.  
Si può controllare se quanto manca fa parte dell'elenco riportato in [[Elementi di ERP rinominati o eliminati]].

### RC e oggetti IDB_ mancanti
TaskBuilder Studio e ERP non usano più i files `.RC`. Se il codice dell’applicazione riferisce bitmap, toolbar, icone, cursori, acceleratori o menu di TaskBuilder o ERP, questi oggetti non sono più disponibili.

*Soluzione*  

I riferimenti ai bitmap e alle immagini `IDB_xxx` sono stati modificati in chiamate ai metodi `TBIcon(name, imageType)` o `ERPIcon(name, imageType)`. Il parametro nome è il nome del file originario nelle cartelle e il tipo di immagine definisce le dimensioni tra 25px and 20px.  
Esempio della nuova sintassi di immagini di toolbar:
````
TBIcon(szIconSaveTemplate, TOOLBAR) 
ERPIcon(szIconMoney, MINI)
````
Per le immagini fare riferimento alle cartelle  `C:\Dev4\Standard\TaskBuilder\Framework\TbFrameworkImages\Files\Images` per quelle di TaskBuilder e `C:\Dev4\Standard\Applications\ERP\Core\Files\Images` per quelle di ERP.

### Errore C2065: ID/IDC : undeclared identifier
Gli IDs di TaskBuilder Studio **non** hanno cambiato nome. Questo errore probabilmente è collegato alle modifiche dei sorgenti di UI di ERP e ai nuovi oggetti ad essi collegati.

*Soluzione*  

Controllare i nomi degli identificatori (ID e IDC) nei sorgenti nelle cartelle di ERP. Fare attenzione che i file di UI dei documenti di vendita e di acquisto di ERP sono stati divisi e rinominati.  
Si può controllare se quanto manca fa parte dell'elenco riportato in [[Elementi di ERP rinominati o eliminati]]. 

### GetMasterFrame()->GetMasterToolbar() e CreateAuxToolBar()

Passando alla libreria di controlli _BCGSoft_, la barra degli strumenti ha perso la sua derivazione dalla classe CToolbar di MFC ed è diventata un controllo particolare chiamato `CBCGPTabbedToolbar` contenente tabs e `CBCGPToolbar` (toolbar a tab). La visualizzazione delle tab è comandata dal tasto Switch.  

TaskBuilder Studio crea in automatico una `CBCGPTabbedToolbar` e 3 toolbar in 3 tab: `Main` (la ex `PrimaryToolbar`), `Aux` e `Tools` (la ex `AuxToolbar`).
 
Se avete problemi di compilazione perché nel vostro codice usate la classe _CTaskBuilderToolBar_, vi suggeriamo di commentare i riferimenti a _m_pAuxToolBar_ e le istruzioni contenute in:

```
virtual BOOL CreateAuxToolBar();
```

Questo metodo viene al momento tenuto in vita per una questione di retro compatibilità. Per chi aveva già iniziato il processo di migrazione a Mago4, ha avuto modo di scoprire che questo metodo era stato sostituito dal seguente:

```
virtual BOOL OnCustomizeTabbedToolBar(CTBTabbedToolbar* pTabbedBar );
```

In questo caso la compilazione non vi segnalerà nessun errore. 

Tenete presente che in ogni caso queste istruzioni andranno tradotte in json. 

Per non perdere tempo a risolvere errori di compilazione su oggetti C++ che dovranno poi essere tradotti in json, vi consigliamo quindi di commentare il problema in modo da riprenderlo a tempo debito.

Vedremo più avanti come tradurre queste istruzioni in json, nello specifico quando arriverete alla pagina [Outline documento](https://github.com/Microarea/MigrazioneMago4/wiki/Outline-documento).

## Compilazione della solution
Al termine di queste operazioni dovrebbe essere possibile riuscire a compilare la solution dell’applicazione con successo.

Prima di proseguire suggeriamo di applicare subito alcune modifiche al proprio codice allo scopo di supportare alcune nuove funzionalità.

Proseguiamo quindi con [[Modifiche al codice sorgente]]. 

## Migrazione delle Solution da VS 2015 a VS 2017

In questo caso aprendo una solution 2015 da Visual Studio 2017, partirà uno strumento di migrazione automatica che proporrà di migrare tutti i progetti.  

[[screenshots/SolutionVS2015.png]]

In questo caso si sceglie di non effettuare l'Upgrade dei Platform ToolSet, una volta aperta la solution tutti i progetti devono essere modificati. Andiamo ora nel menu del tasto destro del mouse del primo progetto e selezioniamo la voce Proprietà, e nella sezione General mettiamo  come valore del Platform Toolset la dicitura: Visual Studio 2015 (v140).





