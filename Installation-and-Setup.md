**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberWall, building from source, and running as a Windows Service.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~100 MB |
| **Runtime** | .NET 10 Desktop Runtime included |
| **Privileges** | Administrator (required for WFP filtering) |

## Installation Methods

### Installer (Recommended)
1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberWall/releases/latest)
2. Run the `.exe` installer (requires Administrator)
3. Pick the installer language on the first page (English, Spanish, German, French, Italian or Portuguese)
4. Follow the setup wizard
5. Choose shortcuts and auto-start options
6. Launch CyberWall

### Portable ZIP
1. Download the portable ZIP from releases
2. Extract to any folder
3. Run `CyberWall.exe` as Administrator

### What the Installer Does
- Installs the application
- Asks for the installer language on every run and applies it to the wizard only; CyberWall keeps its own language setting and follows the Windows display language on first run
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Adds the optional auto-start scheduled task when you select **Run CyberWall when Windows starts** (unchecked by default; updates preserve your previous choice)
- Adds Windows Firewall allow rules for CyberWall itself

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberWall installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

> The installer requires Administrator rights; the SmartScreen bypass steps are the same on the elevated prompt.

### Antivirus False Positives

Some engines flag the installer from time to time, most often Microsoft (`Trojan:Win32/Wacatac.B!ml`) and Kaspersky (`HEUR:Trojan.Win32.Sdum.gen`).

- Both are generic machine-learning and heuristic verdicts on unsigned, compressed installers, not evidence of malicious code.
- The application executable and the portable archive are not flagged.
- The file matches the SHA256 published in the release notes.

If the browser cancels the download:

1. Open Downloads with `Ctrl+J`.
2. In Edge, open the `…` menu next to the file, choose **Keep**, then **Show more → Keep anyway**. In Chrome, click the arrow next to the file and choose **Keep**.
3. If Windows Defender quarantines the file afterwards, open **Windows Security → Virus & threat protection → Protection history**, select the CyberWall entry, and choose **Allow on device**.

The portable archive from the same release is not affected and can be used instead. You can also report the false positive to Microsoft through the [submission form](https://www.microsoft.com/en-us/wdsi/filesubmission) or to Kaspersky through [OpenTIP](https://opentip.kaspersky.com/).

---

## First run

On the first launch, CyberWall opens a three-step welcome guide. The first step chooses the interface language, theme and accent tint. The second chooses the initial firewall mode and the tray or prompt-sound preferences. The final step summarizes the active mode and the global shortcut.

Every choice can be changed later in Settings. To reopen the guide, use **Settings → General & Appearance → Show welcome guide**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **.NET 10 SDK** | Latest |
| **Windows 10/11** | For WFP development |

### Build

```powershell
# Build the solution
dotnet build

# Run the tests
dotnet test

# Run with Administrator privileges (real filtering)
.\dev-admin.ps1

# Run standard dev session (simulated if non-elevated)
.\dev.ps1

# Run with separate Service process
.\dev.ps1 -WithService
```

### Publish

```powershell
# Publish self-contained for x64
dotnet publish src/CyberWall.UI/CyberWall.UI.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
dotnet publish src/CyberWall.Service/CyberWall.Service.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
```

---

## Windows Service

### Installing the Service
Run PowerShell as Administrator:
```powershell
.\installer\install.ps1
```

### Service Benefits
- Runs as SYSTEM account
- Applies the mode and the state saved in the settings
- No user interface required
- Survives user logoff

### Service Management
| Action | Command |
|---|---|
| **Start** | `net start CyberWall` |
| **Stop** | `net stop CyberWall` |
| **Uninstall** | `.\installer\install.ps1 -Uninstall` |

---

## Auto-Start

### Enable/Disable
- **Settings** → General → **Run at Startup**
- Or: Windows Settings → Apps → Startup → Toggle CyberWall

### Start Minimized
- **Settings** → General → **Start Minimized**
- App starts in system tray

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberWall → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- Auto-start entry
- The recovery watchdog task
- Every Windows Firewall rule that CyberWall owns
- The default-deny profile policy is restored to the Windows default

### What Is Kept
- Rules and settings (in `%ProgramData%\CyberWall`)
- Connection logs

> ⚠️ To remove all data, manually delete `%ProgramData%\CyberWall` after uninstalling.
