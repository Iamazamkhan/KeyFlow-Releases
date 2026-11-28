# Installing KeyFlow

[← Back to README](../README.md)

## Requirements

- Windows 10 or Windows 11 (64-bit)
- About 200 MB of disk space

Nothing else is needed: the setup includes everything KeyFlow needs to run.

## Install

1. Go to the [latest release](https://github.com/Iamazamkhan/KeyFlow-Releases/releases/latest) and download **KeyFlow-Setup.exe** under **Assets**.
2. Double-click it. The first time, Windows SmartScreen may say **"Windows protected your PC"**, because the app isn't signed by a paid publisher. Click **More info**, then **Run anyway**.
3. Pick your options and click **Install**:
   - **Create a desktop shortcut**
   - **Start KeyFlow with Windows** (recommended, so your hotkeys always work)
4. Leave **Open KeyFlow now** ticked and click **Finish**.

KeyFlow installs for your Windows account only (in `%LocalAppData%\Programs\KeyFlow`), so it doesn't need admin rights. You'll find it in the Start menu.

KeyFlow keeps running in the system tray (by the clock) when you close its window. Right-click the tray icon and choose **Exit KeyFlow** to quit.

### Without the setup

Prefer a single file? Download **KeyFlow.exe** from the same release instead, put it in a folder where it can stay (for example `Documents\KeyFlow`) and double-click it.

## Update

Download the new **KeyFlow-Setup.exe** and run it. It closes KeyFlow if it's running and replaces the old version.

Your settings, hotkeys, deck and moods are kept: they're stored separately from the app.

## Where settings are stored

| What | Where |
|---|---|
| Settings, hotkeys, deck, moods | `%AppData%\KeyFlow\config.json` |
| Automatic backups (last 10) | `%AppData%\KeyFlow\backups\` |

Paste `%AppData%\KeyFlow` into the File Explorer address bar to open the folder. To move your setup to another PC, copy `config.json` into the same folder there.

## Uninstall

Open **Settings → Apps → Installed apps** in Windows, find **KeyFlow**, and choose **Uninstall**. It asks whether to delete your settings too, or keep them for later.

If you used the single `KeyFlow.exe` instead: turn off **Start with Windows** in KeyFlow's settings, exit KeyFlow from the tray, and delete the file. Your settings are in `%AppData%\KeyFlow`.

## Problems?

See the [FAQ](FAQ.md), or [open an issue](https://github.com/Iamazamkhan/KeyFlow-Releases/issues/new/choose).
