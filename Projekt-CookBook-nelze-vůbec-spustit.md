## Jak se problém projevuje

### Možnost 1
Při pokusu o spuštění projektu se zobrazí chybová hláška "There were deployment errors. Continue?" 
![ICS-screenshot-01](https://user-images.githubusercontent.com/5084180/218165554-a0a9cd35-4739-490b-b0ff-e92c076db09d.png)
Po kliknutí na možnost "Yes" se zobrazí chybová hláška "The project needs to be deployed before we can debug. Please enable Deploy in the Configuration Manager."
![ICS-screenshot-02](https://user-images.githubusercontent.com/5084180/218166245-0271f0d8-16ea-480b-9e99-2000d8a10d7f.png)

### Možnost 2
Projekt po spuštění vyhodí chybovou hlášku "Cannot find an instance of the Microsoft.VisualStudio.Shell.Interop.IVsAppContainerProjectDeploy service."

## Co se pravděpodobně děje
Podle toho, co jsme zatím pozorovali je nejpravděpodobnější příčinou, že není nainstalován workload pro .NET MAUI

## Řešení
1. Spustit program Visual Studio Installer
1. Při instalaci Visual Studia kliknout na tlačítko "Modify"
1. Označit workload ".NET Multi-platform App UI development"
![image](https://user-images.githubusercontent.com/5084180/218167017-f32be9bc-fc17-4c65-9873-2a39745bc656.png)
1. Kliknout na tlačítko "Modify" vpravo dole
1. Po dokončení instalace znovu otevřít Visual Studio a načíst projekt CookBook
1. Projekt spustit
1. Měla by se zobrazit výzva "Enable developer mode for Windows"
![ICS-screenshot-03](https://user-images.githubusercontent.com/5084180/218167599-ccbd2923-61ee-4128-96b4-da070de3c07d.png)
1. Kliknout ve výzvě na odkaz "settings for developers" a v těchto nastaveních zapnout "Developer Mode"

Aplikace by se poté měla spustit.
Pokud následně vyhodí chybovou hlášku, která se týká připojení do databáze ("Issue resolution InvalidOperationException: An exception has been raised that is likely due to a transient failure.", nebo "Cannot open database "CookBook" requested by the login. The login failed.
Login failed for user '***'.") pokračujte ještě dle návodu zde.