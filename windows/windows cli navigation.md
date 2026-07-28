# Windows CLI Navigation Guide
### Navigate and manage a Windows computer entirely from the command line — no mouse required

This guide groups Windows CLI commands (Command Prompt `cmd` and PowerShell `ps`) into five practical categories so you can operate a Windows machine the way you would with a GUI, but from the terminal.

> **Legend**
> - `cmd` — run in Command Prompt
> - `ps` — run in PowerShell
> - Commands marked **(Admin)** require "Run as Administrator"

---

## 1. User Access — Accounts, Logins, Permissions

| Task | Command | Shell |
|---|---|---|
| List all local user accounts | `net user` | cmd |
| Show details of one user | `net user <username>` | cmd |
| Create a new local user | `net user <username> <password> /add` | cmd (Admin) |
| Delete a user | `net user <username> /delete` | cmd (Admin) |
| Change a user's password | `net user <username> <newpassword>` | cmd (Admin) |
| Disable/enable an account | `net user <username> /active:no` / `/active:yes` | cmd (Admin) |
| List all local groups | `net localgroup` | cmd |
| Show members of Administrators group | `net localgroup administrators` | cmd |
| Add user to a group | `net localgroup administrators <username> /add` | cmd (Admin) |
| Remove user from a group | `net localgroup administrators <username> /delete` | cmd (Admin) |
| Show currently logged-in user | `whoami` | cmd/ps |
| Show current user's group memberships & privileges | `whoami /all` | cmd/ps |
| Show who is logged on (sessions) | `query user` | cmd |
| Log off a specific session | `logoff <session_id>` | cmd (Admin) |
| Lock the workstation | `rundll32.exe user32.dll,LockWorkStation` | cmd/ps |
| Switch user / show logon sessions | `query session` | cmd |
| List all users (PowerShell, richer detail) | `Get-LocalUser` | ps |
| List all local groups (PowerShell) | `Get-LocalGroup` | ps |
| Get group membership (PowerShell) | `Get-LocalGroupMember -Group "Administrators"` | ps |
| Force a password change at next logon | `net user <username> /logonpasswordchg:yes` | cmd (Admin) |
| Set account expiration | `net user <username> /expires:MM/DD/YYYY` | cmd (Admin) |
| Show password/account policy | `net accounts` | cmd |

---

## 2. Files — Navigation, Search, Management

