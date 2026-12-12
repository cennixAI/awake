# Awake by Cennix

**Made by Cennix** · [cennix.si](https://cennix.si/)

Keep your Mac awake during a long build, upload or remote session. Press **Command + backtick** (⌘ + `` ` ``) to start. Press it again to let your Mac sleep normally.

[Download the Mac preview](https://github.com/cennixAI/awake/releases/latest/download/Awake-by-Cennix-macOS.zip) · [Release notes and checksum](https://github.com/cennixAI/awake/releases/latest)

## Install

1. Use a Mac running macOS 13 Ventura or later. The ZIP includes both Apple silicon and Intel builds in one app.
2. Unzip the download and move **Awake by Cennix** to Applications.
3. Open it and click the cup in the menu bar. Enable **Open at login** if you want the shortcut after a restart.

**Preview warning** — This build is ad hoc signed. It has no Apple Developer ID signature or notarization. macOS may block it. Review [Apple’s guidance on opening downloaded apps](https://support.apple.com/en-us/102445) before deciding whether to run it.

## Controls

- A filled cup means Awake is preventing idle sleep. The session timer counts from activation. Mac uptime counts from startup.
- Enable **Keep display awake** to keep the screen on during a session.
- If you see “Shortcut in use,” pick another shortcut or close the conflicting app and reopen the menu. The shortcut takes over the Mac’s usual Command + backtick window switching while the app runs. Choose **Control + Command + backtick** or **Off** to keep window switching.
- Stop the session or quit the app when you finish. Sessions have no timer or battery cutoff. Keep your Mac plugged in for long jobs.

Closing the lid or choosing Sleep can still put your Mac to sleep. The app doesn’t change your power settings or join Wi-Fi networks. If the supported Tailscale app is installed, Awake asks its local client for the connection state while the menu is open.

This repository hosts Mac downloads and notes. The app is a standalone Cennix utility.
