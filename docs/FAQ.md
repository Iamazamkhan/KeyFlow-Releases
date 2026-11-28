# FAQ and troubleshooting

[← Back to README](../README.md)

### Windows says "Windows protected your PC"

KeyFlow isn't signed with a paid code-signing certificate, so SmartScreen warns about it the first time. Click **More info → Run anyway**. You only need to do this once per download.

### The numpad keys type numbers instead of controlling music

Num Lock is on. Turn it off, or use the **Ctrl + Alt + Num** shortcuts, which work with Num Lock on.

### A hotkey does nothing in one particular game or app

Some apps that run as administrator don't receive hotkeys from apps that don't. Try running KeyFlow as administrator too.

### Media keys control the wrong app

Press **Num .** (Num Lock off) to switch to the next media app. Now Playing on Home shows which app is being controlled.

### KeyFlow disappeared when I closed it

It's still running in the system tray by the clock (you may need to click the **^** arrow). Click the icon to open it again, or right-click it and choose **Exit KeyFlow** to quit.

### My settings are gone

KeyFlow keeps your last 10 settings files in `%AppData%\KeyFlow\backups\`. Exit KeyFlow, copy the newest backup over `%AppData%\KeyFlow\config.json`, and start it again.

If KeyFlow was started from inside another app (for example a terminal from the Microsoft Store), Windows may have saved its settings somewhere else. KeyFlow detects this and offers to bring those settings back.

### Does KeyFlow send any data anywhere?

No. Everything stays on your PC.

### Still stuck?

[Open an issue](https://github.com/Iamazamkhan/KeyFlow-Releases/issues/new/choose) and include your KeyFlow version (shown in Settings) and Windows version.
