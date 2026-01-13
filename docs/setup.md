# VibeMac Setup

## Mac Rename

Renamed the Mac to `vibemac` using the following commands:

```bash
sudo scutil --set ComputerName "vibemac"
sudo scutil --set LocalHostName "vibemac"
sudo scutil --set HostName "vibemac"
```

This sets:
- **ComputerName**: Shown in Finder and System Settings
- **LocalHostName**: Used for Bonjour/local network (vibemac.local)
- **HostName**: Used in Terminal and networking
