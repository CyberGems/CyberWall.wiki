**English** · [Español](Traffic-Monitor-Statistics-es)

# Traffic Monitor & Statistics

The main window embeds five tabs: Firewall, Traffic Monitor, Connections Log, Statistics, and Settings. This page covers Traffic Monitor and Statistics. Rules are described in [Firewall Engine](Firewall-Engine) and the event log in [Connection Monitoring](Connection-Monitoring).

---

## Main Window Tabs

| Tab | Content |
|---|---|
| **Firewall** | Rules table with live bandwidth badges |
| **Traffic Monitor** | Live speeds, 60-second history, top consumers |
| **Connections Log** | Real-time event log |
| **Statistics** | Traffic and security dashboard |

The tray menu opens the connection log and statistics directly.

---

## Floating Network Traffic Widget

CyberWall includes a lightweight desktop companion widget that floats above other applications:
- **Live spline throughput charts**: Displays real-time download and upload speeds with a rolling traffic history graph.
- **Compact & Expanded modes**: Toggle between a minimal speed pill and an expanded view with charts and session totals.
- **Always on Top**: Pin the widget above other windows so you can monitor background network activity while working or gaming.
- **Quick access**: Use the widget menu to jump straight to the full Traffic Monitor or the main window.
- **Activation**: Open from the global **Alt+Shift+F2** shortcut, the title bar **Toggle floating network widget** button (`Ctrl+Shift+W`), the title bar `•••` (More options) menu under **"Network widget..."** (`Widget de red...`), or the **Floating widget** toggle in the system tray menu.

### Network Adapter Selection
Switch between **Automatic** (tracks all active non-loopback traffic) and a specific network adapter directly from **Traffic Monitor**, the **Floating Traffic Widget** header, or **Settings → Network adapter**. Your chosen adapter is shared and persisted across views, and switching immediately resets live graph series and the header wave so speeds reflect the selected interface without stale spikes.

---

## Traffic Monitor

### Live Speeds
- Current download and upload throughput
- 60-second rolling traffic history chart
- 60-second peak and average speeds
- Session transfer totals (received / sent)
- Active network adapter and transmitting app count

### Top Bandwidth Consumers
Ranked list of the top 12 active processes by real-time upload and download throughput:
- **Block** button per consumer (Quick Block saves a block rule)
- Right-click a consumer: Search online, Copy path, Open executable folder

### Rule Row Speed Badges
Each row in the Firewall rules table shows a live bandwidth badge for that app.

---

## Statistics

### Summary Cards
| Card | Description |
|---|---|
| **Total Events** | Events processed in the selected period |
| **Blocked** | Blocked connections (threats & rules) |
| **Allowed** | Permitted traffic |
| **Global Reach** | Countries and apps seen |
| **Data Volume** | Session transfer totals |

### Breakdowns
- **Top Applications** — top 5 most active apps
- **Top Destination Countries** — top 10 with flags and percentages
- **Traffic Direction** — inbound vs outbound
- **Top Ports & Protocols** — most used ports

### Timeframe and Filters
- Periods: All time, Today, Last 24 hours, Last 7 days, Last 30 days
- Verdict filters: All, Blocked, Allowed

### Actions
- **View full log** — open the full connection log
- **Copy summary** — copy the statistics summary to the clipboard
- **Reset** — reset all statistics and clear the event log (cannot be undone)
