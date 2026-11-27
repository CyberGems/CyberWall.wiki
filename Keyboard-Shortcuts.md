**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

CyberWall has two application-wide shortcuts, both configurable in **Settings → System**, plus the fixed combinations that work while the main window has focus. A single resolver handles the main-window keys; see [Traffic Monitor and Statistics](Traffic-Monitor-Statistics) for the views they open.

**Window shortcuts use one modifier plus a key.** Two-modifier combinations are reserved for the global hotkeys that work from any app, apart from the ones Windows has always used for that action: inside the window, **Ctrl+Shift+C** copies the selection as text, the same habit as copying a file path.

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
| **F1** | Toggle the About tab. |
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

- The number-pad digits and letter aliases are real handlers, even though older documentation listed only **Ctrl+1** to **Ctrl+5**.
- **Alt+W** still toggles the widget while the main window has focus. From any other app, use the global **Alt+Shift+F2** shortcut.

## Monitor and rules

| Shortcut | Action |
| --- | --- |
| **Space** / **P** | Pause the Firewall or Traffic Monitor view. Ignored while typing in a text field. |
| **Ctrl+F** | Open search. |
| **F5** | Refresh rules. |
| **Ctrl+C** | Copy the selected rule path. |
| **Ctrl+Shift+C** | Copy the selected executable name. |
| **Esc** | Leave the About tab, close a header search or clear the log search. |
| **Home** / **End** | First / last rule row. Disabled while editing a rule. |
| **Up** / **Down** | Move between the Allowed and Blocked grids. |
| **Tab** / **Shift+Tab** | Move between grids and search boxes. |

- In the rules grid, **Space** toggles the focused rule and advances to the next row.

## Dialogs and flyouts

| Shortcut | Action |
| --- | --- |
| **Enter** | Confirm or save in dialogs. |
| **Esc** | Cancel or close dialogs and popups. |
| **F5** | Refresh the Statistics dialog. |
| **Left** / **Right** | Open or close tray flyouts. |

- Text fields keep the standard Windows editing shortcuts (**Ctrl+Z**, **Ctrl+Y**, **Ctrl+X**, **Ctrl+C**, **Ctrl+V**, **Ctrl+A** and **Delete**).
