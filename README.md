# FixWindows10

![License](https://img.shields.io/github/license/svetlyobg/FixWindows10)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/FixWindows10)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/FixWindows10)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/FixWindows10)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/FixWindows10)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/FixWindows10)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от практически ръководства и решения за често срещани проблеми в Windows 10, Windows 11, Microsoft Outlook, Office 365, BIOS/UEFI и Veeam Endpoint Backup.

### Изисквания и предупреждения

- **Администраторски права:** Повечето решения изискват администраторски права (Registry Editor, Command Prompt, PowerShell, Services).
- **Резервно копие преди промени:** Преди да редактирате системния регистър (`regedit`), системни услуги или да изпълнявате команди за изтриване (`Remove-Item`), направете точка за възстановяване или резервно копие на съответния ключ в регистъра.
- **Проверете пътищата:** В примерите с `%username%`, `%localappdata%`, `<version>` или `<resource>` заменете плейсхолдърите с реалните стойности за вашата система.

### 1. Празен прозорец при търсене в Windows 10

![Празен прозорец при търсене в Windows 10](00.png)

Отворете `Win + R` → `regedit` и отидете на:

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Search
```

Задайте следните 32-битови DWORD стойности:

- `CortanaConsent` = `0` (`REG_DWORD`)
- `BingSearchEnabled` = `0` (`REG_DWORD`)

За да създадете `BingSearchEnabled`, щракнете с десен бутон върху `Search` → **New** → **DWORD (32-bit) Value**, именувайте го `BingSearchEnabled` и задайте стойност `0`.

### 2. Смяна на стандартния RDP порт

Отворете в `regedit`:

```text
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp\PortNumber
```

Изберете **Edit** → **Modify** → **Decimal**, въведете новия номер на порта → **OK** и рестартирайте компютъра.

### 3. System Restore, грешка 0x81000203

![Грешка 0x81000203 при System Restore](0x81000203.png)

#### Стъпка 1

1. Отворете **Start** → **Run**, въведете `regedit` и натиснете **OK**.
2. Намерете и изберете следния ключ в регистъра:
   ```text
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\EventSystem\{26c409cc-ae86-11d1-b616-00805fc79216}\Subscriptions
   ```
3. От менюто **Edit** изберете **Delete** и потвърдете с **Yes**.
4. Затворете Registry Editor.
5. Отворете **Start** → **Run**, въведете `services.msc` и натиснете **OK**.
6. Щракнете с десен бутон върху всяка от следните услуги и изберете **Restart**:
   - COM+ Event System
   - COM+ System Application
   - Microsoft Software Shadow Copy Provider
   - Volume Shadow Copy
7. Отворете Command Prompt като администратор (`cmd`).
8. Изпълнете:
   ```bat
   vssadmin list writers
   ```
9. Ако VSS writers се появят в списъка, затворете прозореца — останалите команди не са необходими.

Ако VSS writers все още не се показват, изпълнете следните команди една по една:

```bat
cd /d %windir%\system32
net stop vss
net stop swprv
regsvr32 ole32.dll
regsvr32 oleaut32.dll
regsvr32 /i eventcls.dll
regsvr32 vss_ps.dll
vssvc /register
regsvr32 /i swprv.dll
regsvr32 es.dll
regsvr32 stdprov.dll
regsvr32 vssui.dll
regsvr32 msxml.dll
regsvr32 msxml3.dll
regsvr32 msxml4.dll
```

> Забележка: Последната команда (`msxml4.dll`) може да не завърши успешно.

10. Изпълнете отново `vssadmin list writers`.
11. Потвърдете, че VSS writers вече са изброени (резултатът трябва да изглежда подобно на снимката):

![Успешен изход от vssadmin list writers](systemrestore.png)

Ако не можете да промените стойността на `volsnap` в следващата стъпка, сменете собственика (Owner) и правата (Permissions) на `Volume` и на всички подключове под `Volume` (напр. `{0695aa21-6522-11e6-b157-806e6f6e6963}#0000000000100000`).

#### Стъпка 2

12. Отворете в `regedit`:
    ```text
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\STORAGE\Volume
    ```
13. За всеки подключ под `Volume` проверете дали стойността `Service` е зададена на `volsnap`. Ако `Service` липсва:
    - Създайте нов **String Value** с име `Service`
    - Задайте му стойност `volsnap`

Рестартирайте компютъра — без рестарт проблемът остава.

Източник: https://malwaretips.com/threads/error-0x81000203.63564/page-7

### 4. Проблем със стартиране на услугата Veeam

![Грешка при услугата Veeam](VeeamServiceIssue.png)

Проблемът обикновено се дължи на размера на дисковия сектор (4KB). Вижте официалното ръководство на Microsoft:
https://learn.microsoft.com/en-us/troubleshoot/sql/admin/troubleshoot-os-4kb-disk-sector-size

### 5. Преместване на OST файлове (Вариант 1 — ForceOSTPath)

1. Натиснете `Win + R`, въведете `regedit` и натиснете **Enter**.
2. Отидете на:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook
   ```
3. Щракнете с десен бутон върху `Outlook` → **New** → **Expandable String Value**.
4. Именувайте стойността `ForceOSTPath` и натиснете **Enter**.
5. Щракнете с десен бутон върху `ForceOSTPath` → **Modify**.
6. Въведете новия път за съхранение на OST файла и натиснете **OK**.
7. Затворете Registry Editor.

### 6. Преместване на OST файлове (Вариант 2 — символни връзки / Junction Points)

1. Затворете Outlook.
2. Стандартното местоположение е:
   ```text
   %localappdata%\Microsoft\Outlook
   ```
   Преместете `.ost` или `.pst` файла от оригиналната папка в новото му местоположение.
3. Отворете Command Prompt или PowerShell като администратор.
4. Създайте символна връзка:

В Command Prompt (`mklink`):

```bat
mklink "C:\Users\%username%\AppData\Local\Microsoft\Outlook\datafile.ost" "D:\Documents\Outlook Files\datafile.ost"
```

В PowerShell:

```powershell
New-Item -ItemType SymbolicLink -Path "C:\Users\$env:USERNAME\AppData\Local\Microsoft\Outlook\outlookcom.ost" -Value "D:\Documents\Outlook Files\outlookcom.ost"
```

### 7. Outlook 365 търси имейли на сървъра по подразбиране

В `regedit` създайте следната стойност:

- **Ключ:** `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Options\Search`
- **Име:** `DisableServerAssistedSearch`
- **Тип:** `REG_DWORD`
- **Стойност:** `1`

### 8. Търсене в локалния `.ost` файл вместо в Exchange сървъра

Създайте 2 `REG_DWORD` стойности в:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Search
```

- `DisableServerAssistedSearch` = `1`
- `DisableServerAssistedSuggestions` = `1`

Рестартирайте Outlook.

### 9. Проблем с Out of Office в Outlook („Your Out of Office settings cannot be displayed...“)

1. Копирайте и преименувайте следната папка на `Outlook.old`:
   ```text
   %localappdata%\Microsoft\Outlook
   ```
2. Отворете Outlook и се уверете, че добавката (add-in) за Exchange е активирана.
3. При тест на връзката в Outlook запишете OOF адреса и го проверете.
4. Създайте следния ключ в регистъра:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook\Security
   ```
   - **Име:** `WinhttpAuth`
   - **Тип:** `REG_DWORD` (32-bit)
   - **Стойност:** `1` или `2`
5. Създайте следните `REG_DWORD` стойности под:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook\AutoDiscover
   ```
   - `PreferLocalXML` = `0`
   - `ExcludeHttpRedirect` = `0`
   - `ExcludeHttpsAutoDiscoverDomain` = `0`
   - `ExcludeHttpsRootDomain` = `1`
   - `ExcludeScpLookup` = `1`
   - `ExcludeSrvRecord` = `1`
   - `ExcludeLastKnownGoodURL` *(само за Outlook 2010 версия 14.0.7140.5001 и по-нови)*
   - `ExcludeExplicitO365Endpoint` *(само за Outlook 2016 версия 16.0.6741.2017 и по-нови)*

### 10. Показване на общия брой имейли във всички папки в Outlook

1. Натиснете `Alt + F11`, за да отворите Microsoft Visual Basic for Applications.
2. Изберете **Insert** → **Module** и поставете следния VBA код:

```vb
Sub ShowTotalInAllFolders()
    Dim oStore As Outlook.Store
    Dim oRoot As Outlook.Folder

    On Error Resume Next

    For Each oStore In Application.Session.Stores
        Set oRoot = oStore.GetRootFolder
        ShowTotalInFolders oRoot
    Next
End Sub

Private Sub ShowTotalInFolders(ByVal Root As Outlook.Folder)
    Dim oFolder As Outlook.Folder

    On Error Resume Next

    If Root.Folders.Count > 0 Then
        For Each oFolder In Root.Folders
            oFolder.ShowItemCount = olShowTotalItemCount
            ShowTotalInFolders oFolder
        Next
    End If
End Sub
```

### 11. Различен език / метод на въвеждане за всеки прозорец на приложение

1. **Настройки (Settings)**

   ![Настройки](00Settings.png)

2. **Час и език (Time & Language)**

   ![Час и език](01Time&Language.png)

3. **Език (Language)**

   ![Език](02Language.png)

4. **Сродни настройки: Правопис, въвеждане и настройки на клавиатурата (Spelling, typing, & keyboard settings)**

   ![Правопис, въвеждане и настройки на клавиатурата](03RelatedSettings-Spelling,typing,&keyboardsettings.png)

5. **Още настройки на клавиатурата: Разширени настройки на клавиатурата (Advanced keyboard settings)**

   ![Разширени настройки на клавиатурата](04Morekeyboardsettings-Advancedkeyboardsettings.png)

6. Включете **Нека използвам различен метод на въвеждане за всеки прозорец на приложение (Let me set a different input method for each app window)**

   ![Различен метод на въвеждане за всеки прозорец](05Letmesetadifferentinputmethodforeachappwindow.png)

Източник: https://superuser.com/questions/772698/how-to-set-a-different-input-method-for-each-app-window

### 12. BlueScreenView (преглед на BSOD дъмпове)

- Страница: https://www.nirsoft.net/utils/blue_screen_view.html
- Директно изтегляне: https://www.nirsoft.net/utils/bluescreenview.zip

### 13. „Something went wrong and your search couldn't be completed“ (Outlook 2020)

![Грешка при търсене в Outlook](00FixOutlokSearch2020.png)

Създайте 32-битов DWORD `DisableServerAssistedSearch` със стойност `1` в `regedit`:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Office\16.0\Outlook\Search
```

Ако проблемът продължава, добавете същата DWORD стойност и тук:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Search
```

### 14. Стартиране от CD, DVD и USB при включен UEFI Boot Mode (Windows 8 / 8.1 / 10)

1. Влезте в BIOS.
2. Изключете **Secure Boot**:

   ![Изключване на Secure Boot](01UEFIboot.jpg)

3. Изключете **Fast Boot** (ако е налично):

   ![Изключване на Fast Boot](03UEFIboot.jpg)

4. Превключете от **UEFI** към **Legacy Boot**:

   ![Превключване към Legacy Boot](00UEFIboot.jpg)

5. В менюто **Exit** изключете **OS Optimized Defaults** и потвърдете с **Yes**:

   ![Изключване на OS Optimized Defaults](02UEFIboot.jpg)

### 15. Office 365 не влиза в профила без `EnableADAL = 0`

Под `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Identity` създайте:
- `EnableADAL` (`REG_DWORD`) = `0`
- `DisableADALatopWAMOverride` (`REG_DWORD`) = `1`

Или изпълнете в Command Prompt:

```bat
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v EnableADAL /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v DisableADALatopWAMOverride /t REG_DWORD /d 1 /f
```

### 16. Активиране на Group Policy Editor (`gpedit.msc`) в Windows 10 Home

Запазете като `.bat` файл и стартирайте като администратор:

```bat
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt
for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
pause
```

### 17. Грешка „Multiple connections to a server or shared resource by the same user...“

Изчистете кешираната мрежова връзка и рестартирайте услугата Workstation:

```bat
net use \\<resource> /delete
```

```powershell
Get-Service workstation | Restart-Service -Force
```

### 18. Активиране на Hyper-V в Windows Home

Запазете като `.bat` файл и стартирайте като администратор:

```bat
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del hyper-v.txt
Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
pause
```

### 19. Решаване на MS Office / Teams TPM грешка (`C0090030`)

![MS Teams / Office TPM грешка](MSTeams-TPM.png)

```bat
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v EnableADAL /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v DisableADALatopWAMOverride /t REG_DWORD /d 1 /f
```

### 20. Проблеми, които блокират инсталирането или премахването на програми

Използвайте официалния инструмент на Microsoft:
[Microsoft Program Install and Uninstall Troubleshooter](https://download.microsoft.com/download/7/E/9/7E9188C0-2511-4B01-8B4E-0A641EC2F600/MicrosoftProgram_Install_and_Uninstall.meta.diagcab)

### 21. Изчистване на временни папки и проверка на ключовете `Run` / `RunOnce`

```powershell
$tempfolders = @( "C:\Windows\Temp", "C:\Windows\Prefetch", "C:\Users\$env:UserName\AppData\Local\Temp\" )
Get-ChildItem $tempfolders
Remove-Item $tempfolders -Force -Recurse

reg query "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce"
reg query "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SafeBoot"
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\AlternateShells\AvailableShells"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Logon"
```

### 22. Преименуване на папката на потребителския профил

Ключ в регистъра за пътя на потребителските профили (`ProfileImagePath`):

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList
```

### 23. Пропускане на екрана „Let's connect you to a network“ при инсталация на Windows 11

![Пропускане на мрежовата връзка при инсталация на Windows 11](Windows11NetworkSkip.png)

За да пропуснете екрана **Let's connect you to a network** по време на настройката на Windows 11, натиснете `Shift + F10` и прекратете процеса **Network Connection Flow** или създайте локален акаунт през Command Prompt. Можете също да изпълните:

```bat
OOBE\BYPASSNRO
```

### Лиценз

Този проект се разпространява под лиценза [MIT](LICENSE).

---

## English

A collection of practical troubleshooting guides and fixes for common issues in Windows 10, Windows 11, Microsoft Outlook, Office 365, BIOS/UEFI, and Veeam Endpoint Backup.

### Requirements & Warnings

- **Administrator privileges:** Most fixes require Administrator privileges (Registry Editor, Command Prompt, PowerShell, Services).
- **Back up before making changes:** Before modifying the Windows Registry (`regedit`), system services, or running recursive cleanup commands (`Remove-Item`), create a System Restore point or back up the target registry keys.
- **Verify paths:** Replace placeholders like `%username%`, `%localappdata%`, `<version>`, or `<resource>` with values appropriate for your environment.

### 1. Windows 10 Search Showing "Blank Box" Fix

![Windows 10 blank search box](00.png)

Press `Win + R` → `regedit` and navigate to:

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Search
```

Set the following 32-bit DWORD values:

- `CortanaConsent` = `0` (`REG_DWORD`)
- `BingSearchEnabled` = `0` (`REG_DWORD`)

To create `BingSearchEnabled`, right-click **Search**, select **New** → **DWORD (32-bit) Value**, name it `BingSearchEnabled`, and set its value to `0`.

### 2. Change Default RDP Port

Navigate to the following registry key in `regedit`:

```text
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp\PortNumber
```

Choose **Edit** → **Modify** → **Decimal**, type the new port number, click **OK**, and restart the computer.

### 3. System Restore, Error 0x81000203

![System Restore Error 0x81000203](0x81000203.png)

#### Step 1

1. Click **Start**, click **Run**, type `regedit`, and click **OK**.
2. Locate and select the following registry subkey:
   ```text
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\EventSystem\{26c409cc-ae86-11d1-b616-00805fc79216}\Subscriptions
   ```
3. On the **Edit** menu, click **Delete**, and click **Yes** to confirm.
4. Exit Registry Editor.
5. Click **Start**, click **Run**, type `services.msc`, and click **OK**.
6. Right-click each of the following services one at a time and click **Restart**:
   - COM+ Event System
   - COM+ System Application
   - Microsoft Software Shadow Copy Provider
   - Volume Shadow Copy
7. Open an elevated Command Prompt (`cmd`).
8. Run:
   ```bat
   vssadmin list writers
   ```
9. If the VSS writers are listed, close Command Prompt — you do not need to run the remaining commands.

If the VSS writers are still not listed, run the following commands one by one:

```bat
cd /d %windir%\system32
net stop vss
net stop swprv
regsvr32 ole32.dll
regsvr32 oleaut32.dll
regsvr32 /i eventcls.dll
regsvr32 vss_ps.dll
vssvc /register
regsvr32 /i swprv.dll
regsvr32 es.dll
regsvr32 stdprov.dll
regsvr32 vssui.dll
regsvr32 msxml.dll
regsvr32 msxml3.dll
regsvr32 msxml4.dll
```

> Note: The last command (`msxml4.dll`) may not run successfully.

10. Run `vssadmin list writers` again.
11. Confirm that the VSS writers are now listed (output should look similar to this):

![VSS writers listed successfully](systemrestore.png)

If you cannot change the value to `volsnap` in Step 2, take ownership and adjust permissions on `Volume` and all subkeys under `Volume` (for example, `{0695aa21-6522-11e6-b157-806e6f6e6963}#0000000000100000`).

#### Step 2

12. Navigate to:
    ```text
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\STORAGE\Volume
    ```
13. For each key under `Volume`, check the value `Service` and ensure it is set to `volsnap`. If `Service` does not exist:
    - Create a new **String Value** named `Service`
    - Set its value to `volsnap`

Reboot to apply the changes; without a reboot, the problem persists.

Source: https://malwaretips.com/threads/error-0x81000203.63564/page-7

### 4. Fix Veeam Service Issue

![Veeam Service Issue](VeeamServiceIssue.png)

Fix the disk sector storage size (4KB): https://learn.microsoft.com/en-us/troubleshoot/sql/admin/troubleshoot-os-4kb-disk-sector-size

### 5. Relocating OST Data Files (Method 1 — Force Path)

1. Press `Win + R`, type `regedit`, and press **Enter**.
2. Navigate to:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook
   ```
3. Right-click the `Outlook` subkey, select **New** → **Expandable String Value**.
4. Name it `ForceOSTPath` and press **Enter**.
5. Right-click `ForceOSTPath` and click **Modify**.
6. Enter the target OST folder path in the **Value data** box and click **OK**.
7. Exit Registry Editor.

### 6. Relocating OST Data Files (Method 2 — Symbolic Links or Junction Points)

1. Close Outlook.
2. The default location is:
   ```text
   %localappdata%\Microsoft\Outlook
   ```
   Move the `.ost` or `.pst` file from its original location to the new location.
3. Open Command Prompt or PowerShell as Administrator.
4. Create a symbolic link:

Using Command Prompt (`mklink`):

```bat
mklink "C:\Users\%username%\AppData\Local\Microsoft\Outlook\datafile.ost" "D:\Documents\Outlook Files\datafile.ost"
```

Using PowerShell:

```powershell
New-Item -ItemType SymbolicLink -Path "C:\Users\$env:USERNAME\AppData\Local\Microsoft\Outlook\outlookcom.ost" -Value "D:\Documents\Outlook Files\outlookcom.ost"
```

### 7. Outlook 365 Searches Emails on Server by Default

Create the following registry value:

- **Key:** `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Options\Search`
- **Name:** `DisableServerAssistedSearch`
- **Type:** `REG_DWORD`
- **Value:** `1`

### 8. Outlook Search `.ost` File Instead of Exchange Server

Create 2 `REG_DWORD` values under:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Search
```

- `DisableServerAssistedSearch` = `1`
- `DisableServerAssistedSuggestions` = `1`

Restart Outlook.

### 9. Fix Outlook Out of Office Reply ("Your Out of Office settings cannot be displayed...")

1. Copy and rename the following folder to `Outlook.old`:
   ```text
   %localappdata%\Microsoft\Outlook
   ```
2. Open Outlook and verify that the Exchange add-in is enabled.
3. Note the OOF reply URL when testing the Outlook connection and verify it opens.
4. Create the following registry value under:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook\Security
   ```
   - **Name:** `WinhttpAuth`
   - **Type:** `REG_DWORD` (32-bit)
   - **Value:** `1` or `2`
5. Create the following `REG_DWORD` values under:
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Office\<version>\Outlook\AutoDiscover
   ```
   - `PreferLocalXML` = `0`
   - `ExcludeHttpRedirect` = `0`
   - `ExcludeHttpsAutoDiscoverDomain` = `0`
   - `ExcludeHttpsRootDomain` = `1`
   - `ExcludeScpLookup` = `1`
   - `ExcludeSrvRecord` = `1`
   - `ExcludeLastKnownGoodURL` *(applies only to Outlook 2010 version 14.0.7140.5001 and later)*
   - `ExcludeExplicitO365Endpoint` *(applies only to Outlook 2016 version 16.0.6741.2017 and later)*

### 10. Show Total Number of Emails in All Folders in Outlook

1. Press `Alt + F11` to open Microsoft Visual Basic for Applications.
2. Click **Insert** → **Module**, and paste the VBA code below:

```vb
Sub ShowTotalInAllFolders()
    Dim oStore As Outlook.Store
    Dim oRoot As Outlook.Folder

    On Error Resume Next

    For Each oStore In Application.Session.Stores
        Set oRoot = oStore.GetRootFolder
        ShowTotalInFolders oRoot
    Next
End Sub

Private Sub ShowTotalInFolders(ByVal Root As Outlook.Folder)
    Dim oFolder As Outlook.Folder

    On Error Resume Next

    If Root.Folders.Count > 0 Then
        For Each oFolder In Root.Folders
            oFolder.ShowItemCount = olShowTotalItemCount
            ShowTotalInFolders oFolder
        Next
    End If
End Sub
```

### 11. How to Set a Different Input Method for Each App Window

1. **Settings**

   ![Settings](00Settings.png)

2. **Time & Language**

   ![Time & Language](01Time&Language.png)

3. **Language**

   ![Language](02Language.png)

4. **Related Settings: Spelling, typing, & keyboard settings**

   ![Related Settings: Spelling, typing, & keyboard settings](03RelatedSettings-Spelling,typing,&keyboardsettings.png)

5. **More keyboard settings: Advanced keyboard settings**

   ![More keyboard settings: Advanced keyboard settings](04Morekeyboardsettings-Advancedkeyboardsettings.png)

6. Check **Let me set a different input method for each app window**

   ![Let me set a different input method for each app window](05Letmesetadifferentinputmethodforeachappwindow.png)

Source: https://superuser.com/questions/772698/how-to-set-a-different-input-method-for-each-app-window

### 12. BlueScreenView

- Homepage: https://www.nirsoft.net/utils/blue_screen_view.html
- Download: https://www.nirsoft.net/utils/bluescreenview.zip

### 13. "Something Went Wrong and Your Search Couldn't Be Completed" (Outlook 2020)

![Outlook search error](00FixOutlokSearch2020.png)

Create the 32-bit DWORD `DisableServerAssistedSearch` with value `1` in `regedit`:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Office\16.0\Outlook\Search
```

If the issue persists, add the same DWORD under:

```text
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Search
```

### 14. How to Enable Boot from CD, DVD, and USB with UEFI Boot Mode Enabled (Windows 8, 8.1, and 10)

1. Boot into BIOS.
2. Disable **Secure Boot**:

   ![Disable Secure Boot](01UEFIboot.jpg)

3. Disable **Fast Boot** (if available):

   ![Disable Fast Boot](03UEFIboot.jpg)

4. Change **UEFI** to **Legacy Boot**:

   ![Legacy Boot](00UEFIboot.jpg)

5. Navigate to the **Exit** menu and select **Yes** to disable **OS Optimized Defaults**:

   ![OS Optimized Defaults](02UEFIboot.jpg)

### 15. Office 365 Won't Log In Without `EnableADAL = 0`

Under `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Identity`, create:
- `EnableADAL` (`REG_DWORD`) = `0`
- `DisableADALatopWAMOverride` (`REG_DWORD`) = `1`

Or run in Command Prompt:

```bat
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v EnableADAL /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v DisableADALatopWAMOverride /t REG_DWORD /d 1 /f
```

### 16. Enable GPedit in Windows 10 Home

Save as a `.bat` file and run as Administrator:

```bat
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt
for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
pause
```

### 17. Multiple Connections to a Server or Shared Resource by the Same User Are Not Allowed

Delete the cached connection and restart the Workstation service:

```bat
net use \\<resource> /delete
```

```powershell
Get-Service workstation | Restart-Service -Force
```

### 18. Enable Hyper-V in Windows Home

Save as a `.bat` file and run as Administrator:

```bat
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del hyper-v.txt
Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
pause
```

### 19. Resolve MS Office / Teams TPM Error (`C0090030`)

![MS Office TPM error](MSTeams-TPM.png)

```bat
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v EnableADAL /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Office\16.0\Common\Identity" /v DisableADALatopWAMOverride /t REG_DWORD /d 1 /f
```

### 20. Fix Problems That Block Programs from Being Installed or Removed

Use the official [Microsoft Program Install and Uninstall Troubleshooter](https://download.microsoft.com/download/7/E/9/7E9188C0-2511-4B01-8B4E-0A641EC2F600/MicrosoftProgram_Install_and_Uninstall.meta.diagcab).

### 21. Empty Temp Folders and Check `Run` and `RunOnce` Registry Keys

```powershell
$tempfolders = @( "C:\Windows\Temp", "C:\Windows\Prefetch", "C:\Users\$env:UserName\AppData\Local\Temp\" )
Get-ChildItem $tempfolders
Remove-Item $tempfolders -Force -Recurse

reg query "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce"
reg query "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SafeBoot"
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\AlternateShells\AvailableShells"
reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Logon"
```

### 22. Rename the User Profile Folder

Registry key controlling user profile paths (`ProfileImagePath`):

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList
```

### 23. Skip "Let's Connect You to a Network" in Windows 11 Setup

![Bypass network connection requirements](Windows11NetworkSkip.png)

To skip the **Let's connect you to a network** screen during Windows 11 Setup, press `Shift + F10` and terminate the **Network Connection Flow** process, or create a local user account via Command Prompt. You can also run:

```bat
OOBE\BYPASSNRO
```

### License

This project is licensed under the [MIT License](LICENSE).
