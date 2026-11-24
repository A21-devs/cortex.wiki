# Roadmap

What's done, what's being worked on next, and ideas that aren't promised yet. Updated when a release ships or an issue moves.

## Shipped

**[0.1.0](https://github.com/A21-devs/cortex/releases/tag/0.1.0)** (21 November 2026), the first public release:

- The Obsidian plugin and Cortex Desktop for Windows
- The standing figure: notes in the brain by area, the spine as time, a frond per conversation
- Groups and 20 particle charts on one Body → Groups → Chart slider
- Find and Ask in one command line, with checked citations and slash actions that can be undone
- Sources: vault notes, `.raw/` documents, Claude Code, Claude.ai, ChatGPT and Gemini exports, folders, WhatsApp, Telegram, Discord, Slack, Notion, Google Docs, Keep, Evernote, Roam, Kindle and Zoom, plus opt-in Codex CLI, Gemini CLI and Cursor logs and browser live capture
- Agents through Claude Code, a local model, the Codex CLI, or plain rules, with Checks, the Access log and plan limits
- Date seals, Lock, the sample record, the Guide

Since 0.1.0, on `main` (in the next release):

- Settings can map wiki folders onto the ten areas, not only a `kb/` layout ([#18](https://github.com/A21-devs/cortex/pull/18))
- Screenshot runs can show the Agents page's waiting work ([#19](https://github.com/A21-devs/cortex/pull/19))
- A README and user guide written for people installing Cortex ([#21](https://github.com/A21-devs/cortex/pull/21))

## Next

Committed. Each links to its issue, and comments there are welcome.

- [Get Cortex into Obsidian's community plugin list](https://github.com/A21-devs/cortex/issues/31), for one-click install and updates
- [Update notice points at Community plugins, where Cortex isn't listed yet](https://github.com/A21-devs/cortex/issues/23)
- [Choosing "Anthropic API (later)" silently runs Claude Code](https://github.com/A21-devs/cortex/issues/22)
- [manifest.json: author and authorUrl](https://github.com/A21-devs/cortex/issues/24)
- [Screenshot runs start a runner and create Cortex's files in the vault they open](https://github.com/A21-devs/cortex/issues/17)
- [A short demo GIF for the README](https://github.com/A21-devs/cortex/issues/26) (help wanted)
- [Try the plugin on macOS and Linux](https://github.com/A21-devs/cortex/issues/25) (help wanted)

## Ideas

Not promised. If you want one of these, or have your own, say so in [Discussions › Ideas](https://github.com/A21-devs/cortex/discussions/categories/ideas). Ideas with the most interest move up to Next.

- An Anthropic API engine (shown as "later" in Settings › Agents) for people who'd rather use an API key than Claude Code
- macOS and Linux builds of Cortex Desktop, depending on what [#25](https://github.com/A21-devs/cortex/issues/25) finds
- A code-signed Cortex Desktop, so Windows stops warning on first run
