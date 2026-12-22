**English** · [Español](Settings-es)

# Settings

CyberWall's preferences live in the **Settings** tab of the main window, grouped into six sections: **General & Appearance**, **Location & Alerts**, **System**, **Firewall rules**, **Backups** and **Reset preferences**. Changes apply and save immediately.

Firewall modes (**Ask**, **Block all**, **Killswitch**) are switched from the main window toolbar, not from Settings.

---

## Searching settings

A search field sits above the sections, pinned under the header while the settings content scrolls. It keeps focus when Settings opens.

Type a word or part of a word to filter the six sections in place. Matching ignores case and accents, and every word must appear in the same setting.

- The search covers setting labels, descriptions, sub-section titles, section names, theme and tint names, and option labels such as languages, monitors, adapters, backup frequencies and retention counts.
- It never searches current values, file paths, secrets or backup contents.
- Results keep the original section order, with a localized count and a localized message when nothing matches.
- Matching controls remain visible and editable, and conditional rows still follow their own switches. Clearing the search restores every section and the footer.

Press `Ctrl+F` to focus and select the field from anywhere in Settings. `Escape` clears a non-empty query first and keeps Settings open; with an empty query it returns to the previous tab. While a shortcut recorder field has focus, it captures the next combination and the search does not take `Ctrl+F` from it.

---

## General & Appearance

| Setting | Description |
|---|---|
| **Interface Language** | English, Español, Deutsch, Français, Italiano or Português (Brasil), applied to windows, notifications, menus and metrics without restarting; first run follows the Windows display language |
| **Interface Theme** | **CyberWall** (default), **Gray** or **Light** theme cards with miniature window previews painted with the active tint; applied instantly without restarting |
| **Theme accent color** | Cyan (default), Blue, Violet, Pink, Rose, Red, Coral, Amber, Green or Silver; recolors highlights and accents across all three themes, with Silver giving monochrome gray; each swatch shows its name in a tooltip |
| **Welcome guide** | **Show welcome guide** replays the three-step first-run setup for language, appearance, firewall mode, tray behavior and prompt sound |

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
| **Network adapter** | Automatic primary-adapter detection or a pinned adapter for the live traffic graphs |

Interactive permission prompts are always shown and are never paused. The category switches only control the regular floating toasts, which are also listed in the Notifications panel.

---

## System

The card is split into four groups.

### Startup and closing

| Setting | Description |
|---|---|
| **Run at startup** | Launch CyberWall when you sign in to Windows; mirrors the actual Windows startup registration and is off by default on fresh installs |
| **Start minimized** | Start hidden in the system tray; on by default. It only applies to the Windows sign-in launch, so opening CyberWall by hand always shows the window |
| **Send to tray on close** | The close button hides the window instead of exiting; on by default |

### Updates and content

| Setting | Description |
|---|---|
| **Update notifications** | Check for updates when CyberWall starts and show a notice when one is available; on by default |
| **Show CyberGems recommendations** | Show the CyberGems app catalog in the tray menu and About; on by default |

### Prompts and security

| Setting | Description |
|---|---|
| **Block unanswered prompts** | Off by default. On: an unanswered prompt saves a persistent block rule when time runs out. Off: the prompt closes without blocking and asks again on the next connection |
| **Prompt timeout** | 30 seconds, 1, 2, 5 (default), 10, 15 or 30 minutes |

### Shortcuts

| Setting | Description |
|---|---|
| **Global shortcut** | Shows or hides the CyberWall window from any application; **Alt+Shift+W** by default. Click the field and press a combination, **Restore shortcut** returns the default and **Clear shortcut** disables it |
| **Widget shortcut** | Shows or hides the floating traffic widget from any application; **Alt+Shift+F2** by default. Same field, restore and clear controls |

A shortcut that another application already owns is refused, and the field says so. Both fields cannot hold the same combination: the second one is reported instead of silently staying dead. Space, Tab, Insert and Escape are rejected because Windows reserves them.

The firewall master switch lives in the main window. Use **About** to check for updates manually and see the result.

---

## Firewall rules

| Setting | Description |
|---|---|
| **Clear all rules** | Removes every program rule from the firewall list; a safety backup is recorded first. The button reads **Clear rules** |

The button uses the destructive style and asks for confirmation. It is not part of **Restore defaults**.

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

---

## Reset preferences

**Restore defaults** returns the preferences to the values a fresh install ships with, after a confirmation dialog. The theme and accent tint, notification placement and sound, both shortcuts, the backup settings, the startup and closing switches and the prompt auto-block are reset.

The change is live: the theme, the shortcuts and the sign-in task are reapplied without restarting.

These are deliberately left alone, because they identify the user, describe firewall safety or belong to the running session:

- The interface language
- The firewall master switch and the firewall mode
- The program rules and their firewall state
- The first-run onboarding state
- The position and size of the main window and of the floating widget
- The pinned network adapter
- The last backup markers and the search history

Four preferences visible in Settings also keep their current value, so the action stays inside the list above: **Update notifications**, the notification sort order, whether the allowed and blocked rule lists are expanded, and the floating widget display switches (always on top, compact mode, graph and session). Set those by hand if you want them back at their defaults.

The reset never deletes firewall rules. To remove them, use **Clear rules** in [Firewall rules](#firewall-rules), which records a safety backup first.
