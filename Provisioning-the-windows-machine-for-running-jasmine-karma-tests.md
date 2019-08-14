# Provisioning the windows machine for running jasmine/karma tests

When running these commands, ensure that you run powershell as an administrator user.

1. Disable windows defender:

    ```powershell
    Set-MpPreference -DisableRealtimeMonitoring $true
    ```

2. Install chocolatey

    ```powershell
    Set-ExecutionPolicy Bypass -Scope Process -Force
    iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
    ```

3. Restart your terminal to ensure chocolatey is on path

4. Run the following commands to install all dependencies

    ```powershell
    choco install conemu git firefox googlechrome adoptopenjdk vscode -y
    choco install nodejs-lts --version 8.16.0 -y
    choco install yarn -y
    ```

5. Restart your terminal to ensure all previous binaries are on path, then run:

    ```powershell
    # for native nodejs dependencies
    npm install --global --production windows-build-tools
    # setup correct file endings when checking out code
    git config --global core.autocrlf false
    ```

6. Run the following to configure IE Edge for use by selenium:

    ```powershell
    iex ((new-object net.webclient).DownloadString('https://gist.githubusercontent.com/ketan/7799069e3b2887f713f11830d1fff5f7/raw/selenium-ie.ps1'))
    ```

7. Set execution policy to allow executing all scripts:

    ```powershell
    Set-ExecutionPolicy Unrestricted -Force
    ```

8. Enable auto-logon on windows, so the currently logged in user automatically logs in on boot:

    ```powershell
    $RegPath = "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
    $DefaultUsername = "your username"
    $DefaultPassword = "your password"
    Set-ItemProperty $RegPath "AutoAdminLogon" -Value "1" -type String
    Set-ItemProperty $RegPath "DefaultUsername" -Value "$DefaultUsername" -type String
    Set-ItemProperty $RegPath "DefaultPassword" -Value "$DefaultPassword" -type String
    ```

9. Create a startup link for the gocd agent, so it can startup up on (auto) login:

    ```powershell
    $WshShell = New-Object -ComObject WScript.Shell
    $objShortCut = $WshShell.CreateShortcut($env:USERPROFILE + "\Start Menu\Programs\Startup" + "\go-agent.lnk")
    $objShortCut.TargetPath = "C:\go\bin\go-agent.bat"
    $objShortCut.Save()
    ```

10. Install and configure gocd agent

    ```powershell
    $progressPreference = 'silentlyContinue'    # Subsequent calls do not display progress bars
    $url = "https://download.gocd.org/binaries/19.7.0-9567/win/go-agent-19.7.0-9567-jre-64bit-setup.exe"
    Invoke-WebRequest -Uri $url -OutFile C:\go-agent-setup.exe
    C:\go-agent-setup.exe /S /START_AGENT=NO /SERVERURL=``https://build.gocd.org/go`` /D=C:\go
    ```

11. Change the running GoCD Agent Windows service to `Manual` so that it doesn't start upon a restart. Also, stop it if it is running.

12. Start Internet Explorer:

    ```
    iexplore.exe
    ```

    Once it starts it'll show a prompt saying something like "Use recommended security settings" that you'll need to accept manually.

13. Run the gocd agent:

    ```powershell
    C:\go\bin\go-agent.bat
    ```

14. Once the job runs, you might get a prompt from Windows Defender which you will need to accept manually.