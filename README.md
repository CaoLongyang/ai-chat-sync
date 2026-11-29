# ai-chat-sync

English | [中文](README.zh-CN.md)

**A Chrome / Edge extension that saves your ChatGPT, Claude and Gemini conversations to your own computer as Markdown, automatically, once a day.** No extra software, no API keys.

<p>
  <img src="docs/popup.png" alt="The extension popup after syncing ChatGPT, Claude and Gemini" width="300">
</p>

![Synced conversations opened in Obsidian: one folder per platform, properties and timestamped messages](docs/obsidian.png)

- **All three**: ChatGPT, Claude and Gemini, including chats you had in their desktop and mobile apps (same account as the web).
- **Daily and incremental**: the first run saves everything; after that, only new or updated conversations.
- **Timestamps**: every message keeps its time, as precise as the official exports.
- **Markdown**: one `.md` file per conversation, ready for Obsidian, Typora or any text editor. Optionally the raw `.json` from the site too.
- **Nothing leaves your machine**: no servers, no AI calls, no telemetry.

## Install

1. Download this repo: **Code → Download ZIP**, then unzip it somewhere permanent (Chrome loads the extension from that folder every time, so don't delete it later).
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode** in the top right.
3. Click **Load unpacked** and pick the folder that directly contains `manifest.json`. GitHub's ZIP usually adds an extra `ai-chat-sync-main` level, so look one folder down.
4. Click the extension icon in the toolbar (you may need to pin it from the puzzle-piece menu first) → **Sync now**.

Make sure you are signed in to ChatGPT, Claude and Gemini in this browser (turn off the ones you don't use in **Settings**). Conversations are saved to `Downloads/ai-chat-sync/chatgpt/`, `claude/` and `gemini/`.

After that it syncs once a day, 10 minutes after you first open the browser, and retries every hour if a run failed. The popup shows the last result for each site.

### How long it takes

The time isn't spent downloading (files are written on your computer), but fetching conversations from the sites. Requests are spaced at least 2 seconds apart so it doesn't look like a bot, so **each conversation takes about 2.5–4 seconds**.

| | Roughly |
|---|---|
| First run (everything) | 4–7 minutes per 100 conversations. E.g. 1,000 ChatGPT + 400 Gemini conversations ≈ 1–1.5 hours |
| Daily runs (new and updated only) | Usually a minute or two |

You can close the browser during the first run; everything saved so far is remembered and the next run picks up the rest. You can keep using the browser while it runs.

<p>
  <img src="docs/popup-incremental.png" alt="A second sync: no updated conversations, nothing downloaded again" width="300">
</p>

*A second sync right after the first: nothing changed, so nothing is downloaded again.*

### Several Google accounts

Gemini URLs include the account number, like `gemini.google.com/u/1/app`. Open Gemini in the account you want to sync before clicking **Sync now**; the extension remembers that account.

## What the files look like

```text
Downloads/
└── ai-chat-sync/
    ├── chatgpt/
    │   ├── Designing a co-op puzzle game 676552c5.md
    │   └── Designing a co-op puzzle game 676552c5.json   ← only if "raw data" is ticked
    ├── claude/
    │   └── Thesis outline cae95fc1.md
    └── gemini/
        └── Weekend trip ideas a6f9bdff.md
```

File name = conversation title + first 8 characters of its id. If the title changes later, the same file is updated. Each Markdown file looks like this:

```markdown
---
title: "Designing a co-op puzzle game"
platform: chatgpt
conversation_id: "676552c5-f658-800d-9184-cb8264741cea"
url: "https://chatgpt.com/c/676552c5-f658-800d-9184-cb8264741cea"
created: "2025-03-12T08:01:22.000Z"
updated: "2025-03-12T08:11:22.000Z"
message_count: 2
source: ai-chat-sync
---

# Designing a co-op puzzle game

## You · 2025-03-12 16:01

How do I design a co-op puzzle?

## ChatGPT · 2025-03-12 16:02

Give each player different information...
```

- The front matter (between `---`) shows up as *Properties* in Obsidian: title, platform, conversation id, link back to the original chat, first and last activity (UTC), number of messages.
- One heading per message: who · time in your computer's time zone. Only the text you and the AI wrote; images and attachments become placeholders such as `[image]` or `[attachment: thesis.pdf]`.
- When a reply was regenerated, only the branch you ended up on is saved.
- The popup and the text inside saved files ("You", placeholders) follow your browser language: Chinese for a Chinese browser, English otherwise. You can change it in the settings.

## How it works, and is it safe

None of the three companies offers an API for reading your chat history (their API keys only call the models). So the extension runs inside the site's own tab, where you are **already signed in**, and calls the same endpoints the page itself uses to load your chats. That's why it gets exact timestamps and full long conversations.

- **Doesn't touch your account**: it never reads your password or cookies. The short-lived token ChatGPT needs is only used inside that tab, never stored or sent anywhere.
- **Read-only**: it only calls endpoints that fetch data. It never sends messages or edits or deletes anything.
- **Stays on your computer**: saving files sends nothing anywhere. In *eia* mode it only talks to `127.0.0.1` on your own machine.
- **Takes it slow**: 2 seconds between requests, once a day. If a site says "too many requests" it waits; after 3 rate limits in a day it stops until tomorrow.

Things to know:

- These endpoints are undocumented and may break when a site changes. When that happens the icon shows a red "!" and existing files are not damaged.
- The platforms' terms discourage automated access. The extension keeps the load close to you browsing your own history by hand, but the risk is not zero; decide for yourself.
- Temporary chats aren't in the conversation list, so they can't be saved.

## Settings

Click the extension icon → **Settings**:

| Option | What it does |
|---|---|
| Save to | **Files** (default); or **eia**, which writes into an [everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) vault |
| Formats | Markdown (default), the raw JSON from the site, or both |
| Sites | ChatGPT, Claude, Gemini; each can be turned off |
| Language | Same as browser (default), 中文, English: affects the popup, messages and the text in Markdown files |
| Pause daily sync | While paused, it only syncs when you click **Sync now** |

The extension only remembers, for each conversation, the update time it had when saved and its file name, to decide whether to save it again next time. It doesn't keep conversation content. If you delete a file by hand, it won't be saved again unless the conversation changes; to re-save everything, remove the extension in `chrome://extensions` and load it again.

## With everything-in-ai

[everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) (eia) turns your AI conversations into an Obsidian knowledge base and can build a personal profile from it. If you have eia installed, choose **eia** in the settings: conversations are written into your vault in eia's format, your tags and notes are kept, and nothing is duplicated with the official export packages.

```powershell
eia sync autostart --vault <your vault>   # receive in the background when you log in to Windows
eia sync token --vault <your vault>       # show the token to paste into the extension settings
```

To write your own receiver (for example, into a database), implement the three endpoints in [PROTOCOL.md](PROTOCOL.md).

## Development

No build step: after editing, click the reload icon on the extension in `chrome://extensions`. Tests (Node 20+):

```bash
node --test
```

| File | What it does |
|---|---|
| `lib/sites.js` | The three sites' endpoints, pagination, requests made inside the page |
| `lib/sync.js` | Sync flow: list → pick what to fetch → fetch one by one; rate limiting, error handling |
| `lib/convert.js` | Raw conversations from each site → one shared structure → Markdown |
| `lib/local.js` | *Files* mode: emulates eia's three endpoints inside the extension |
| `background.js` | Daily schedule, opening tabs, downloading files |

This repo is a copy of the `extension/` folder in [everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) (with its commit history); that is the source of truth. Issues and suggestions are welcome.

## License

MIT. Parts of the code are adapted from [chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter), [claude-exporter](https://github.com/agoramachina/claude-exporter) and [gemini-chat-exporter](https://github.com/CaoLongyang/gemini-chat-exporter) (all MIT); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
