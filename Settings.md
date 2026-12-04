**English** · [Español](Settings-es)

# Settings

CyberWall's preferences live in the **Settings** tab of the main window, grouped into four blocks: **General & Appearance**, **Location & Alerts**, **System**, and **Backups**. Changes apply and save immediately.

Firewall modes (**Ask**, **Block all**, **Killswitch**) are switched from the main window toolbar, not from Settings.

---

## General & Appearance

| Setting | Description |
|---|---|
| **Interface Language** | English, Español, Deutsch, Français, Italiano or Português (Brasil), applied to windows, notifications, menus and metrics without restarting; first run follows the Windows display language |
| **Application Theme** | **CyberWall** (default), **Gray** or **Light** theme cards; applied instantly without restarting |

---

## Location & Alerts

| Setting | Description |
|---|---|
| **Notification position** | Eight positions: four corners, top/bottom center, and the left and right edges. Bottom right by default |
| **Notification monitor** | The active monitor under the cursor (default) or a specific display |
| **Preview** | Sends a test notification to check placement and appearance |
| **Play sound on network prompts** | Plays a soft tone when an application asks for network access; on by default |
| **Custom sound** | **Browse…** picks an audio file and **Reset** returns to the default sound |
| **App updates and changes** | Toast when an application changes version or is rebuilt on disk; on by default |
| **Internet disconnects and restores** | Toast when connectivity drops or returns; on by default |
| **Protection state changes** | Toast when protection is turned on or off; on by default |
| **Automatic block timeout** | Toast when an unanswered connection is auto-blocked; on by default and only relevant while auto-block is enabled |
| **Network adapter** | Automatic primary-adapter detection or a pinned adapter for the live graphs and telemetry |

Interactive permission prompts are always shown and are never paused; the category switches only control the regular floating toasts, which are also listed in the Notifications panel.

---

## System

| Setting | Description |
|---|---|
| **Run at startup** | Launch CyberWall when you sign in to Windows; on by default |
| **Start minimized** | Start hidden in the system tray; on by default |
| **Send to tray on close** | The close button hides the window instead of exiting; on by default |
| **Show CyberGems recommendations** | Show the CyberGems app catalog in the tray menu and About; on by default |
| **Global shortcut** | Shows or hides the CyberWall window from any application; **Alt+Shift+W** by default. Click the field and press a combination, **Restore shortcut** returns the default and **Clear shortcut** disables it |
| **Widget shortcut** | Shows or hides the floating traffic widget from any application; **Alt+Shift+F2** by default. Same field, restore and clear controls |
| **Block unanswered prompts** | Off by default. On: an unanswered prompt saves a persistent block rule when time runs out. Off: the prompt closes without blocking and asks again on the next connection |
| **Prompt timeout** | 30 seconds, 1, 2, 5 (default), 10, 15 or 30 minutes |
| **Clear all rules** | Removes every program rule from the firewall list; a safety backup is recorded first |

The firewall master switch lives in the main window. Use **Update notifications** in Settings to control startup checks. Use **About** to check for updates manually and see the result.

---

## Backups

| Setting | Description |
|---|---|
| **Automatic backups** | On by default |
| **Backup frequency** | On change, daily (default) or weekly |
| **Copies to keep** | 1 to 7; 3 by default |
| **Backup folder** | Default location or a chosen folder; **Browse…**, **Open** and **Reset** manage it |
| **Back up now** | Creates a manual `.cwbackup` copy |
| **Restore…** | Restores a chosen copy |

Automatic snapshots, retention and selective restore are documented in [Backup](Backup).
