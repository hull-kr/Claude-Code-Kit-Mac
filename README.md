# Claude Code Kit for Mac (CCKit)

**English** | [한국어](README.ko.md)

> ### 🇰🇷 [한글 사용자는 여기를 눌러 한글 설명서를 보세요](README.ko.md)

**A macOS menu bar app for managing many [Claude Code](https://claude.com/claude-code) CLI sessions from one panel.**

See which sessions are working and which are waiting, reopen closed ones with their conversation, send them to the background, and turn on remote control, without typing the commands each time.

```bash
curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh | bash
```

macOS 12 or later | Apple Silicon and Intel | Freeware | [Windows version](https://github.com/hull-kr/Claude-Code-Kit)

<p align="center"><img src="docs/images/en/panel.png" width="820" alt="CCKit panel listing Claude Code sessions with state, folder and remote status"></p>
<p align="center"><sub>Illustration of the English interface with sample sessions.</sub></p>

> CCKit is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
> The app is free to use, but the source code is not published.

## From CLI command to panel

| Claude Code CLI | In CCKit |
|---|---|
| `claude` | **New session** (pick folder, name and options) |
| `claude --resume <id>` | **Open** on a closed session, or **Resume all** |
| `/remote-control` | **Remote** toggle on the session |
| `/bg` | **To bg** button |
| `/rename` | Double-click the title |
| `claude attach <id>` | **Show view** on a background session |
| Typing an image path | `⌃⇧V` (Control+Shift+V) |

## Features

- **Session panel.** Managed, Open, Closed and All views, with state colors, groups, sorting, multi-select and search by title, folder or group.
- **Managed sessions.** Star the sessions you use often. They stay in the list after closing, and **Resume all** reopens them with their conversations.
- **Image paste.** Press `⌃⇧V` in Terminal or iTerm2. The clipboard image is saved in the session folder and its path is typed for you.
- **Remote control.** Turn it on for a session, then continue that session from claude.ai/code or the Claude mobile app. This needs a Claude subscription login.
- **Restore after restart.** Reopens the sessions that were open before the restart when you log in. You can turn this off in Settings.
- **Per-session API settings.** Use an Anthropic API key or an OpenRouter key for one folder, while your other folders keep your normal login. The key is stored as plain text in that folder's `.claude/settings.local.json`.
- <a id="code-mode"></a>**Code Mode (experimental).** Turn on Claude Code's experimental Code Mode for a single new session. Requires Claude Code 2.1.323 or later. Remote control is not available in these sessions. ([한글 설명](README.ko.md#code-mode))
- <a id="desktop-app"></a><a id="desktop-sessions"></a>**Desktop app sessions.** Sessions opened in the Claude Code desktop app are listed too. You can group and star them, but not control them from CCKit. ([한글 설명](README.ko.md#desktop-sessions))
- **Session retention.** Claude Code deletes old conversations after 30 days by default. Change that period in Settings, and see which sessions have expired.
- **Login check.** Find out when a leftover API key is overriding your subscription login, and clear it.
- **Subagents.** See how many subagents a session is running, and click to list them.
- <a id="notice"></a>**Notices.** CCKit news appears in the panel. Posts are in Korean. ([한글 설명](README.ko.md#notice))
- <a id="update-alert"></a>**Updates.** CCKit tells you when a new version is available and can install it for you. ([한글 설명](README.ko.md#update-alert))
- **Languages.** Korean, English, Japanese and Chinese. The app starts in Korean.

## Install

1. Open **Terminal** and run the command at the top of this page. It downloads the build for your Mac and installs `Claude Code Kit.app` in the Applications folder.
2. Click the **✦** icon in the menu bar, then **컨트롤 패널** (Control Panel).
3. The first time you open a session, macOS asks whether Claude Code Kit may control Terminal. Choose **Allow**. CCKit opens, closes and renames sessions by sending commands to the terminal.

Before you open a session, read [Permission checks are off by default](#permissions).

The app starts in Korean. To switch to English, open **설정** (Settings) at the left and choose **English** under **언어 / Language** at the top. The change applies right away.

If you do not have Claude Code yet, install it from **Settings > Prerequisites**. Node.js, Python and Git can be installed there too. If `claude` or `node` is not found afterwards, open a new terminal window. If that does not help, use **Settings > Register / repair PATH**.

### Signing status

The app is **not signed with an Apple Developer ID and not notarized by Apple**. Files downloaded with `curl` are not quarantined, and the install script also clears the app's extended attributes, so you will not see a Gatekeeper warning. You can [read the install script](https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh) before running it.

A `.dmg` is also on the [releases page](https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest). If you use it, macOS blocks the first launch, and you need to choose **Open Anyway** in **System Settings > Privacy & Security**.

### Update and uninstall

Run the install command again to update, or use **Settings > Update now**. To uninstall:

```bash
curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/uninstall.sh | bash
```

This removes the app and its settings. Your Claude Code sessions and conversations in `~/.claude` are not touched.

<a id="open-by-name"></a>
## Open a closed session from your phone

([한글 설명](README.ko.md#open-by-name))

While your Mac is on, ask any session that is already open in the Claude mobile app or claude.ai/code:

```
Open the "my-project" session with CCKit
```

Claude Code then runs this command on your Mac:

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --open my-project
```

The session opens on the Mac. If remote control is on by default in your Claude Code, it also appears in the app's session list. The name must match exactly. If several sessions share a name, use the first characters of the session ID instead.

<a id="permissions"></a>
## Permission checks are off by default

> ⚠️ With the default settings, **every session CCKit opens runs `claude --dangerously-skip-permissions`**. Claude Code will run commands and edit files **without asking first**. CCKit also accepts the folder trust prompt for you.

To keep the permission prompts, clear **Use the ccd command** under **Settings > Session restore**. New sessions then start with plain `claude`.

The same setting adds a `ccd` command to your terminal, a short form of `claude --dangerously-skip-permissions`. Clearing it removes the command. Use either only in folders where you accept the risk.

## Feedback

Bug reports and questions are welcome in [Issues](https://github.com/hull-kr/Claude-Code-Kit-Mac/issues).

Made by [hull.kr](https://hull.kr). © 2026 hull.kr
