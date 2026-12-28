# Moda by Cennix

**Made by Cennix** · [cennix.si](https://cennix.si/)

Keep your Mac awake during a long build, upload or remote session. Use the menu bar switch or record a shortcut in **Settings**.

[Download the Mac preview](https://github.com/cennixAI/awake/releases/latest/download/Moda-by-Cennix-macOS.zip) · [Release notes and checksum](https://github.com/cennixAI/awake/releases/latest)

## Install

1. Use a Mac running macOS 13 Ventura or later. The ZIP includes both Apple silicon and Intel builds in one app.
2. If you use Awake by Cennix, quit it first. Unzip the download and move **Moda by Cennix** to Applications.
3. Open Moda and click the capsule in the menu bar. In **Settings**, enable **Open at login** if you want the shortcut after a restart.

**Preview warning** — This build is ad hoc signed. It has no Apple Developer ID signature or notarization. macOS may block it. Review [Apple’s guidance on opening downloaded apps](https://support.apple.com/en-us/102445) before deciding whether to run it.

## Controls

- Both halves have the same muted fill when Moda is off. During a session, both halves turn solid. The menu shows the running session and Mac uptime. Choose **Settings** for animation, Open at login and keyboard shortcuts. Use the back arrow to return.
- During a regular session, the top of the capsule circles slowly while the bottom stays in place. Low Power Mode halves the speed. In Settings, turn off **Animate capsule** for a still icon. Moda also respects Reduce Motion.
- The main switch and shortcut keep your Mac and display awake together for the entire regular session. Ending the session restores normal idle sleep.
- **Settings → Shortcut** records Command + backtick, or two or more modifiers plus a letter, digit or symbol. Escape cancels. **Use ⌘ `** switches to Command + backtick. Recording a new shortcut releases the old one. A brief banner shows “Moda is on” or “Moda is off.” Fresh installs start with the shortcut off. Upgrades preserve Command + backtick if already configured, replacing Mac window switching.
- Moda checks enabled macOS shortcuts, common menu commands and registered global keys. If registration fails, your previous shortcut stays in place. Individual apps can still define their own shortcuts. The standalone app handles keys while running. Launch after Quit requires the separate optional listener.
- Regular sessions run until you stop them or Smart Sleep ends them, including on battery. Your Mac also stays awake with the lid closed for the whole session. Choosing Sleep still puts the Mac to sleep.

## Headless

Open **Headless** to keep the Mac working while macOS lets the display sleep on schedule. Switching modes keeps the current session running. You can shut the lid without an external display. Headless runs until you stop it or Smart Sleep ends the session. Sharing stays off until you start it. Screen locking stays unchanged.

### Open Moda on your phone

Keep the phone and Mac on the same Wi-Fi.

1. Choose **Headless → Pair Phone** on your Mac.
2. Set **Show my Terminal tabs** and **Allow typing and Moda controls**. The first time you show Terminal tabs, macOS asks once whether Moda can access Terminal.
3. Scan the code with your phone’s camera and tap the link.

There is no app, certificate, password or second approval. Each code works once and expires after two minutes. Your phone stays paired until you choose **Revoke**, or for 30 days without use. After a restart, turn on Headless and the phone reconnects on the same Wi-Fi. Keep the Moda page open or bookmarked. Scan again if your router gives the Mac a new address. **Stop Sharing** disconnects phones until you choose **Pair Phone** or start Headless again.

**How it stays private** — The code contains a key that encrypts everything the phone and Mac send each other. The key is never sent over the network, so others on the Wi-Fi can’t read your screen or messages. Saved phones are kept in a file only your Mac account can read, and only connect on the Wi-Fi where they were paired. Safari shows **Not Secure** in the address bar because the page itself loads over a plain local link. Someone actively tampering with the network could alter that page, so share only on Wi-Fi you trust, not in a café or hotel. Anyone who scans the code before you can connect, so don’t show it on a shared screen.

**Every paired phone can read all mirrored Terminal tabs and their full conversations**, including sensitive text, commands and file changes. Requires iOS 16.4 or later. With typing on, it can message your Codex tabs and run commands in Moda tabs as you. Pair only phones you trust with your whole Mac account.

In Moda, use **New Tab** to open a separate interactive Terminal, Claude Code or Codex tab in a trusted folder. All paired phones see all shared tabs, including tabs added later. A missed reply is never automatically resent.

Apple Terminal tabs start in view-only mode. For Claude Code and Codex, Moda shows the saved conversation from the files those tools keep on your Mac, back to the first message. Tap **Screen** for the live terminal. Other tabs show their recent scrollback. Moda never changes which tab is selected on the Mac. It types only the messages you send to Claude Code. A screen is limited to 65,536 characters. Tap the Mac icon for **Wrap lines**, session details or **Disconnect**. If access is denied, review **System Settings → Privacy & Security → Automation → Moda → Terminal**. Other terminal apps and IDE consoles are outside this feature. Closing Moda leaves existing Apple Terminal tabs running.

#### Control Moda

Tap the Mac icon on your phone. **Keep awake** starts Overnight for the hours you pick, or returns to Headless with **No limit**. Overnight still needs the charger. **Turn Moda off** asks for a second tap. Your Mac can then sleep, and tabs opened in Moda close. The phone can’t turn Moda back on, because nothing on the Mac listens while Moda is off. View-only phones don’t see these controls. Phones that were already paired with typing on get them after the update.

#### Message Claude Code or Codex

With **Allow typing and Moda controls** on, open any Codex or Claude Code tab on your phone and send a message. The model and effort appear under the message field. Moda matches each Codex tab to its local session.

For Claude Code, Moda asks Terminal to type the message into that tab after checking that Claude is running in front. When Claude asks a question or for permission, its answers appear as buttons. Moda checks that the question hasn’t changed, then moves to your choice and selects it. If Moda can’t read a question clearly, or Claude Code is newer than the 2.1 releases it was tested with, answer on your Mac. **Stop Replies** in Dashboard turns this off for that phone. **Revoke** ends the pairing.

**Manage Tabs** opens only when you select it on the Mac. Use it to limit which sessions a phone can message, or for pins and custom names. Paired phones see those names and pins for this session. Renaming a tab in Moda leaves the Terminal title and reply destination unchanged.

Moda checks the tab name against the local Codex session index. Unmatched and ambiguous names stay view-only. Use distinct names. The [Codex CLI queue command](https://developers.openai.com/codex/cli/reference/#codex-queue) must be installed. A reply goes to the matched session ID. It can consume credits and run tools with that session’s permissions. Avoid sensitive information in messages because the CLI takes text as a process argument. Moda never resumes an unloaded session or answers a permission prompt.

On the phone, tap the Codex screen to start typing. Expand the editor for longer drafts. Use Return for a new line and tap the arrow to send. Drafts stay in memory per tab while the page and tab remain open. **Queued for Codex** confirms the CLI accepted the message. Watch the live screen for the response. Check the session before resending any unconfirmed message.

Up to six interactive Moda tabs and five devices are supported. Mirrored Apple Terminal tabs do not count toward that limit. Tabs survive browser reloads, device disconnects and sharing changes within the Headless session. Moda keeps the last 192 KiB of output per tab in memory. The shell and CLI tools can maintain their own histories. **Stopping Headless, turning Moda off or quitting closes Moda-created tabs.** Finish your work first. If a tab ends, use Restart or Resume on the Mac. Claude Code uses its session ID. Codex opens its resume picker. Interactive tabs are separate from automatic retries for Claude tasks.

### Claude Code

Use a current [Claude Code CLI](https://code.claude.com/docs/en/headless) installation and sign in first. Moda checks the standard local and Homebrew install locations. The local preview was tested with the status command on 2.1.348.

1. Open **Headless** and enable **Smart Sleep** if you want Moda to let the Mac sleep after work finishes. Start a regular or Headless session first.
2. Choose **New task**, pick a trusted project folder, enter an instruction and click **Run Task**. Starting a task from idle starts Headless. Moda runs one task at a time with your local Claude configuration. The CLI can use credits, and project settings and hooks can run. The noninteractive CLI skips its usual folder trust dialog. Tools requiring a new approval are denied. Use **Copy Resume Command** in the same project folder in Terminal to review or continue.
3. Close the menu while Claude works. Reopen **Headless → Task** for progress, a reset time, the result or **Cancel Task**. Turning Moda off or quitting cancels its task and pending retry. Moda keeps the task state in memory for this run. Claude manages its own local session history.

**Auto-resume** starts on for jobs launched here. After a confirmed usage rejection with a reset in the next 24 hours, Moda waits until 15 seconds past reset. It checks the project and active sessions, then asks Claude to continue the same session. Each job can retry up to three times. Approval requests, missing reset times and billing or login errors need review. Turning off Auto-resume cancels a scheduled retry. It leaves separate terminal and Remote Control sessions alone.

**Smart Sleep** is optional for each session. It checks [local Claude session status](https://code.claude.com/docs/en/agent-view) about every 30 seconds while watching. It waits for work to start and at least a minute of idle status before it releases Moda’s sleep requests. A live Moda-created tab, a running Moda job, a pending retry, blocked input or unavailable status keeps it awake. Smart Sleep relies on what the CLI reports. Check for unrelated work or timers before using it. Mirroring an existing Terminal tab alone does not block Smart Sleep. It never forces the Mac to sleep.

## Closed lid

**Without a monitor** — Turn on Moda in any mode, including Overnight. Closed-lid wake is always part of the session, with no separate switch and no administrator permission. If macOS declines the request, Moda displays a message in the menu. Your Mac can still lock or sleep for other reasons.

Regular mode prevents idle display timeout while the lid is shut. Headless and Overnight allow the screen to sleep. Moda manages the built-in brightness when available. It saves the built-in screen’s brightness when you close the lid and dims it to minimum after three seconds. Open it sooner and brightness stays unchanged. When you reopen the lid, Moda immediately requests the saved level, aiming to restore it within one second. Ending the session also restores brightness.

Brightness control depends on macOS making the built-in screen available through DisplayServices. Moda skips dimming if it can’t read the level or control that screen. It never changes an external monitor’s brightness. macOS still controls the physical screen and locking. Keeping the display awake can use more battery.

Moda uses a temporary IOKit lid request and preserves your system power settings. A copy of Moda runs under your account only during the lid session so it can release the request if the menu process exits. No service is installed. Stop the session or quit to release it. A low battery warning or serious or critical heat pauses it. Moda asks again when that clears, and the menu shows why it is paused.

**Lid report** — When you open the lid during a session, Moda shows whether your Mac stayed awake or slept, and for how long. The message waits until you unlock. The menu keeps the last result until you start a new session or close the lid again. Closures under five seconds are ignored. Nothing is saved to disk.

Test on your Mac before relying on a closed-lid session. Acceptance by macOS does not guarantee that work continues through every lid closure or power change. Keep your Mac on a ventilated surface. Turn Moda off before putting it in a bag. If Moda reports it could not restore lid sleep, restart your Mac before packing it.

**Updating from 1.3.0** — End the previous session and quit that copy so it can restore system sleep. If a different utility already disabled system sleep, Moda leaves that setting alone.

**With a monitor** — Closed-lid wake stays on with external displays connected. macOS handles the switch to the external display. Moda keeps the active display from timing out throughout a regular session. See [Apple’s external display guidance](https://support.apple.com/en-us/102501).

## Turn on by itself

Open **Turn on by itself** to choose when Moda starts a regular session without you.

- **When I plug in** keeps Moda on while the charger is connected.
- **While these apps are open** keeps Moda on while any app you add is running. Use the plus button to add up to six.

Moda turns off about 15 seconds after the last one ends. A running Moda task finishes first. If you turn Moda off yourself, it stays off until another chosen app opens or you plug in again. Choosing Headless or Overnight makes the session yours, so it no longer ends by itself. A session you started by hand is never ended this way. Moda doesn’t turn itself on while the lid is closed with no external display. Moda has to be running, so turn on **Open at login** if you rely on this.

## Coding agents

For Claude Code and Codex on this Mac. Each switch is off until you turn it on.

- **Stay awake while they work** turns Moda on when an agent starts and off 5 minutes after the last one finishes. An agent waiting for your answer doesn’t count as working.
- **Headless when I close the lid** switches a regular session to Headless if an agent is working. Phones you already paired reconnect on the same Wi-Fi. Opening the lid switches back, unless a tab opened from Moda is still running. It doesn’t apply with an external display connected.
- **Summary when I open the lid** shows which agents finished, stopped or need you. It covers agents that worked while the lid was closed during a session. It also appears if Moda turned off in the meantime. Unnamed background Codex runs keep the Mac awake but aren’t listed.

Moda reads only names, status and start or finish markers from their local session files, only while one of these is on. It never keeps or sends them.

## Battery limit

In **Settings**, turn on **Battery limit** and drag the slider between 5% and 50%. On battery, Moda turns off when the charge reaches that level and won’t start below it. The limit is off until you turn it on.

**Resume when plugged in** continues that session when power returns within 12 hours. It also continues the rest of an Overnight that lost power, until its original end time. Your Mac has to be awake, or wake when you connect power.

If Moda stops at your limit, Overnight ends early or closed-lid wake pauses, an alert stays on screen until you click it.

## Overnight

Connect a power adapter, choose **Overnight**, pick 1, 4, 6, 8, 10 or 12 hours and start. Switching from a regular or Headless session replaces it. A connected phone stays connected. Finish or cancel any Moda task and close live shared tabs first. The display can sleep and the capsule stays still. Moda ends the session at the deadline, when external power is lost, or if macOS reports serious or critical heat. You can also end it at any time with the main switch or shortcut.

Keeping the Mac working still uses energy. You can close the lid during Overnight. macOS controls charging and display sleep.

## Network recovery

The main menu switch starts on for new installs. During a session, macOS Auto-Join gets the first chance to reconnect. With no backups configured, Moda only watches the network route. It leaves connections, Wi-Fi power and macOS Auto-Join settings alone.

For fallback, join a WPA2 or WPA3 Personal network once in macOS. Open **Network recovery**, enter its exact name and click **Add Network**. Allow Location and Keychain access for that network. Moda saves up to four names locally and uses the password already stored by macOS. Mobile data charges may apply.

After 15 seconds without a route, Moda checks approved backups in order, for up to four rounds. It does not check for internet outages on connected Wi-Fi, switch away from a live connection or automatically switch back. Use **Retry** if recovery pauses. Turning the switch off preserves your list. Use the minus button to remove a name. Ending the session stops monitoring.

This repository hosts Mac downloads and notes. The app is a standalone Cennix utility.
