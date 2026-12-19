**English** · [Español](System-Integration-es)

# System Integration

CyberWall integrates deeply with Windows through system tray, Windows Service, and auto-start capabilities.

---

## System Tray

See [System Tray](System-Tray) for the icon states, every menu entry and the alert pause options.

---

## Windows Service

### Service Mode
CyberWall can run as a Windows Service:
- Runs as SYSTEM account
- No user interface
- Applies the mode and the state saved in the settings
- Survives user logoff

### Service Installation
Install the service via PowerShell (admin):
```powershell
.\installer\install.ps1
```

### Service Benefits
| Benefit | Description |
|---|---|
| **Always on** | Filtering even when UI is closed |
| **SYSTEM privileges** | Full network access control |
| **No UAC prompts** | Installed once, runs always |
| **Boot protection** | Active from system startup |

### Service + UI
Only one host owns the firewall engine at a time:
- While the desktop window is open, it owns the engine and shows the prompts
- The service steps aside and resumes the filtering when the window is closed
- Both read the same rules file, so the decisions taken in the window are applied by the service

The window shows a notice when the service is the one enforcing the protection, and the switch is disabled until the service is stopped.

---

## Auto-Start

### Launch with Windows
CyberWall can start automatically:
- Fresh installer runs leave auto-start off unless you select **Run CyberWall when Windows starts**; updates preserve your choice, and Settings mirrors the actual Windows registration
- **Settings** → General → **Run at Startup**
- Or: Windows Settings → Apps → Startup

### Start Minimized
Option to start hidden:
- App runs in system tray
- No main window on startup
- Access via tray icon

### Minimize to Tray
Close button behavior:
- **Minimize to tray** — Close sends to tray
- **Exit** — Fully closes the app

---

## Auto-Update

### How It Works

The floating update notice keeps a preview of the release notes visible at each step.

1. Choose **View on GitHub**, **Skip version**, **Later**, or **Update now**. Skipping hides automatic reminders for that version. You can still find it by checking manually.
2. After you choose **Update now**, the notice shows download progress. You can move the download to the background or cancel it. CyberWall verifies the package against the published SHA-256 checksum.
3. Once the package has been verified, choose **Later** or **Restart to update**. If CyberWall offers a ZIP package, choose **Open download folder** to install it manually.

### Update Settings

| Setting | Description |
|---|---|
| **Settings → Update notifications** | Checks GitHub Releases at startup. Downloads start when you choose **Update now**. |

### Manual Update

- Use the tray menu → **Help → Check for updates**, the title bar `•••` menu, or `Alt+U`.
- Open **About** (`F1`) and choose **Check Now** to see the result. When a release is available, its floating notice opens.
- Reopen the notice from the title bar’s **Update** button or **View update** in the Notification Center.

---

## Multi-Monitor Support

### Display Awareness
CyberWall adapts to multi-monitor setups:
- Main window appears on active monitor
- Notifications on selected monitor
- Prompts appear on cursor monitor

### Monitor Settings
| Setting | Description |
|---|---|
| **Notification monitor** | Which monitor shows toasts |
| **Window position** | Remember position per monitor |

---

## Data Storage

### File Locations
| File | Path |
|---|---|
| **Rules** | `%ProgramData%\CyberWall\rules.json` |
| **Settings** | `%ProgramData%\CyberWall\settings.json` |
| **Connection log** | `%ProgramData%\CyberWall\blocked.log` |
| **Notifications** | `%ProgramData%\CyberWall\notifications.json` |
| **GeoIP database** | `%ProgramData%\CyberWall\geo\` |

### Data Portability
All data is in standard formats:
- JSON for rules and settings
- Plain text for logs
- Easy to backup and transfer

The recovery watchdog keeps two extra files in the same folder: `recovery.ps1`, the script the scheduled task runs, and `engine-heartbeat.txt`, the proof that an engine is alive. Both are regenerated automatically and can be deleted safely.
