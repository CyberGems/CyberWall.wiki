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
| **Auto-Block** | Unanswered prompt timed out |

### Notification Settings
| Setting | Description |
|---|---|
| **Position** | Screen position for toasts and prompts |
| **Monitor** | Target monitor (default follows the cursor) |
| **App info alerts** | Version change notifications |
| **Internet alerts** | Connectivity notifications |
| **Protection alerts** | Protection on/off notifications |
| **Auto-block alerts** | Timeout notifications |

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
| **Dismiss** | Close without saving (temporary block) |

### Auto-Block Timer
A countdown timer shows:
- Time remaining before auto-block
- Visual progress indicator
- Configurable timeout (30s – 30min)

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
