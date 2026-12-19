**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

CyberWall has two application-wide shortcuts, both configurable in **Settings → System**, plus the fixed combinations that work while the main window has focus. A single resolver handles the main-window keys; see [Traffic Monitor and Statistics](Traffic-Monitor-Statistics) for the views they open.

Press **Ctrl+/** or choose **Help > Keyboard shortcuts** in the More menu, the tray menu's Help flyout or the floating widget's Help submenu to open the built-in reference sheet. It groups the fixed shortcuts, resolves your current global hotkeys and filters as you type; **Esc** clears the query first and closes the sheet on the next press.

**Window shortcuts use one modifier plus a key.** Two-modifier combinations are reserved for the global hotkeys that work from any app, apart from the ones Windows has always used for that action.

## Global shortcuts

These work from any application, even while CyberWall is hidden in the tray:

| Shortcut | Action |
| --- | --- |
| **Alt+Shift+W** | Show or hide the CyberWall window. |
| **Alt+Shift+F2** | Show or hide the floating traffic widget. |

- Click a field in **Settings → System** and press a combination to change it. **Restore shortcut** brings back the default and **Clear shortcut** disables it.
- A combination already owned by another application is rejected: the previous one keeps working and the field explains why.
- The tray row that shows or hides the window displays the shortcut currently in use.
- Restoring a backup re-registers the shortcuts from the restored settings immediately, without restarting.

## Main window

| Shortcut | Action |
| --- | --- |
| **F1** | Open or close the About dialog. |
| **Ctrl+1** / **NumPad1** | Firewall tab. |
| **Ctrl+2** / **NumPad2** / **Ctrl+H** | Traffic Monitor tab. |
| **Ctrl+3** / **NumPad3** / **Ctrl+L** | Connections Log tab. |
| **Ctrl+4** / **NumPad4** / **Ctrl+I** | Statistics tab. |
| **Ctrl+5** / **NumPad5** / **Ctrl+,** | Settings tab. |
| **Alt+U** | Check for and apply an update. |
| **Alt+N** | Notifications. |
| **Alt+W** | Toggle the floating widget. |
| **Alt+M** | More menu. |
| **Win+Down** / **Win+Up** | Minimize / restore the window (Windows gestures). |
| **Alt+F4** | Same action as the X: hides to the tray when **Send to tray on close** is on, otherwise closes the app. Use **Exit** in the tray menu to close it completely. |
| **Ctrl+/** | Open the keyboard shortcuts sheet. |

- The number-pad digits and letter aliases are real handlers, even though older documentation listed only **Ctrl+1** to **Ctrl+5**.
- **Alt+W** still toggles the widget while the main window has focus. From any other app, use the global **Alt+Shift+F2** shortcut.

## Monitor and rules

| Shortcut | Action |
| --- | --- |
| **Space** / **P** | Pause the Firewall or Traffic Monitor view. Ignored while typing in a text field, while a rule row has focus, or while a button or drop-down owns the key. |
| **Ctrl+F** | Open rule search; inside Settings, focus and select the settings search field. |
| **F5** | Refresh rules. |
| **Ctrl+C** | Copy the selected rule path. |
| **Alt+C** | Copy the selected executable name. |
| **Esc** | Close the About dialog, close a header search, clear the log search, clear a non-empty settings search, or leave Settings when the settings search is empty. |
| **Home** / **End** | First / last rule row. Disabled while editing a rule. |
| **Up** / **Down** | Move between the Allowed and Blocked grids. |
| **Tab** / **Shift+Tab** | Move between grids and search boxes. |

- In the rules grid, **Space** toggles the focused rule and advances to the next row.

## Settings

| Shortcut | Action |
| --- | --- |
| **Ctrl+F** | Focus and select the settings search field unless a shortcut recorder has focus. |
| **Esc** | Clear a non-empty search query first, or leave Settings when the query is empty. |
| **Enter** / **Space** | Activate the focused control. |

- While a shortcut recorder field has focus, it captures the next combination and owns the keyboard, including **Ctrl+F** and **Esc**. A combination the main window already uses (title bar, tabs, search or rules) is refused with an explanation instead of being saved as a global shortcut.

## Dialogs and flyouts

| Shortcut | Action |
| --- | --- |
| **Enter** | Confirm or save in dialogs. |
| **Esc** | Cancel or close dialogs and popups. |
| **Left** / **Right** | Open or close tray flyouts. |

- Text fields keep the standard Windows editing shortcuts (**Ctrl+Z**, **Ctrl+Y**, **Ctrl+X**, **Ctrl+C**, **Ctrl+V**, **Ctrl+A** and **Delete**).
