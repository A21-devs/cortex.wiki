# FAQ

**Does Cortex work on macOS or Linux?**
The plugin is desktop-only and is built and tested on Windows. Cortex Desktop is Windows only for now. If you try the plugin elsewhere, please [open an issue](https://github.com/A21-devs/cortex/issues/new/choose) with what happened.

**Is it in Obsidian's Community plugins browser?**
Not yet. Install it from the [latest release](https://github.com/A21-devs/cortex/releases/latest) zip, see [Installing](Installing).

**Will it slow Obsidian down?**
Loading the plugin only registers its view, commands and settings. Indexing runs in idle time, and the 3D part only loads when you first open the Cortex tab. Imports run in a separate Node process when Node 20 or newer is installed, and inside Obsidian (slower) when it isn't. The screenshots in the README are from a vault of about 27,000 notes.

**How much does it cost?**
Cortex is free and MIT-licensed. The agents use whatever engine you pick. With Claude Code they run on your existing Claude plan and pause by default at 70% of its 5-hour and weekly windows. A local model costs nothing. With **No model (plain rules)** nothing is sent anywhere, and Cortex still imports, draws and roughly files everything.

**Do I need Claude Code?**
Only for the default agent engine and Ask. You can use a local model (Ollama, LM Studio) or the Codex CLI instead, or no model at all (plain rules).

**Can it change or delete my notes?**
No. Cortex copies text and never rewrites or deletes existing notes. Machine-written notes go in `wiki/derived/` and are always marked as machine-written. See [Privacy and safety](Privacy-and-safety).

**An agent got something wrong. Can I fix it?**
Yes. Reject or change it in **Checks**, and the agents follow your answer from then on. Every change also has Undo, and nothing is ever deleted.

**My vault is in OneDrive. Is that OK?**
Yes. Cortex's copies in `.raw/` will sync with it. If OneDrive makes a conflict copy of one of Cortex's files, the Sources page shows it under Needs attention and Cortex ignores it until you choose. Build Cortex from source outside synced folders, though.

**What is the sample record?**
A made-up record for trying Cortex without your own data. Open it with **Explore the sample record** on the empty Cortex tab, or **Sample record** in the More menu. It changes nothing.

**Windows says the app is unsafe.**
Cortex Desktop isn't code-signed yet, so SmartScreen warns the first time. Click **More info › Run anyway**. The zip is built by the public Release workflow from the tagged code.

**How do I report a bug?**
Use the [bug report form](https://github.com/A21-devs/cortex/issues/new/choose). Leave out note titles, file paths and anything personal from logs.
