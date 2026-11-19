**English** · [Español](Backup-es)

# Backup

CyberWall stores your rules and preferences in `.cwbackup` snapshots, with SHA-256 verification and selective restore. Everything is in **Settings → Backups**.

## Automatic backups

| Setting | Description |
|---|---|
| **Automatic backups** | Create automatic `.cwbackup` snapshots of rules and settings (`On change`, `Daily`, or `Weekly`) |
| **Retention** | Keep between `1` and `7` automatic snapshots (default: `3`) |
| **Backup folder** | Customize the storage directory for `.cwbackup` files |

## Manual backup and restore

**Manual Backup / Restore** creates an immediate `.cwbackup` snapshot or opens the selective restore modal, where you choose whether to restore rules, preferences, or both, from any snapshot or from an external `.cwbackup` file.

Clearing all rules also records a safety backup beforehand, so the previous rule set can be recovered.

## Raw files

Rules live in a plain file, so you can copy it as an extra safety net while CyberWall is closed:

```
%ProgramData%\CyberWall\rules.json
```

Restore a `.cwbackup` snapshot with **Restore** in Settings, or place `rules.json` back in `%ProgramData%\CyberWall\` to recover your rules.

## Related

- [Settings](Settings) — the Backups section and the rest of the tabs
- [Firewall Engine](Firewall-Engine) — how rules are applied and verified
- [Installation & Setup](Installation-and-Setup) — data locations and what an uninstall removes
