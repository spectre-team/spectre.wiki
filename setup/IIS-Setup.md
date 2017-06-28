# System features

Open *Progams and features* (Control Panel > Programs > Programs and Features),
click on *Turn Windows features on or off*.

Make sure that marked in red are selected:

![Windows Features](./setup/features.png)

When all are selected, a reboot may be required.

# Build project

Open `.\src\Spectre.sln` in Visual Studio and build it.

# Configuration of project API root

## Easy version

1. Navigate to `.\scripts` directory (in the root of the repository).
2. Right-click `BindPageToIisAndCreateDataDir.ps1` and select *Run in PowerShell*
3. Check if green messages confirming that API exists and responds are shown.

## Manual version

### Internet Information Services (IIS) Manager

1. Open *Internet Information Services (IIS) Manager*
2. Go to *Application Pools* for your machine.
3. *Add Application Pool*:
 * *Name* = **Spectre**
 * *.NET CLR Version* = **.NET CLR Version v4.X**
 * *Managed pipeline mode* = **Integrated**
4. Go to *Sites*
5. If does not exist, add *Default Web Site*
6. Go to *Default Web Site*
7. *Add Application*:
 * *Alias* = **spectre_api**
 * *Physical path* = **REPOSITORY_ROOT\\src\\Spectre**
 * *Application Pool* = **Spectre**
8. Right-click *spectre_api* > *Edit permissions*
9. Navigate to *Security* tab
10. *Edit*
11. *Add* > **IIS_IUSRS** > *OK*
12. *Add* > **IUSR** > *OK*
13. For both new users select:
 * *Read & execute*
 * *List folder contents*
 * *Read*
14. *OK* > *OK*
8. Exit

### Required test files

1. Copy *REPOSITORY_ROOT\\test_files* content into *C:\\spectre_data*
2. Right-click *C:\\spectre_data*
3. *Properties* > *Security*
4. Add permissions for two users as above

### Test if API is available

1. Navigate [this link](http://localhost/spectre_api/api/preparations/1?spectrumId=1)
