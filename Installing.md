# Installing

Everything is on the [latest release](https://github.com/A21-devs/cortex/releases/latest) page.

## The Obsidian plugin

Needs Obsidian 1.12 or newer on desktop. Cortex is built and tested on Windows.

1. Download `cortex-<version>.zip`.
2. Unzip it into your vault's `.obsidian/plugins/` folder. The zip already has a `cortex` folder inside, so you should end up with `.obsidian/plugins/cortex/main.js`, `manifest.json`, `styles.css` and `cortex-runner.js`. If you use Windows' **Extract All**, change the destination box so it ends in `.obsidian\plugins`; by default it adds a `cortex-<version>` folder and Obsidian won't find the plugin.
3. Reload Obsidian and open **Settings › Community plugins**. If it asks, choose **Turn on community plugins** first, then switch Cortex on.
4. Click the Cortex icon in the left ribbon (Open Cortex).

The release also has `main.js`, `manifest.json` and `styles.css` on their own, for tools that install plugins from GitHub releases. Those three don't include `cortex-runner.js`, which imports and the agents need, so the zip is the better choice.

### Updating

Cortex isn't in Obsidian's Community plugins browser yet. To update, download the new zip and unzip it over the old `cortex` folder, then reload Obsidian. Your record and settings are kept. Run **Cortex: Check for updates** from the command palette to see if a new version is out. It sends one request to GitHub, and only when you run it.

## Cortex Desktop

A full-window app for Windows 10 and 11 (x64) that runs the same code outside Obsidian.

**With the installer (easiest)**

1. Download `Cortex-Setup-<version>.exe` (about 120 MB) from the [latest release](https://github.com/A21-devs/cortex/releases/latest).
2. Run it. It installs for your Windows user only, so no admin is needed, and you can pick the folder. It adds Cortex to the Start menu and the desktop.
3. To remove it later: Settings › Apps › Cortex › Uninstall. Your vault and Cortex's settings in `%APPDATA%\Cortex` are left alone.

**Without installing**

1. Download `Cortex-Desktop-<version>-win-x64.zip`.
2. Unzip it anywhere (about 165 MB) and run `Cortex.exe` from the `Cortex-win32-x64` folder inside. Extract All puts that in one more folder named after the zip.

**Either way:** it opens the `Obsidian Vault` folder in your Documents if that is a vault. Otherwise it asks you to choose your vault folder. You can change it later in Settings › Cortex Desktop.

The app isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info › Run anyway**.

Cortex Desktop uses the same record, runner and settings format as the plugin, so whatever the plugin already imported shows up. It never writes into your vault except Cortex's own files. Its settings live in `%APPDATA%\Cortex\vaults\<vault>\data.json`.

## What the agents and Ask need

Importing and drawing work with nothing else installed. Summaries, maps and Ask need a model. Pick one in **Settings › Agents**:

| Engine | What you need |
|---|---|
| Claude Code (default) | [Claude Code](https://claude.com/claude-code) installed and signed in. Cortex runs it headless with no tools and stores no key. |
| A model on this computer | Ollama, or any server with an OpenAI-style API such as LM Studio. Only loopback addresses are allowed unless you tick "Allow a network address". |
| Codex CLI | The Codex CLI signed in with your own OpenAI account. |
| No model (plain rules) | Nothing. Cortex files your record with simple rules on your computer: a project from the folder, topic words, a guess at the kind of talk and a list of titles per project. No summaries or Ask, nothing sent anywhere. A model replaces these labels as soon as you pick one. |

## Node.js (optional)

Imports run in their own Node process when Node 20 or newer is installed. Without Node they run inside Obsidian, which is slower. If Cortex can't find Node, set its path in Settings › Advanced.
