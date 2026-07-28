# Windows CLI Navigation

A categorized reference of native Windows command-line tools (Command Prompt and PowerShell) that let you operate a Windows PC end-to-end — the way you would with a mouse and GUI, but entirely from the terminal.

## Why this exists

Most people only ever learn a handful of CLI commands. This repo organizes the commands you actually need into five practical categories so you can:

- Manage **user accounts and access**
- Navigate and manage **files and folders**
- Configure and troubleshoot **networking**
- Audit and harden **security**
- Run **health checks and scans** on the system

Every command works out of the box on a standard Windows 10/11 install — no third-party tools required.

## Files in this repo

| File | Purpose |
|---|---|
| `windows-cli-navigation.md` | Full command reference, grouped into 5 categories, formatted as Markdown tables |
| `windows-cli-navigation.txt` | Same content in plain-text format, for offline/printer-friendly use or terminals that don't render Markdown |
| `README.md` | This file |

## Categories covered

1. **User Access** — accounts, groups, permissions, sessions, logon policy
2. **Files** — navigation, search, copy/move/delete, permissions, disk usage
3. **Networking** — IP config, connectivity testing, Wi-Fi, routing, shares
4. **Security** — firewall, encryption, BitLocker, Defender, event logs, services
5. **Checks and Scans** — system integrity (SFC/DISM), disk checks, process/resource monitoring, driver and update checks

## How to use this

1. Open Command Prompt (`cmd`) or PowerShell (`powershell`).
2. Find the task you want to do in the relevant category table.
3. Copy the command, replacing any `<placeholder>` with your actual value (e.g. `<username>`, `<path>`).
4. Commands marked **(Admin)** require an elevated terminal — right-click the Start menu icon and choose "Terminal (Admin)" or "Windows PowerShell (Admin)."

## Quick start examples

```
# See who you're logged in as and what privileges you have
whoami /all

# Check your network configuration
ipconfig /all

# See what's running right now
tasklist

# Run a full system file integrity check
sfc /scannow

# Check Windows Defender status
Get-MpComputerStatus
```

## Contributing

Found a useful command that's missing, or a better PowerShell equivalent for a legacy `cmd` command? Open an issue or submit a pull request with:
- The task it accomplishes
- The exact command
- Which shell it runs in (`cmd` or `ps`)
- Whether it requires Admin rights

## Disclaimer

Some commands (especially in the Security and Checks categories) can change system state — disable services, modify firewall rules, alter permissions, or trigger full scans. Read what a command does before running it, especially with elevated (Admin) privileges, and test in a non-production environment first if you're unsure.

## License

Free to use, copy, and adapt for personal, educational, or classroom use.
