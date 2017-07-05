## Impostazioni di  installazione Visual Studio 2017 e Sorgenti
Come prerequisito ricordiamo di installare la versione piu' recente di Visual Studio, proponiamo di seguito i componenti che devono esser stati installati, la configurazione può esser verificata aprendo Vistual Studio Installer, Modify :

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

Seguire a questo punto le istruzioni indicate in questa pagina per Installare e configurare l'ambiente di sviluppo  TaskBuilder Studio [Installare e configurare l'ambiente di sviluppo TaskBuilder Studio.](http://www.microarea.it/MicroareaHelpCenter/RefGuide-Framework-InstallationGuide40.ashx)

Se compilando la solution ERP si presenta il seguente errore : 

```` 
C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\atlmfc\include\afxv_w32.h 
non riesce ad aprire il file incluso 
#include <winsdkver.h>
```` 


prima di compilare i sorgenti assicuratevi che in tutti progetti della solution di Mago sia presente 

[[screenshots/TargetPlatformVers.png]]

```` 
<WindowsTargetPlatformVersion>10.0.14393.0</WindowsTargetPlatformVersion>

```` 





