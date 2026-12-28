# Claude Code Kit for Mac (CCKit)

**English** | [한국어](README.ko.md)

<p align="center"><img src="docs/images/icon.png" width="96" alt="Claude Code Kit"></p>

**Run the everyday [Claude Code](https://claude.ai/code) CLI commands and tasks from a macOS menu bar panel, one click at a time.**

Instead of typing `/remote-control`, `/bg`, `/rename`, `claude --resume` or `claude agents` in each terminal, use the control panel that lives in your menu bar to **open, close and manage sessions, send them to the background, and control them remotely from your phone or the web**.

Windows version: [Claude Code Kit](https://github.com/hull-kr/Claude-Code-Kit) · 📖 For detailed usage, see the [CCKit usage notice](https://hull.kr/cckit_/6) (in Korean)

> 🆕 **v1.4.5 - VS Code terminal sessions**: sessions started in a VS Code terminal (and in VS Code-based editors such as Cursor and Windsurf) now work **like Terminal sessions**. Rename, remote on and off, close, restart and image paste all happen inside that VS Code, and a closed session can be continued with **Open in VS Code**. After a reinstall, Prerequisites now reports a failure if the version did not change, and on a newly set up Mac the first launch registers PATH for you. See [VS Code terminal sessions](#vscode).
>
> 🆕 **v1.4.3 - Remote control comes back, and commands to turn on remote or close a session**: reopen a session that you closed with remote control on, and **remote control turns on again.** Recent Claude Code versions often reopen such sessions without it, so CCKit turns it back on. From the app you can also say **"Turn on remote for the ○○ session with CCKit"** or **"Close the ○○ session with CCKit"** (`--remote <name>`, `--close <name>`). The Type and State columns in the session list are narrower now. See [Remote control revival and the remote/close commands](#remote-revive).
>
> 🆕 **v1.4.2 - Open a new session in Code Mode**: tick **Code Mode (experimental)** in the **New session** window to open just that session in Code Mode (your global settings are not touched). The list has a new **Mode** column (Normal / Code), and every item in the New session window now has a **?** explanation. A new session opened before you log in still gets its group, managed flag, name and remote control. See [Code Mode](#code-mode).
>
> 🆕 **v1.4.1 - Open sessions from the mobile or desktop app, desktop app sessions**: when you are away, just tell any session open in the Claude Code mobile or desktop app **"Open the my-project session with CCKit"**. The session you closed on the Mac opens and shows up in the app's list (`--open <session name>`). Sessions created in the Claude Code **desktop app** now appear in the list too. See [Open a session by name](#open-by-name) and [Desktop app sessions](#desktop-sessions).
>
> 🆕 **v1.4.0 - Notices and update alerts**: CCKit news appears right away **in the panel's Notices page, as a news popup and in a notice bar at the bottom**. Updates with major changes are **announced with a popup** when CCKit starts, and one click **installs them in place**. See [Notices](#notice) and [Update alerts](#update-alert).
> To match the Windows version, the version number **jumped from 0.3.1 to 1.4.0**.

<br>

<p align="center">
  <b>⬇️ Install - one line in Terminal</b><br>
  <code>curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh | bash</code>
</p>

<br>

<p align="center">
  <b>🗑️ Uninstall - one line in Terminal</b><br>
  <code>curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/uninstall.sh | bash</code>
</p>

<br>

<p align="center">
  macOS 12 or later &nbsp;&nbsp;·&nbsp;&nbsp; Apple Silicon · Intel &nbsp;&nbsp;·&nbsp;&nbsp; Freeware
</p>

<br>

<p align="center"><img src="docs/images/en/panel.png" width="820" alt="CCKit panel listing Claude Code sessions with state, folder and remote status"></p>
<p align="center"><sub>Illustration of the English interface with sample sessions.</sub></p>

<p align="center"><img src="docs/images/en/panel.png" width="860" alt="Control panel (dark)"></p>
<p align="center"><img src="docs/images/en/panel-light.png" width="860" alt="Control panel (light)"></p>

> CCKit is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
> The app is free to use, but the source code is not published.
>
> **About the screenshots:** the screenshots in this guide show the English interface with sample sessions. The app starts in Korean. To switch to English, open **설정** (Settings) at the left and choose **English** under **언어 / Language** at the top. The change applies right away.

---

## 🎛️ From CLI command to panel

What you used to type in the terminal, as panel buttons:

| Claude Code CLI | CCKit panel |
|---|---|
| `claude` (new session) | **＋ New session** button (folder, name, group, remote and managed options) |
| `claude --resume <id>` | **Open** on a closed session, or **Resume all** |
| `/remote-control` | The session's **Remote** toggle (a closed session can also be opened straight into remote control) |
| `/bg` (background) | **To bg** |
| `/rename` | **Double-click the title** |
| `claude agents` | Click **● Sub N** in the State column (list of subagents) |
| `claude attach <id>` | **Show view** / **Hide view** on a background session |
| `claude stop` / `rm` | **Close session** on a background session |
| Typing an image path | **⌃⇧V** (saves the clipboard image and types its path) |
| Editing `.claude/settings.local.json` by hand to give each session its own key and model | Right-click a session, then **Per-session API** |

> ℹ️ **`ccd`** is not a built-in Claude Code command. It is a **shortcut that CCKit adds** (`ccd = claude --dangerously-skip-permissions`). See [The ccd shortcut](#️-the-ccd-shortcut) below.

---

## 📥 Install

1. Open **Terminal** (Applications > Utilities > Terminal, or press ⌘+Space and search for "Terminal").
2. Paste the line below and press Enter:
   ```bash
   curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh | bash
   ```
   ```
   ▶ Downloading (arm64): https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/CCKit-mac-arm64.zip
   ▶ Unpacking
   ▶ Installing: /Applications/Claude Code Kit.app
   ▶ Launching

   ✅ Install complete - click the ✦ icon in the menu bar at the top right of the screen.
   ```
3. Click the **✦ icon in the menu bar at the top right of the screen** and choose **Control Panel**.
4. The first time you open a session, macOS asks **"Claude Code Kit wants to control Terminal"**. Click **[Allow]**.
   This is required, because opening and closing sessions, remote control and renaming all work by typing commands into the terminal.

- The app is installed in **`/Applications/Claude Code Kit.app`** (Finder > Applications). To **keep it in the Dock**, drag it from the Applications folder to the Dock.
- Running the same command again **updates CCKit to the latest version** (you can also use **Settings > Update > Update now** in the app).
- The right build for Apple Silicon (M1 and later) or Intel is chosen automatically.

> **Why a one-line install instead of a .dmg?**
> This program is **free, so it is not signed or notarized with a paid Apple Developer account.** macOS blocks apps downloaded in a browser as coming from an "unidentified developer",
> and on recent macOS versions even right-click and Open does not get past it. **Downloading with Terminal installs it without this warning.**
> A .dmg is also on the [releases page](https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest), but if you use it, after installing you have to click
> **"Open Anyway"** in **System Settings > Privacy & Security** and enter your password.

### 🧩 Check and install prerequisites

The **Prerequisites** section in Settings shows **whether Node.js, Python, Git and Claude Code are installed, their versions and whether they are the latest** at a glance, and installs or reinstalls each one with a single button.

- Programs are installed **from their official sources**. Node.js, Python and Git are installed with **Homebrew**, and Claude Code with **Anthropic's official install script**
- The latest versions are checked automatically on `nodejs.org`, `python.org`, the Git releases and npm
- If Homebrew is missing, it is installed first
- The install **runs in a Terminal window**, so you can see how far it has got. If it asks for a password, enter your Mac login password
- When the install window finishes, CCKit **measures the version again** and tells you the result (v1.4.5): newly installed, updated, or already up to date. If you reinstalled and the version did not change, it is **reported as a failure.** Close every window that uses the program (Terminal, VS Code) and install again. Homebrew may also not have the newest version yet
- Only **stable releases** count as the latest version. Pre-releases (rc, beta) are ignored

<img src="docs/images/en/settings-prereq.png" width="760" alt="Settings - Prerequisites">

> 💡 **It is fine if you do not have Claude Code yet.** One click on **[Install]** next to Claude Code in Settings > Prerequisites is all it takes.

### When a command is not recognized

On a newly set up Mac, a new terminal sometimes cannot find Git, Python or Node even after they are installed. So CCKit **runs the `Register / repair PATH` below once, automatically, on its first launch** (v1.4.5). If you install Homebrew or Claude Code later, it checks again at each launch until both are registered.

If `claude` or `node` is reported as not found, **close the terminal and open a new one.** If that does not help, click **Settings > `Register / repair PATH`**.
It registers Homebrew and `~/.local/bin` (where claude is installed) in `~/.zprofile` (the existing file is backed up first).

---

## ⭐ Features at a glance

| Feature | In one line |
|---|---|
| 🖼️ **Image paste** | `⌃⇧V` saves the clipboard image and types its path for you |
| 🗂️ **Control panel** | Open, close and manage sessions, with state colors, groups, multi-select, sorting and dark/light themes |
| 🖱️ **Right-click menu** | Everything you can do with one session (restart, remote, manage, to bg, rename and more), grouped in one menu |
| ➕ **New session** | Create a session in one step with folder, name, group, remote and managed options |
| ⚡ **Code Mode** | Open a new session in Code Mode (experimental) - on for that session only, and it stays on when you resume; the list's **Mode** column shows Normal / Code |
| 🌙 **To bg** | Send a running session to the background (the window closes, the session keeps running) |
| 📱 **Remote control** | Control this Mac's sessions from your phone or the web (claude.ai/code) |
| 🔹 **Subagents** | Click `● Sub N` in the State column to list the agents at work |
| ★ **Managed / Resume all** | Favorite sessions, restored all at once |
| 🏷️ **Groups** | Bundle sessions, for example by class or project, and filter them with tabs |
| 🗓️ **Session retention** | Check and change how long Claude Code keeps old conversations before deleting them; deleted sessions are marked `Expired` |
| 🔑 **Login check** | Check and clear API keys that block your subscription login (shell environment variables, settings.json), see your subscription login status, and start `/login` with one button |
| 🌐 **Per-session API settings** | Connect or remove an OpenRouter key (models from other companies) or an Anthropic key (Claude models) **for one folder (project) only**, locked to the registered model - your global settings are not touched |
| 🔍 **Session search** | Filter by partial match on title, folder, group or session ID within the current tab and group - the search text stays when you switch tabs |
| 🔄 **Restore after reboot** | Sessions that were open before a reboot reopen automatically when you log in |
| 🧩 **Prerequisites** | Check, install and compare versions of Node.js, Python, Git and Claude Code |
| 🔁 **Remote control revival** | A session closed with remote control on gets it back when reopened. Commands to turn on remote (`--remote`) and close a session (`--close`) |
| 📲 **Open sessions from the app** | Tell any session open in the mobile or desktop app "Open the ○○ session with CCKit", and the closed session opens and appears in the app's list (`--open <name>`) |
| 💻 **VS Code terminal sessions** | Sessions started in a VS Code (or VS Code-based) terminal get rename, remote, close, restart and image paste in place; closed sessions open again with **Open in VS Code** |
| 🖥️ **Desktop app sessions** | Claude Code desktop app sessions appear in the list, groups and Managed tab; **Switch to CLI** explains how to archive them and continue in the terminal |
| 📢 **Notices** | CCKit news in the panel's Notices page, a news popup and a notice bar at the bottom. "Don't show today", and pausing the bar (resumes after 3 days by default) |
| 🔔 **Update alerts** | Major updates (such as 1.3 to 1.4) show a popup at every start, and one click installs them. "Hide for 24 hours". CCKit stops for only a few seconds at the end of the install |
| 🌐 **Languages** | 한국어 / English / 日本語 / 中文 |

---

## ✨ Features in detail

### 🖼️ Image paste
Take a screenshot, then press **`⌃`+`⇧`+`V`** in the terminal. The image you just took is saved in **`.tmp/clipboard/` inside that session's folder**, and its path is typed into the input box for you. (A preview pops up briefly.)

- You can capture with **`⌘`+`⇧`+`4`** (saves a file; CCKit uses a screenshot file taken in the last 2 minutes) or with **`⌃`+`⌘`+`⇧`+`4`** (copies to the clipboard).

```
❯ .tmp/clipboard/clip-20260924-153824.png
```

- **Terminal.app** - in a Claude Code session tab, the path is typed right away without any extra permission. A line break is added after the path, but the message is not sent, so you can keep typing your question.
- **iTerm2** - only the path is typed, right away.
- ⌃⇧V is caught only when the terminal is the front app. In other apps it does whatever that app normally does.
- You can change the shortcut, the preview time and size, and the notification in Settings.

### 🗂️ Control panel
- **Tabs:** ★Managed / ●Open / ○Closed / ▦All / ⚙Settings / ?User Guide
- **State colors:** busy (orange), idle (green), closed (gray), background (blue)
- **Columns for each session:** Manage (★), Group, Mode (Normal/Code), Remote (●/○), Open (Close/Open/Show view/Hide view) and Action (To bg/Delete/Close). You can also select several sessions (⌘-click or ⇧-click) and act on all of them at once
- **Click the Folder column** to open that folder in Finder
- **Double-click:** the Title column renames the session; the State, Type and Started columns open the details
- The **All** tab shows open and closed sessions together (open or delete closed sessions, clean up empty sessions)
- **Session search** - the search box right below the row of group tabs. A session is shown if any of its title, folder, group or session ID contains the text (case is ignored, and filtering starts when you stop typing for 0.25 seconds). It filters **only within the current tab and the selected group**, and the search text stays when you switch tabs from the left menu. Clear it with `Esc` or **Clear**.

<img src="docs/images/en/session-search.png" width="860" alt="Session search - the search box below the group tabs">

<img src="docs/images/en/all-sessions.png" width="860" alt="All sessions">

### 🖱️ Right-click menu
**Right-click** a session row to see everything you can do with that session, grouped by kind. Only the items that fit its current state appear (**Remote off** when remote control is on, **Remove from Managed** for a managed session).

- **Info** - Session details, Copy session ID
- **Navigate** - Bring terminal window to front, Open folder, Rename
- **Group** - Assign group · **Per-session API `[what is applied now]`** (see [below](#-per-session-api-settings---a-different-key-and-model-for-each-session-folder))
- **Change state** - Restart session (close and reopen right away) · Remote on/off · Add to / Remove from Managed · To bg
- **Close/Delete** - kept apart at the bottom

<img src="docs/images/en/context-menu.png" width="860" alt="Session right-click menu">

### ➕ New session
Click **`＋ New session`** at the bottom, then pick a folder and set the session name, group, **Remote connect** and Add to managed sessions. The "Do you trust this folder?" prompt for a new folder is answered for you.
If you tick Remote connect, remote control is turned on as soon as the session starts, and CCKit tells you if anything could not be applied.
If you pick a **Per-session API profile**, it is applied to the folder before the session opens, so the session starts with that model from the beginning (the default is none, which uses your Claude subscription or the Claude API you set up on this Mac).

<img src="docs/images/en/new-session.png" width="860" alt="New session">

Each item title in the New session window has a purple **?**. Hover over it to see what that item does.
**Even if you open a new session before you log in**, the group, managed flag, name and remote control you chose are not lost. If the session does not show up yet, CCKit remembers your choices for 30 minutes and applies them when the session appears after you log in.

<a id="code-mode"></a>
### ⚡ Open a new session in Code Mode (v1.4.2)
Tick **Code Mode (experimental)** in the **New session** window to open just that session in Code Mode.

<img src="docs/images/en/codemode-2-new-session.png" width="860" alt="New session - Code Mode">

Code Mode is an experimental Claude Code feature (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`). Normally Claude calls tools one at a time and asks again after every result. In Code Mode it writes one piece of code that makes several tool calls and runs it in one go. Fewer round trips can mean fewer tokens.
👉 Experiment results: [Claude Code Code Mode - does turning it on make your limit last longer? The same task compared three times each way](https://claudecodelab.tistory.com/32) (in Korean)

- **It is on for this session only.** Your global `~/.claude/settings.json` is not touched; the setting is passed only when the session opens, with `claude --settings <code-mode.json>` (the file is in `~/Library/Application Support/CCKit/`). Other sessions stay in normal mode.
- **Resuming uses Code Mode too.** A session started in Code Mode can only be resumed with Code Mode on. CCKit remembers the session and automatically adds the same setting when you open it, restart it, resume all managed sessions, restore after a reboot, or use `--open`.
- CCKit answers "Yes" to the **confirmation question that appears the first time** (`Yes, turn on Code Mode`).
- Ticking it **turns off Remote connect and locks it**, because Code Mode turns off remote control, Claude in Chrome and computer use.
- Requirement: Claude Code **2.1.323 or later**. If you are not logged in or your organization settings cannot be read, Claude Code shows "Code Mode isn't available" and starts in normal mode. CCKit sees that screen and sets the session's mode in the list back to **Normal** (it is also resumed in normal mode).

**The Mode column in the session list** - each row shows **Normal** (gray) or **Code** (purple). Hover over the **Mode** header or a **Code** pill to see how the two modes differ. The mode can only be chosen when you create a session. The rarely used **New win** column was removed from the list (values you already turned on are kept).

<img src="docs/images/en/codemode-1-list.png" width="860" alt="Mode column - Normal / Code">

### 🌙 To bg
Sends a running session to the background. The terminal window closes, but the session keeps running. A `[MMddHHmm]` timestamp is added in front of its name, and if remote control was on, the background session takes it over.
Use **Show view** to see it again at any time. **Hide view** closes only the window, and the session keeps running.

### 📱 Remote control - control this Mac from your phone or the web
Turn on a session's **Remote** and CCKit runs `/remote-control`, so you can see and control that session from **claude.ai/code or the Claude Code mobile app**.

1. Click the session's **Remote ○** in the panel.
2. A notification says that remote control is on.
3. The panel shows **● On**.
4. **Control the session from claude.ai/code (web or app).**

- The consent question claude asks the first time you turn it on is answered for you.
- Clicking Remote on a **closed session** opens the session and turns on remote control right away.
- On and off are shown according to the session's actual state.
- If you turn on **Prevent sleep** in Settings, the connection is not cut when the Mac would go to sleep, and **Keep remote alive when idle** reconnects sessions that have been idle for a long time.
- If there is **unsent text in the input box**, CCKit does not type the command (so the two do not get mixed and sent) and tells you instead.

### 🔹 Subagents
When a session runs Task/Agent, its State column shows **`● Sub N`** (from v1.4.3. Hover to see "busy - Subagents: N working"). Click it to see a popup with the subagents at work (it disappears when they finish).

<img src="docs/images/en/agents.png" width="860" alt="Subagents">

### ★ Managed sessions / Resume all · 🏷️ Groups
Add the sessions you use often to **Manage (★ gold star)** and they stay in the Managed tab after they close. One click on **`Resume all`** reopens all of them in their folders, conversations included.

<img src="docs/images/en/managed.png" width="860" alt="Managed sessions">

Bundle sessions with **groups** (`＋ Group`, or click the Group column) and filter them with the tabs at the top. Drag tabs to reorder them, and right-click a tab to rename or delete it.

<img src="docs/images/en/groups.png" width="860" alt="Filtering by group">

### 🗓️ Session retention and Expired
Claude Code **deletes the conversation files of sessions older than its retention period (30 days by default) by itself.** This is why a managed session may one day refuse to open, saying there is "no conversation". CCKit shows you which case it is and lets you change the retention period right away.

- In the **Closed, All and Managed** tabs, the State column of a managed session whose conversation file is gone is shown in red.
  - **Expired** - Claude Code deleted it because the retention period passed. Click it to jump to the retention setting in Settings.
  - **No conversation** - it disappeared outside CCKit, regardless of the retention period. If the folder is gone too, the Folder column is shown in red as well.
- The State column of a closed session shows **when it was closed** (`Closed 10-27 12:53`), and closed sessions are sorted with the most recently closed first.

<img src="docs/images/en/expired-closed.png" width="860" alt="Closed sessions - Expired and No conversation">

- The Managed tab shows the same labels. The **`Session retention 30 days`** box at the bottom left is the current retention period; click it to go to Settings.

<img src="docs/images/en/expired-managed.png" width="860" alt="Managed sessions - Expired and No conversation">

- When you change the number of days in **Settings > Session retention (Claude Code)**, it is saved right away to `cleanupPeriodDays` in `~/.claude/settings.json`. Other settings are left as they are.
- Raising the number of days only prevents **future** deletions. Conversations that were already deleted cannot be brought back, so they stay marked `Expired`.

<img src="docs/images/en/retention-setting.png" width="860" alt="Settings - Session retention">

### 🔑 Login check - when the subscription login does not work
If you once set `ANTHROPIC_API_KEY` and then log in with your subscription (Claude.ai), **Claude Code uses the key first.** If that key has expired or is invalid, the login keeps failing no matter how many times you log in. The **Login Check** page in the left menu (with a link to [platform.claude.com](https://platform.claude.com), where you get keys, next to the **Anthropic API key settings** title at the top) shows where the key is left and lets you clear it right away.

- The three places where a key can be set are shown **on separate lines** (in order of priority). Not set is shown in green and set in orange, and keys are masked so that only the beginning and end are visible.
  - **OS environment variable** - `export ANTHROPIC_API_KEY=…` in your shell config files (`~/.zshrc`, `~/.zprofile`, `~/.bash_profile` and so on) and `launchctl setenv`. It also shows which file and which line.
    **Clear** first backs up that file (`.cckit-backup-date`), then comments the line out instead of deleting it. Terminals that are already open keep the key, so the change applies from new terminals.
  - **settings.json env** - `env.ANTHROPIC_API_KEY` in `~/.claude/settings.json`. Enter a key in the box and click **Save**; it applies from newly opened sessions.
  - **settings.json apiKeyHelper** - saved in the form `"apiKeyHelper": "echo key"`. It applies **right away**, without reopening sessions.
- Save and Clear change **only that one key** in settings.json and leave every other setting alone. If the file is broken, it is not overwritten. Clear asks for confirmation once.
- After saving, a notice with a progress bar tells you **where the key was saved and when it takes effect**.

<img src="docs/images/en/login-check.png" width="860" alt="Login check - an old key left in a shell config file"><br>
<img src="docs/images/en/login-save.png" width="860" alt="Login check - notice after saving">

- **Subscription (Claude.ai) login status** - shows Logged in / Login expired / Not logged in, with the account, organization and plan. Claude Code on the Mac keeps its login in the Keychain, so CCKit checks it with `claude auth status` (CCKit does not read secrets from the Keychain).
- **Start subscription login (runs /login in a new terminal)** - opens claude in a new Terminal window and types `/login` for you. Choose the login method (1 = subscription account), complete the browser authentication and pick your team yourself in that window.
  When the login finishes, **that temporary window closes by itself within a few seconds**, and it does not stay in the session list.

### 🌐 Per-session API settings - a different key and model for each session (folder)
Give each session its own API key and model. There are two kinds of forms.

| Kind | Get a key at | Key | Models |
|---|---|---|---|
| **OpenRouter API key profile** | [openrouter.ai](https://openrouter.ai) | `sk-or-v1-...` (credits required) | Models from other companies - for example `openai/gpt-5.6-luna` (about 470 of them) |
| **Anthropic API key profile** | [platform.claude.com](https://platform.claude.com) | `sk-ant-...` | Claude models - `claude-opus-5-5` · `claude-sonnet-5-5` · `claude-haiku-5-5` · `claude-fable-5-2` |

It is **always applied per folder (project) only.** CCKit writes only to `.claude/settings.local.json` in that session's folder and **never touches the global `~/.claude/settings.json` or OS environment variables (`~/.zshrc` and so on).** Other projects keep working the way they did (subscription, or the API key set up on this Mac).
OpenAI and Google keys are not included, because they cannot connect to Claude Code without a proxy. Use GPT and Gemini models through an OpenRouter key as well.

**How to use it**
1. In **Per-session API** in the left menu, enter a **name, model and API key** in the form for the kind you want, and click **Add**.
   - The **model** box **finds a model from part of its name** (OpenRouter = OpenRouter's public model list, Anthropic = the 4 Claude models; case is ignored and text in the middle of a name works too). Choose with the up and down arrow keys and confirm with `Enter`. `Esc` closes the list.
   - Common mistakes are caught with a question before saving: a key that does not start with `sk-or-` or a model that is not in the list in the OpenRouter form, and a key that does not start with `sk-ant-` or a model that does not start with `claude-` in the Anthropic form.
2. Both kinds go into one **Profiles** list below (# · Type · Name · Model · Endpoint). **Edit** loads a profile into the form for its kind. Make your changes, then click **Save**. Profiles are matched by number (#), so the same profile is updated even if you rename it.
   **When you change the key or model, folders that use that profile are updated with the new values too.**
3. In the session list, **right-click** a session, then choose a profile under **Per-session API `[what is applied now]`**. The one in use gets a ✓.
   - For a session you are about to create, choose it in the **Per-session API profile** box in the **＋ New session** window (remote control is not available, so Remote connect is unticked for you).
4. If a session is **open** in that folder, CCKit asks "Restart them now? (The conversation continues.)". Click **Yes** to close the session and reopen it with `--resume`, continuing with the new model right away.
5. To remove it, right-click > Per-session API > **None (use Claude subscription)**. The text in parentheses is this Mac's default authentication. If there is an API key (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper`) in a shell environment variable or in `~/.claude/settings.json`, it shows **(use Claude API)** instead.
   Click a row in the Profiles list to see the **sessions that use that profile** in the table below, where **Remove from selected session** also removes it.

<img src="docs/images/en/thirdparty-tab.png" width="860" alt="Per-session API settings - OpenRouter and Anthropic forms, partial-match model search, profile list"><br>
<img src="docs/images/en/thirdparty-anthropic.png" width="860" alt="Anthropic model autocomplete and Good to know"><br>
<img src="docs/images/en/thirdparty-menu.png" width="860" alt="Session right-click - Per-session API [Luna 5.6]"><br>
<img src="docs/images/en/thirdparty-submenu.png" width="860" alt="Submenu - None (use Claude subscription), with a check on the profile in use"><br>
<img src="docs/images/en/thirdparty-new.png" width="860" alt="New session - choosing a per-session API profile">

**What is actually written** (`<session folder>/.claude/settings.local.json`)

OpenRouter - [the official OpenRouter way to connect Claude Code](https://openrouter.ai/docs/guides/coding-agents/claude-code-integration):
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-...",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "openai/gpt-5.6-luna",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "openai/gpt-5.6-luna",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "openai/gpt-5.6-luna"
  },
  "model": "openai/gpt-5.6-luna",
  "availableModels": ["openai/gpt-5.6-luna"],
  "enforceAvailableModels": true
}
```
Anthropic:
```json
{
  "env": {
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_MODEL": "claude-sonnet-5-5"
  },
  "apiKeyHelper": "echo sk-ant-...",
  "model": "claude-sonnet-5-5",
  "availableModels": ["claude-sonnet-5-5"],
  "enforceAvailableModels": true
}
```
- Only the **short OpenRouter address `https://openrouter.ai/api`** is written. Claude Code adds `/v1/messages` itself (the full address gives a 404). The Endpoint column in the table shows the address that is actually called.
- `ANTHROPIC_API_KEY` is **set explicitly to an empty value**, so a key left somewhere else (such as a shell environment variable) is not used first.
- **An Anthropic key is passed through `apiKeyHelper`, not `ANTHROPIC_API_KEY`.** With `ANTHROPIC_API_KEY`, the session asks "Detected a custom API key… use this API key?" at the start, and if you choose No once, the key goes on a rejected list and from then on sessions in that folder **silently run on your subscription**. `apiKeyHelper` opens with the key right away without asking. This value runs as a shell command, so the key may contain only letters, digits, `-`, `_` and `.`.
- **Model lock** - with `model`, `availableModels` and `enforceAvailableModels`, sessions **open only with the registered model**, and in that folder `/model` or `--model` cannot change it (`Model '…' is not available. Your organization restricts model selection.`). Without the lock, switching with `/model` also had the side effect of saving the model in the global `~/.claude/settings.json`.
- Each time a profile is applied, **the values written before (the 7 `ANTHROPIC_*` entries in env, the 3 lock entries and an `echo sk-…` apiKeyHelper written by CCKit) are removed first** and then written again, so nothing is left over when you switch between OpenRouter and Anthropic. Removing a profile also removes only these, and **other settings, other env entries and an apiKeyHelper you wrote yourself are left as they are**. If the file is broken, it is not overwritten.
- If there are values you wrote by hand outside the profiles, the menu shows `[set manually (model)]` and a gray checked line.

**Automatic model correction when resuming** - when you resume a session (`--resume`), Claude Code uses **the model of the last reply in the conversation history as is**. So if you remove a profile and simply resume, `openai/gpt-5.6-luna` is still there and you get the error "There's an issue with the selected model". When resuming, CCKit compares the model in the history with the folder's current setting and opens the session to match.
- If the folder has a setting and the history model is different: `--model <profile model>`
- If the folder has no setting but the history model is an OpenRouter ID (contains `/`): `--model default` (the default Claude model)
- Otherwise, nothing is changed

**Key security** - the key is written as plain text in that folder's `settings.local.json`. **If the folder is a git repository and `.gitignore` has no `.claude/settings.local.json` line, CCKit adds it automatically** so the key is not committed. Profiles (including keys) are stored in `~/Library/Application Support/CCKit/thirdparty.json`.

**Limitations to know**
- Sessions connected with a key **cannot use claude.ai account features (Artifacts, Docs, remote control, connectors)**. `/remote-control` shows `Unknown command`. **The same goes for Anthropic API keys.** Local skills and file work still work.
- **OpenAI keys (`sk-proj-...`) cannot be used.** Claude Code calls an Anthropic-style address (`/v1/messages`), and `api.openai.com` has no such address, so you get a 404. An OpenAI key on the OpenRouter address gives a 401. The same applies to Google.
- The warning `⚠ claude.ai connectors are disabled because ANTHROPIC_API_KEY or another auth…` below a session connected with a key is **normal**. It only tells you that the claude.ai features above are not available; conversations and file work still work.
- An Anthropic key is **applied right away without the approval question** (because it is passed through `apiKeyHelper`; see above). If the first screen shows something like `Sonnet 5.5 · API Usage Billing`, the session is running on the key.
- **An Anthropic key itself has no list of allowed models.** CCKit's model lock applies only in that folder, so if the key is used elsewhere, any model can be used. If you hand out keys, for example for a class, **create a separate workspace for the class in the [Claude Console](https://platform.claude.com), set a spend limit on it** and create the keys in that workspace (the default workspace does not allow a spend limit).
- The setting is **per folder**, so every session opened in that folder uses the same model. Usage is charged to your OpenRouter credits or Anthropic Console usage.

<a id="desktop-app"></a><a id="desktop-sessions"></a>
### 🖥️ Claude Code desktop app sessions (v1.4.1)

Sessions run by the Claude Code **desktop app** (Claude.app) also appear in the list. The Type column shows **App** (hover to see "Desktop app - a session opened in the Claude Code desktop app").

<img src="docs/images/en/desktop-1-list.png" width="860" alt="Desktop app sessions">

- In CCKit you can only **set the group and Manage (★)** for them (these are CCKit labels only and do not affect the desktop app).
- These sessions have no terminal window, so Rename, Remote, To bg, Close, the right-click menu and Open selected / Close selected are disabled. Clicking them shows an explanation.
- **Switch to CLI** explains how to move the session to the terminal. In the desktop app's left list, click "…" then "Archive" for that session. It becomes "Closed" in CCKit's list, and **Open** continues the same conversation in the terminal (CLI).

<img src="docs/images/en/desktop-2-cli.png" width="560" alt="Switch to CLI explanation">

> Opening a session in the terminal while the desktop app has it open would leave the two out of sync, so this is blocked. CCKit does not touch the desktop app's files.

<a id="open-by-name"></a>
### 📲 Open sessions from the mobile or desktop app (v1.4.1)

When you work from the Claude Code mobile or desktop app away from your Mac, sessions you closed on the Mac are not in the app's list, so you could not continue them. Now you just ask **any session that is open in the app** to open it with CCKit.

```
Open the my-project session with CCKit
```

Claude Code runs the command below on your Mac, and CCKit opens the session exactly like the panel's **Open** button. If remote control is on by default in your Claude Code, the session turns on remote control and **appears in the app's list**. Tap it to continue.

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --open my-project
```

| What you give | How the session is found |
|---|---|
| Session name | The session whose **name** in the list matches character for character |
| Session ID | The first few characters of the session ID (for example `b0d5caab`) - when several sessions share a name |

The result is shown as a notification.

| Situation | What CCKit does |
|---|---|
| Closed session | Opens it on the Mac; remote control turns on and it appears in the app's list |
| Session already open | Does not open it again; brings its terminal window to the front |
| Several sessions with the same name | Does not open anything - ask again with the session ID |
| Not found, folder missing, or a desktop app session | Does not open anything and tells you why |

- **Remote control is not available in the desktop app's Claude Code mode.** If you ask from that mode, the session opens on the Mac but does not appear in the desktop app's list. To continue from the app's list, ask from the mobile app or claude.ai/code.
- CCKit must be **running** on the Mac (✦ in the menu bar). If it is not, the command starts CCKit and opens the session.
- On the Mac, calling it with `open -a … --args` does not pass the name to a CCKit that is already running. Call the executable directly, as shown above.
- Renaming sessions in the panel to something easy to say makes this easier.

<a id="remote-revive"></a>
### 🔁 Remote control revival and the remote/close commands (v1.4.3)

**Remote control revival** - reopen a session that you closed with remote control on, and remote control turns on again.

Recent Claude Code versions often reopen a closed session without reattaching remote control. Even a session that used remote control before opens with it off if it is not on Claude Code's own remote list. CCKit checks the session's conversation history to see **whether remote control was on at the end**. If the session opened with it off, CCKit waits until the session is waiting for input and enters `/remote-control` for you. It usually turns on about 20 seconds after opening.

- If Claude Code reattaches remote control by itself, CCKit does nothing. Once it has been turned on, Claude Code reattaches it by itself from then on.
- If you are typing something in the input box, CCKit does not enter the command and does not erase your text. If the screen changed just before entering it (because you typed something in the meantime), CCKit does not enter it and waits again.
- If the session is working, or a question such as folder trust is on screen, CCKit does not enter it.
- Sessions where you turned remote control off yourself at the end, Code Mode sessions and per-session API sessions are left alone.
- It works the same for sessions opened from the panel, Resume all for managed sessions, restore after reboot, or directly in a terminal. CCKit must be running, and sessions that were already running when CCKit started are left alone.
- It works in both Terminal and iTerm2.

**Turn on remote control with a command** - tell any session open in the app "Turn on remote for the my-project session with CCKit", and Claude Code runs this on your Mac:

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --remote my-project
```

| Situation | What CCKit does |
|---|---|
| Session is open | Turns on remote control only |
| Session is closed | Opens it, then turns on remote control |
| Remote control is already on | Leaves it and tells you |
| Text is being typed in the input box | Does not erase it; leaves remote off and tells you |
| Session is working or waiting for an answer to a question | Tells you it could not turn it on |
| Background, Code Mode or per-session API session | Does not turn it on and tells you why |

**Close a session with a command** - "Close the my-project session with CCKit" runs:

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --close my-project
```

- The session is closed **only when it is idle and nothing is being typed in its input box**. If it is working or has text being typed, it is left open and you are told why.
- Background sessions and desktop app sessions are not closed by this command. Close them from the panel or the app.
- Sessions are found the same way as with `--open` (name or session ID), including what happens when names are shared. The result is shown as a notification.

> **A Mac caveat** - after a reply, Claude Code sometimes shows a suggested next prompt in grey text in the input box. Terminals on the Mac do not report text colors, so CCKit cannot tell this suggestion apart from text you typed yourself. So when a suggestion is showing, CCKit treats it as text being typed and **does not close the session** (and does not turn on remote control either). When in doubt, CCKit chooses not to act. In that case, close the session from the panel.

<a id="vscode"></a>
### 💻 VS Code terminal sessions (v1.4.5)

If you start `claude` in a terminal inside VS Code, you can do the same things as with a Terminal session. VS Code-based editors such as Cursor, Windsurf and VSCodium work the same way. The Type column shows `fg`; hover over it to see that it is a session opened in a VS Code terminal.

<img src="docs/images/en/vscode-menu.png" width="560" alt="Right-click menu of a VS Code session">

| Feature | For a VS Code session |
|---|---|
| Rename, remote on and off | Typed into that VS Code terminal, in place |
| Close | Ends the session and **closes its terminal tab too.** If something else is running in that tab, the tab is kept |
| Restart | Closes it and opens it again in **the same editor** (a Cursor session reopens in Cursor) |
| Image paste `⌃⇧V` | Over a VS Code terminal, the path goes into that terminal. Over the editor, the shortcut is passed back to VS Code |
| To bg, Bring terminal window to front | Not available (a VS Code terminal has no window of its own to bring up) |

<img src="docs/images/vscode-remote.png" width="760" alt="Remote control turned on in a VS Code terminal">

**Open a closed session in VS Code** - right-click a session in the Closed list and choose **Open in VS Code**. CCKit opens that folder in VS Code and continues the conversation in a new terminal. If VS Code was restarted and brought back an empty terminal, CCKit uses that terminal instead of making a new one.

<img src="docs/images/en/vscode-open.png" width="560" alt="Open in VS Code in the closed-session menu">

<img src="docs/images/vscode-reopen.png" width="760" alt="Session continued in a VS Code terminal">

<img src="docs/images/vscode-paste.png" width="760" alt="Image pasted into a VS Code terminal">

- The first time, CCKit installs a small extension, **CCKit Bridge**, into VS Code. On a Mac no other program can type into a VS Code terminal, so CCKit finds the terminal and sends commands through this extension. The extension only exchanges files on this Mac and does not connect to the internet.
- If CCKit cannot reach the extension, you see "Couldn't connect to VS Code". Close and reopen that VS Code window, or check that **CCKit Bridge** is enabled in the Extensions list.
- CCKit does not simulate key presses, so nothing goes into another window or tab, and the app you are using does not change.
- If you have unsent text in the input box, no command is typed (same as Terminal sessions).
- Image paste checks whether the mouse is over a terminal, so over the editor the shortcut may reach VS Code a second or two late.

<a id="notice"></a>
### 📢 Notices - news popup and notice bar

CCKit news and update announcements are posted on the [CCKit news board at hull.kr](https://hull.kr/cckit_), and CCKit fetches and shows them for you. It is the same board as for the Windows version. Posts are written in Korean (the screenshots below use sample posts).

**1) Notices page** - the **Notices** menu at the left of the panel. Each post shows its **Type** (Notice or News) and **State** (New or Read). Click a title to open the post in your browser. Unread posts add a count to the menu, such as `Notices (2)`.

<img src="docs/images/en/notice-1-page.png" width="860" alt="Notices page">

**2) News popup** - when there are new posts, a popup tells you as the panel opens.

<img src="docs/images/en/notice-2-popup.png" width="560" alt="News popup">

| Button | What it does |
|---|---|
| **View notices** | Opens the Notices page and the post in your browser; that post is not shown again |
| **Don't show today** | The posts shown now are not shown again, even the next day (only posts added later trigger the popup again) |
| **Close** | You will be reminded the next time the panel opens |

**3) Notice bar** - the titles and a preview of posts pinned as "Notice" on the board appear at the very bottom of the panel. With several posts, it scrolls up every 4 seconds. Hover to pause it, and click to open the post.

<img src="docs/images/en/notice-3-ticker.png" width="860" alt="Notice bar">

- The **⏸ pause** button next to `Notice` stops the scrolling. After the number of days you set (**3 days** by default), it starts again on its own.
- The **⚙ gear** next to it jumps straight to the Notices section of Settings, where you can change the number of days as you like.

<img src="docs/images/en/notice-4-settings.png" width="860" alt="Settings - Notices">

> If you are offline or the board cannot be read, CCKit runs as usual. The Notices page shows the last list it received. Private posts on the board never appear in the list, the popup or the bar.

<a id="update-alert"></a>
### 🔔 Update alerts

When an **update with major changes** comes out (a version where the first or middle number goes up, such as 1.3 to 1.4), CCKit shows a popup every time it starts.

<img src="docs/images/en/update-1-popup.png" width="560" alt="Update popup">

| Button | What it does |
|---|---|
| **Update now** | Downloads and installs it right away |
| **Later** | Keeps using the current version (you will be reminded at the next start) |
| **Hide for 24 hours** | No alerts for a day (if an even newer version comes out in that time, you are told right away) |

After **Update now**, the Settings screen shows the download progress (amount downloaded and speed), then the install progress.

<img src="docs/images/en/update-2-progress.png" width="860" alt="Update - download progress"><br>
<img src="docs/images/en/update-3-install.png" width="860" alt="Update - install progress">

- During the install, CCKit **keeps running** while it unpacks the new app into a folder next to the old one, and stops **only briefly at the end** (it quits the old app, swaps in the new one, then launches it) before starting again as the new version.
- When it starts again, **the panel opens right away** with a notification such as "Updated to v1.4.0." (a menu bar app that only brings back its icon would look as if it had quit).

<img src="docs/images/en/update-4-done.png" width="860" alt="Panel after the update">

- Small fixes (versions where only the last number goes up, such as 1.4.0 to 1.4.1) show only a notification, without a popup. Updating is up to you.
- In the Update section of Settings you can check your version and turn new-version alerts and automatic install on or off.

### 📋 Details · ⚙ Settings · Menu bar

<img src="docs/images/en/detail.png" width="860" alt="Session details"><br>
<img src="docs/images/en/settings.png" width="860" alt="Settings - language, image paste, terminal"><br>
<img src="docs/images/en/settings-remote-update.png" width="860" alt="Settings - session restore, remote control, update">

- **Session details** (double-click the State column): view and copy the path and session ID, open the folder, change the group, plus every action for that session
- **Settings:** language (Korean/English/Japanese/Chinese) · light/dark · image paste (shortcut, preview, notification) · terminal (Terminal.app / iTerm2, tab mode) ·
  launch at login / restore at login · ccd · prevent sleep · keep remote alive when idle · auto-resume of the paused notice bar (days) · update (alerts / auto-install) · prerequisites · reset all
- **Menu bar ✦ menu:**
  ```
  Control Panel
  ──────────
  Resume session  ▸  (list of managed sessions · Resume managed sessions · Save current session to managed · Remove from managed)
  Open            ▸  (click one to bring its terminal window to the front)
  ──────────
  Settings · User Guide · Check for updates · Restart
  ──────────
  Quit
  ```

### 📖 User Guide
Open **? User Guide** at the left of the panel (or menu bar > User Guide) to read the guide in 4 languages.

<img src="docs/images/en/guide.png" width="860" alt="User Guide">

### 🔄 Restore after reboot
Turn this on in Settings and **the sessions that were open just before a reboot reopen automatically when you log in**. (CCKit is added to your login items automatically.)

### ⌨️ The ccd shortcut
```
ccd = claude --dangerously-skip-permissions
```
Type `ccd` in any folder and Claude Code starts right away **with permission prompts skipped (bypass permissions on)**.

```
$ ccd
 ▐▛███▜▌   Claude Code
 ...
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

Install or remove it with the **Settings > Session restore > `Use the ccd command`** checkbox (`~/.local/bin/ccd`).

> ⚠️ **This setting is on by default.** While it is on, not only the `ccd` command but **every session CCKit opens** runs with `--dangerously-skip-permissions`. Claude Code will run commands and edit files without asking, so use it only in folders where you accept that risk. To be asked every time, clear this checkbox.

---

## 📋 Requirements
- **macOS 12 or later** (Apple Silicon · Intel)
- **Terminal.app** (default) or **iTerm2**
- **Claude Code CLI** - if it is missing, install it from Settings > Prerequisites
- Remote control requires logging in with a Claude subscription account (Pro, Max, Team or Enterprise)

## 🗑️ Uninstall
```bash
curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/uninstall.sh | bash
```
- What it removes: the app, CCKit's settings and data (`~/Library/Application Support/CCKit`), the login item, the `ccd` command CCKit created, and this app's macOS permission records
- Sessions and conversation history (`~/.claude`) belong to Claude Code, so they are **not touched.**

## 📄 License / Credits
- **Made by:** [hull.kr](https://hull.kr) · **Contact:** kimkap10@gmail.com
- **Freeware** - free to download and use. The app is not signed or notarized with an Apple Developer account.
- © 2026 hull.kr