### Navigation
| Task | Command | Shell |
|---|---|---|
| Show current directory | `cd` or `chdir` | cmd |
| Change directory | `cd <path>` | cmd/ps |
| Go up one level | `cd ..` | cmd/ps |
| Go to root of current drive | `cd \` | cmd |
| Change drive | `<Letter>:` (e.g. `D:`) | cmd |
| List directory contents | `dir` | cmd |
| List contents (PowerShell, more detail) | `Get-ChildItem` (alias `ls`, `gci`) | ps |
| List including hidden files | `dir /a` | cmd |
| List recursively | `dir /s` | cmd |
| Tree view of folder structure | `tree /f` | cmd |

### File & Folder Operations
| Task | Command | Shell |
|---|---|---|
| Create a folder | `mkdir <foldername>` | cmd/ps |
| Remove empty folder | `rmdir <foldername>` | cmd/ps |
| Remove folder + contents | `rmdir /s /q <foldername>` | cmd |
| Remove folder + contents (PowerShell) | `Remove-Item <folder> -Recurse -Force` | ps |
| Create an empty file | `type nul > <filename>` | cmd |
| Copy a file | `copy <source> <destination>` | cmd |
| Copy a folder (with subfolders) | `xcopy <source> <destination> /e /i /h` | cmd |
| Robust folder mirror/copy (preferred for large jobs) | `robocopy <source> <destination> /E` | cmd |
| Move a file/folder | `move <source> <destination>` | cmd |
| Rename a file/folder | `ren <oldname> <newname>` | cmd |
| Delete a file | `del <filename>` | cmd |
| Delete file silently, no confirmation | `del /f /q <filename>` | cmd |
| View file contents | `type <filename>` | cmd |
| View file contents page-by-page | `more <filename>` | cmd |
| Search for text inside files | `findstr "text" <filename>` | cmd |
| Search for text recursively in a folder | `findstr /s /i "text" *.*` | cmd |
| Find files by name | `dir /s /b <filename>` | cmd |
| Find files by name (PowerShell) | `Get-ChildItem -Recurse -Filter "<name>*"` | ps |
| Compare two files | `fc <file1> <file2>` | cmd |
| Show file attributes | `attrib <filename>` | cmd |
| Set a file to read-only | `attrib +r <filename>` | cmd |
| Remove read-only attribute | `attrib -r <filename>` | cmd |
| Hide a file | `attrib +h <filename>` | cmd |
| Show disk usage of a folder | `dir /s` (see summary at end) | cmd |
| Check free/used disk space | `wmic logicaldisk get size,freespace,caption` | cmd |
| Check disk space (PowerShell) | `Get-PSDrive` | ps |
| Open File Explorer at current location | `explorer .` | cmd/ps |
| Print working path to a text file | `cd > path.txt` | cmd |

---

## 3. Networking — Connectivity, Configuration, Diagnostics

| Task | Command | Shell |
|---|---|---|
| Show IP configuration | `ipconfig` | cmd |
| Show full IP/DNS/adapter details | `ipconfig /all` | cmd |
| Release current IP lease | `ipconfig /release` | cmd (Admin) |
| Renew IP lease (DHCP) | `ipconfig /renew` | cmd (Admin) |
| Flush DNS cache | `ipconfig /flushdns` | cmd (Admin) |
| Display DNS resolver cache | `ipconfig /displaydns` | cmd |
| Test connectivity to a host | `ping <host or IP>` | cmd |
| Continuous ping | `ping -t <host>` | cmd |
| Trace the route to a host | `tracert <host>` | cmd |
| Trace route (PowerShell, more detail) | `Test-NetConnection <host> -TraceRoute` | ps |
| Test if a specific port is open | `Test-NetConnection <host> -Port <port>` | ps |
| Show all active connections + ports | `netstat -ano` | cmd |
| Show active connections with process name | `netstat -anob` | cmd (Admin) |
| Show routing table | `route print` | cmd |
| Add a static route | `route add <dest> mask <mask> <gateway>` | cmd (Admin) |
| Show/manage Wi-Fi profiles | `netsh wlan show profiles` | cmd |
| Show saved Wi-Fi password | `netsh wlan show profile name="<SSID>" key=clear` | cmd (Admin) |
| List available Wi-Fi networks | `netsh wlan show networks` | cmd |
| Connect to a Wi-Fi network | `netsh wlan connect name="<profile>"` | cmd |
| Disconnect Wi-Fi | `netsh wlan disconnect` | cmd |
| Show network adapters | `Get-NetAdapter` | ps |
| Enable/disable a network adapter | `Disable-NetAdapter -Name "<name>"` / `Enable-NetAdapter` | ps (Admin) |
| Resolve a domain name (DNS lookup) | `nslookup <domain>` | cmd |
| Show ARP cache (MAC-to-IP mappings) | `arp -a` | cmd |
| Show hostname of this machine | `hostname` | cmd |
| Test file sharing / remote connectivity | `net view \\<computername>` | cmd |
| Map a network drive | `net use Z: \\<server>\<share>` | cmd |
| Disconnect a mapped drive | `net use Z: /delete` | cmd |
| Show current network shares on this PC | `net share` | cmd |
| Reset TCP/IP stack | `netsh int ip reset` | cmd (Admin) |
| Reset Winsock catalog | `netsh winsock reset` | cmd (Admin) |
| Show firewall status | `netsh advfirewall show allprofiles` | cmd (Admin) |

---

## 4. Security — Firewall, Permissions, Encryption, Policies

| Task | Command | Shell |
|---|---|---|
| Check firewall status (all profiles) | `netsh advfirewall show currentprofile` | cmd (Admin) |
| Turn firewall on | `netsh advfirewall set allprofiles state on` | cmd (Admin) |
| Turn firewall off | `netsh advfirewall set allprofiles state off` | cmd (Admin) |
| List firewall rules | `netsh advfirewall firewall show rule name=all` | cmd (Admin) |
| Add an inbound firewall rule | `netsh advfirewall firewall add rule name="<rule>" dir=in action=allow protocol=TCP localport=<port>` | cmd (Admin) |
| Delete a firewall rule | `netsh advfirewall firewall delete rule name="<rule>"` | cmd (Admin) |
| View file/folder permissions | `icacls <path>` | cmd |
| Grant permission to a user | `icacls <path> /grant <user>:(F)` | cmd (Admin) |
| Remove permission from a user | `icacls <path> /remove <user>` | cmd (Admin) |
| Take ownership of a file/folder | `takeown /f <path>` | cmd (Admin) |
| Encrypt a file (EFS) | `cipher /e <file>` | cmd |
| Decrypt a file (EFS) | `cipher /d <file>` | cmd |
| Securely wipe free space | `cipher /w:<path>` | cmd (Admin) |
| Check BitLocker status | `manage-bde -status` | cmd (Admin) |
| Enable BitLocker on a drive | `manage-bde -on <drive>:` | cmd (Admin) |
| Check local security policy | `secpol.msc` (opens GUI console; use `Get-*` cmdlets below for pure CLI) | cmd |
| Export local security policy to file | `secedit /export /cfg <file>.cfg` | cmd (Admin) |
| Show password policy | `net accounts` | cmd |
| List installed security updates | `wmic qfe list brief` | cmd |
| List installed updates (PowerShell) | `Get-HotFix` | ps |
| Check Windows Defender status | `Get-MpComputerStatus` | ps |
| Run a Windows Defender quick scan | `Start-MpScan -ScanType QuickScan` | ps (Admin) |
| Run a Windows Defender full scan | `Start-MpScan -ScanType FullScan` | ps (Admin) |
| Update Defender signatures | `Update-MpSignature` | ps (Admin) |
| Show current UAC level | `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v ConsentPromptBehaviorAdmin` | cmd |
| View event log (Security) | `wevtutil qe Security /c:10 /rd:true /f:text` | cmd (Admin) |
| View event log (System) | `wevtutil qe System /c:10 /rd:true /f:text` | cmd (Admin) |
| Check for signs of unauthorized scheduled tasks | `schtasks /query /fo LIST /v` | cmd |
| List services and their status | `sc query` | cmd |
| Stop a service | `sc stop <servicename>` | cmd (Admin) |
| Start a service | `sc start <servicename>` | cmd (Admin) |
| Disable a service from auto-start | `sc config <servicename> start= disabled` | cmd (Admin) |

---

## 5. Checks and Scans — System Health, Integrity, Diagnostics

| Task | Command | Shell |
|---|---|---|
| Check system file integrity | `sfc /scannow` | cmd (Admin) |
| Repair Windows image | `DISM /Online /Cleanup-Image /RestoreHealth` | cmd (Admin) |
| Check image health only | `DISM /Online /Cleanup-Image /CheckHealth` | cmd (Admin) |
| Check disk for errors (scheduled at next boot) | `chkdsk C: /f /r` | cmd (Admin) |
| Check disk without repair | `chkdsk C:` | cmd |
| View system information summary | `systeminfo` | cmd |
| View system info (PowerShell, structured) | `Get-ComputerInfo` | ps |
| List all running processes | `tasklist` | cmd |
| List running processes (detailed) | `Get-Process` | ps |
| Kill a process by name | `taskkill /im <process.exe> /f` | cmd |
| Kill a process by PID | `taskkill /pid <PID> /f` | cmd |
| Check CPU/memory usage snapshot | `typeperf "\Processor(_Total)\% Processor Time" -sc 1` | cmd |
| Live resource monitor (like Task Manager) | `Get-Process | Sort-Object CPU -Descending | Select -First 10` | ps |
| Check battery report (laptops) | `powercfg /batteryreport` | cmd |
| Check system uptime | `net statistics workstation` | cmd |
| Check uptime (PowerShell) | `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` | ps |
| Check installed programs | `wmic product get name,version` | cmd |
| Check installed programs (PowerShell, faster) | `Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* | Select DisplayName,DisplayVersion` | ps |
| Check startup programs | `wmic startup get caption,command` | cmd |
| Check startup programs (PowerShell) | `Get-CimInstance Win32_StartupCommand` | ps |
| Check driver list | `driverquery` | cmd |
| Verify a specific driver's signature | `driverquery /si` | cmd |
| Check Windows Update history | `Get-WmiObject -Class Win32_QuickFixEngineering \| Sort-Object -Property InstalledOn` | ps |
| Check for pending Windows Updates | `UsoClient StartScan` | cmd (Admin) |
| Test memory (schedules Windows Memory Diagnostic) | `mdsched.exe` | cmd |
| Generate a full system diagnostics report | `perfmon /report` | cmd (Admin) |
| Check network speed / bandwidth stats | `Get-NetAdapterStatistics` | ps |
| Check hard drive health (SMART status) | `wmic diskdrive get status,model` | cmd |
| Check for malware persistence in Run keys | `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | cmd |
| Check scheduled tasks for anomalies | `schtasks /query /fo table` | cmd |
| Export full diagnostic log bundle | `msinfo32 /report <file>.txt` | cmd |

---

## Quick Reference — "Like a GUI, but CLI"

| If you'd normally... | Use this instead |
|---|---|
| Open File Explorer | `explorer .` or `Get-ChildItem` |
| Open Task Manager | `tasklist` / `Get-Process` |
| Open Control Panel > Users | `net user` / `Get-LocalUser` |
| Open Network & Sharing Center | `ipconfig /all` / `Get-NetAdapter` |
| Open Windows Defender | `Get-MpComputerStatus` |
| Open Disk Management | `wmic logicaldisk get size,freespace,caption` |
| Open Services (services.msc) | `sc query` |
| Open Event Viewer | `wevtutil qe System /c:10 /f:text` |
| Open System Properties | `systeminfo` |
| Open Windows Update | `UsoClient StartScan` |

---

## Notes
- Run Command Prompt or PowerShell **as Administrator** for any command marked **(Admin)** — right-click the icon and choose "Run as administrator."
- PowerShell cmdlets (`Verb-Noun` style) generally return structured objects, which is why they're preferred for anything you plan to filter, sort, or export (e.g. `| Export-Csv`).
- Combine commands into `.bat` (cmd) or `.ps1` (PowerShell) scripts to automate repeated checks — see `README.md` for a suggested workflow.
