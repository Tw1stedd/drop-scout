# Drop Scout

Drop Scout is a local tool that watches Discord channels for product drops,
restocks, and deals, and alerts you when something you care about is posted.
It runs a small Python server on your computer and serves a web dashboard at
<http://localhost:7890>, with a tablet-first **Live Drops** wall for keeping
recent alerts visible at a glance.

## Features

- **Channel monitoring** with two modes per channel: *Keywords Only* (alert
  only when a keyword matches) or *All Posts* (alert on every message).
- **Keywords** with per-keyword priority (High / Medium / Low), keyword
  groups for color-coded alerts, and a cooldown to avoid repeat alerts for
  the same keyword.
- **Live Drops dashboard**: large cards with image, title, and time, showing
  every watched channel, plus a Fullscreen mode for tablets.
- **Feed, Alerts, and Stats** views: message feed, alert history, and session
  and all-time statistics such as alerts per hour and top keywords.
- **Notifications**: phone alerts through [ntfy](https://ntfy.sh), Discord DM
  alerts, alert sounds, and outgoing webhooks (for example Slack or Telegram).
- **Deal Analyzer**: checks alerts against eBay sold listings to estimate
  profit potential, with filters and sorting, plus a quick flip calculator
  and flip log.
- **Remote access**: optional Tailscale link or a temporary Cloudflare Tunnel
  so you can open the dashboard from another device.
- **Cloud Sync**: optional sync of alerts, deals, and config across devices
  through a Firebase Realtime Database, plus backup export and import.
- **Desktop app**: an optional native window with a system tray icon
  (`dropscout_app.py`), and scripts to build a Windows executable and installer.

## Requirements

- Python 3
- `discord.py-self` (installed automatically by the launchers if missing)

## Install and setup

1. Install Python 3 from <https://www.python.org/downloads/>. On Windows,
   tick **Add python.exe to PATH** during installation.
2. Download or clone this repository.
3. Start Drop Scout:
   - **Windows**: double-click `START.bat`
   - **macOS / Linux**: run `bash start.sh`

   You can also run `python discord_monitor_server.py` directly.
4. Your browser opens <http://localhost:7890>.

### Configuration

Settings are saved in `monitor_config.json` in the project folder (created on
first save). Configure them from the dashboard sidebar:

1. **Config**: enter the Discord token in the **Your Token** field and your
   Discord user ID in **Your User ID**. Set the alert cooldown if you want.
   > Note: the monitor is built on `discord.py-self` and logs in with the
   > token stored in this field. It does not read a token from an environment
   > variable.
2. **Channels**: add the ID of each channel to watch and choose *Keywords
   Only* or *All Posts* for it.
3. **Keywords**: add the keywords that should trigger alerts, and optionally
   organize them into groups.
4. **Control**: set up notifications (see below), then click **Save Settings**
   and **Start Monitor**.

### Phone notifications (ntfy)

1. Install the free ntfy app on your phone.
2. Subscribe to a topic name you make up. Use a long, hard-to-guess name,
   because anyone who knows the topic name can read its notifications.
   Example: `your-topic`
3. In **Control**, enter the same name in the **Ntfy Topic** field and click
   **Send Test Notification**.

## Usage

- **Dashboard**: the default view. The Live Drops wall shows recent alerts;
  use **Fullscreen** for a tablet display.
- **Feed**: live Discord messages, alerts, and errors.
- **Deals**: run the Deal Analyzer and look up eBay sold prices.
- **Control**: start and stop the monitor, manage notifications, sounds, and
  remote access.
- Press `Ctrl+C` in the launcher window to stop the server.

To keep monitoring while your computer is off, you can run the server on a
small VPS and keep it alive with `tmux` or `screen`.

### Desktop app and builds (optional)

```bash
pip install -r requirements_desktop.txt
python dropscout_app.py
```

On Windows, `BUILD.bat` builds a desktop executable with PyInstaller and, if
Inno Setup 6 is installed, a setup program from `dropscout_installer.iss`.

## Project structure

| File | Purpose |
| --- | --- |
| `discord_monitor_server.py` | Backend server, Discord monitor, and dashboard API |
| `discord_monitor_ui.html` | Web dashboard UI |
| `discord_monitor_ui_v1_backup.html` | Backup of the previous UI version |
| `START.bat` / `start.sh` | Launchers for Windows and macOS/Linux |
| `dropscout_app.py` | Desktop app wrapper (native window and tray icon) |
| `manifest.json`, `sw.js`, `dropscout.ico` | Web app manifest, service worker, and icon |
| `updater.py`, `version.json` | Update helper and version info |
| `build_exe.py`, `BUILD.bat`, `create_installer.bat`, `dropscout_installer.iss`, `requirements_desktop.txt` | Desktop build and installer tooling |
| `INSTALL_FIX.bat`, `CRITICAL_FIX.bat`, `TEST_DISCORD.py` | Dependency repair and test helpers |
| `ee_bot.py`, `ee_gui.py`, `ee_recon.py`, `START_EE_BOT.bat`, `START_EE_GUI.bat`, `ee_requirements.txt`, `EE_BOT_README.md` | Separate Entertainment Earth checkout helper and its docs |
| `test_alert.html` | Test page for alerts |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Python not found (Windows) | Reinstall Python with **Add python.exe to PATH** ticked, or use the `py` launcher |
| Port already in use | Another copy is running on port 7890; close it, or change `PORT = 7890` in `discord_monitor_server.py` |
| Login failed | Check the token and user ID saved in **Config** |
| No alerts | Make sure the channel IDs and keywords are correct and the monitor is started |
| ntfy not working | Make sure the topic name matches in the app and in **Control** |
| `discord.py-self` fails to install (Linux) | Try `pip3 install discord.py-self --break-system-packages` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Drop Scout is released under the [MIT License](LICENSE). Copyright (c) 2026 Adolfo Lopez.
