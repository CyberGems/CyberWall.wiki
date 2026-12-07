**English** · [Español](Notifications-es)

# Notifications

CyberWall provides GlassWire-style toast alerts and interactive popup prompts for network events.

---

## Toast Notifications

### Appearance
Toasts appear as compact notifications:
- App icon and name
- Connection direction (↑ Outbound / ↓ Inbound)
- Remote IP and port
- Country flag
- Timestamp

### Toast Types
| Type | Description |
|---|---|
| **First network activity** | New connection seen for an app |
| **App Info** | Application version changed |
| **Internet Event** | Connectivity lost/restored |
| **Protection Event** | Protection turned on/off |
| **Auto-Block** | Unanswered prompt timed out while auto-block is enabled in Settings |

### Notification Center
Open **Notifications** from the main window title bar (`Alt+N`) or tray menu to review alerts inside the integrated Notification Center tab:
- **Sort options**: Sort alerts by **Date**, **Type**, or **App**
- **Individual dismiss**: Hover over any notification card to reveal the close (`X`) button and remove/mark it read individually
- **Pending decisions**: Act directly on **Waiting for your decision** (`PendingDecision`) items created when prompts are dismissed or expire without auto-block (inline **Allow** and **Block** actions)

### Timed Alert Pauses
Need temporary quiet without changing notification preferences? Pause floating toast alerts from the system tray menu (**Pause floating alerts**):
- For 1 hour
- For 6 hours
- For 12 hours
- For 24 hours (marked Suggested)
- Until I turn them back on
- Resume immediately from the tray menu or the status banner inside Settings → Notifications

### Notification Settings
| Setting | Description |
|---|---|
| **Position** | Screen position for toasts and prompts |
| **Monitor** | Target monitor (default follows the cursor) |
| **App info alerts** | Version change notifications |
| **Internet alerts** | Connectivity notifications |
| **Protection alerts** | Protection on/off notifications |
| **Auto-block alerts** | Timeout notifications (active when auto-block is enabled in Settings) |

---

## Popup Prompts

### When Prompts Appear
In "Ask to Connect" mode, a prompt appears when an unknown app without a rule tries to connect.

### Prompt Content
Each prompt shows:
| Element | Description |
|---|---|
| **App icon** | Application icon |
| **App name** | Display name |
| **Executable path** | Full file path |
| **Remote address** | IP and port |
| **Protocol** | TCP or UDP |
| **Direction** | Inbound or outbound |
| **Country** | IP geolocation flag |

### Prompt Actions
| Action | Description |
|---|---|
| **Allow always** | Permit the app and save a persistent rule |
| **Allow once** | Permit temporarily (about 10 minutes) |
| **Block** | Block the app and save a persistent rule |
| **Dismiss** | Close without saving a rule (keeps the app blocked under default-deny, records a pending decision in Notification Center, and reprompts after a 60-second cooldown) |

### Auto-Block Timer
A countdown timer on the prompt shows:
- With **Auto-block unanswered prompts** off (default): time remaining before the prompt closes without saving a rule, keeping the app blocked under default-deny until its next connection attempt
- With **Auto-block unanswered prompts** enabled in Settings: time remaining before a persistent block rule is saved automatically
- Configurable timeout (30 seconds to 30 minutes; default: 5 minutes)

---

## Sound Notifications

### Prompt Sound
CyberWall plays a short chime when a prompt appears:
- Single alert sound for new prompts
- No separate sounds for block / allow events

### Custom Sounds
Use your own audio file instead of the built-in chime:
1. Go to Settings → sound options
2. Set a custom audio file (WAV, MP3)
3. Preview before applying

### Sound Settings
| Setting | Description |
|---|---|
| **Play sound on prompt** | Enable/disable alert sound |
| **Custom sound path** | Custom audio file |

---

## Notification Position

### Available Positions
Eight screen positions are available (corners, centers, and sides).
The default position is **Bottom-right**.

### Multi-Monitor
- Select a target monitor for notifications
- Default follows the active monitor under the cursor
- Independent of main window position
