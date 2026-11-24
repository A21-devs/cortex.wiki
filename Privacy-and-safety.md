# Privacy and safety

Cortex is built around one rule: your words are the ground truth. It reads a lot, so here is exactly what it does with it.

## Your notes are never edited

- Cortex never rewrites or deletes existing notes.
- It never runs git commands in your vault.
- It never touches other plugins' folders, `graph.json`, your vault's own scripts, Claude Code's settings or your vault's root `.gitignore`.
- Its own files go in `.raw/` (copied text), `wiki/derived/` (machine notes) and `.vault-meta/cortex/`. Nothing it writes is committed to git.

## Machine words always look different

Anything a model wrote is stored separately from your words and drawn differently: a dotted rule, a dashed chip and a hollow marker, where your words get a solid rule and a filled marker. Every machine sentence links back to the passage it came from.

## Nothing is imported or sent before you agree

No import and no model call happens until you've been through the first-run step, which shows what will be read, where the copies go and what models will see.

## What goes to a model

- **Claude Code:** your words and the assistant's, through your own Claude Code login, to Anthropic.
- **ChatGPT and Gemini exports:** only what you typed. Their assistant replies are never sent to a model.
- **A local model:** stays on your computer. Only loopback addresses are allowed unless you turn on "Allow a network address".
- Detected secrets (keys, tokens, passwords in text) stay on your computer.

Run **Cortex: Show what is sent** to see it in plain words. The **Access log** on the Agents page lists every model that read your record, where the text went, how many items it read and when.

## When Cortex goes online

Cortex makes no internet request on its own. It goes online only when you press a button for it, or turn on the weekly timestamp:

| What | Sends | To |
|---|---|---|
| **Check for updates** | One request for the newest release tag | GitHub's releases API for this repository |
| **Timestamp publicly…** (Settings › Advanced) | A hash of your newest seal block, never text | The OpenTimestamps calendar at alice.btc.calendar.opentimestamps.org |
| **Check the timestamps** | The same hashes again, then only a Bitcoin block number | The OpenTimestamps calendar, then blockstream.info |
| Weekly timestamps (off by default) | The seal hash once a week | The OpenTimestamps calendar |

Model calls go wherever your chosen engine sends them (for Claude Code, Anthropic), and are logged in the Access log.

## Never read

These are skipped for every folder you add, whatever you choose:

- `.env` files, key and certificate files (`.pem`, `.key`, `.p12`, `.pfx`, `.kdbx` and similar), `id_rsa`-style SSH keys, `credentials.json` and `secrets.*`
- `.ssh`, `.gnupg`, `.git`, `node_modules`, `.obsidian` and `.claude` folders
- browser profiles (Chrome, Edge, Firefox, Brave, Opera, Vivaldi)
- mail stores (Thunderbird, Outlook, Windows Mail)
- password managers (1Password, Bitwarden, KeePass, Dashlane, LastPass)

Add your own folders in Settings › Privacy. The full list is on **Sources › Privacy**.

## Lock

**Cortex: Lock** (Ctrl+Shift+L) blanks every Cortex view and stops the 3D rendering. Set a passphrase in Settings › Cortex › Privacy › Lock. It's stored as a salted PBKDF2 hash, never as text. With no passphrase, a click lifts the lock. The same section sets an idle auto-lock.

## Date seals

By default, Cortex seals new entries on your computer: each block of up to 5,000 entries gets a hash chained to the block before it, so a changed or missing earlier block shows up. A seal proves only that the text existed on your computer by that time. Publishing a timestamp of it is optional (see the table above).
