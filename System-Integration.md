**English** · [Español](System-Integration-es)

# System Integration

CyberWall integrates deeply with Windows through system tray, Windows Service, and auto-start capabilities.

---

## System Tray

### Tray Icon
The system tray icon shows:
- Current firewall mode (color-coded)
- Network activity indicator
- Right-click context menu

### Icon States
| State | Appearance |
|---|---|
| **Active** | Cyan shield, filtering enabled |
| **Disabled** | Grey shield, filtering is off |
| **Enforced by the service** | Cyan shield, the tooltip names the Windows service |

The tooltip states whether the filtering is active, and closing the window to the tray shows a one-time notice explaining that the traffic keeps being filtered in the background.

### Context Menu
Right-click the tray icon for:
| Action | Description |
|---|---|
| **Protection switch** | Turn filtering on/off (shows current mode) |
| **Show / Hide CyberWall** | Toggle the main window visibility |
| **Notifications** | Open the integrated Notifications tab |
| **Settings** | Open the Settings tab |
| **Blocked log** | Open the Connections Log tab |
| **Statistics** | Open the Statistics tab |
| **Floating widget** | Show or hide the floating network traffic widget |
| **Pause floating alerts** | Temporarily silence toast alerts (15 minutes, 1 hour, or until restart) |
| **Help** | Wiki, FAQ, changelog, website, donate, about, check for updates |
| **More from CyberGems** | Browse other CyberGems desktop apps |
| **Exit** | Close CyberWall |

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
1. CyberWall checks GitHub Releases on startup
2. When an update is available, a toast appears
3. Download with progress indicator
4. The downloaded installer is verified against the published SHA256
5. The installer launches only when the checksum matches; otherwise it is discarded

### Update Settings
| Setting | Description |
|---|---|
| **Auto-check** | Check for updates on startup (on/off) |

### Manual Update
1. Tray menu → Help → **Check for Updates**, or title bar `•••` menu → **Check for updates...** (`Ctrl+Shift+U`)
2. Or: check the inline update bar inside the **About** tab (`F1`)
3. Or: download the latest installer from releases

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
