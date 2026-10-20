# Installation & Setup

This guide covers installing CyberWall, building from source, and running as a Windows Service.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Privileges** | Administrator (required for WFP) |
| **Runtime** | .NET 10 (included in installer) |
| **Disk space** | ~100 MB |

---

## Installation Methods

### Installer (Recommended)
1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberWall/releases/latest)
2. Run the `.exe` installer (requires Administrator)
3. Follow the setup wizard
4. Choose shortcuts and auto-start options
5. Launch CyberWall

### Portable ZIP
1. Download the portable ZIP from releases
2. Extract to any folder
3. Run `CyberWall.exe` as Administrator

### What the Installer Does
- Installs the application
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Adds auto-start entry via Task Scheduler (optional)
- Adds Windows Firewall allow rules for CyberWall itself

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberWall installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

> The installer requires Administrator rights; the SmartScreen bypass steps are the same on the elevated prompt.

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
