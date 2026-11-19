**English** · [Español](System-Tray-es)

# System Tray

CyberWall keeps filtering while its window is closed, so the tray icon is the main control surface once you hide the app. It is also where you turn protection on or off and where you read the current state at a glance.

---

## Tray Icon

| State | Appearance |
|---|---|
| **Active** | Cyan shield: filtering is enabled. |
| **Disabled** | Grey shield: filtering is off. |
| **Enforced by the service** | Cyan shield, and the tooltip names the Windows service driving the protection. |

The tooltip states whether the filtering is active. Closing the window to the tray shows a one-time notice explaining that traffic keeps being filtered in the background.

---

## Context Menu

| Item | Action |
|---|---|
| **Protection switch** | Turns filtering on or off. The row shows the current mode. |
| **Show / Hide CyberWall** | Toggles the main window. |
| **Notifications** | Opens the integrated Notifications tab. |
| **Settings** | Opens the Settings tab. |
| **Connection Log** | Opens the Connections Log tab. |
| **Statistics** | Opens the Statistics tab. |
| **Floating widget** | Shows or hides the floating network traffic widget. |
| **Pause floating alerts** | Opens a flyout with **For 1 hour**, **For 6 hours**, **For 12 hours**, **For 24 hours** (marked *Suggested*) and **Until I turn them back on**. |
| **Resume floating alerts** | Appears while a pause is active, shows the remaining time as a subtitle, and restores the alerts immediately. |
| **Help** | Opens the help submenu. |
| **More from CyberGems** | Links to the rest of the suite. |
| **Exit** | Closes CyberWall completely and restores the original Windows policy for every program. |

### Help submenu

| Item | Action |
|---|---|
| **FAQ** | Opens the wiki FAQ. |
| **Documentation / Wiki** | Opens the CyberWall wiki. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About** | Opens the About view. |
| **Check for updates** | Looks for a new release on demand. |

---

## Closing, Minimizing and Exiting

- The **X** button minimizes to the tray; filtering keeps running and programs you have not allowed stay blocked.
- **Exit** in the tray menu is the only way to stop the firewall and restore the Windows policy.
- **Start minimized** starts the app hidden in the tray.
- Timed alert pauses can also be resumed from the status banner in **Settings → Notifications**.

---

## Related Pages

- [Firewall Engine](Firewall-Engine) for the protection modes and what turning protection off means.
- [Notifications](Notifications) for toast behaviour and the pause states.
- [System Integration](System-Integration) for the service and startup integration.
