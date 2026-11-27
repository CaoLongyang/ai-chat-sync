# ai-chat-sync

**每天自动把你在 ChatGPT、Claude、Gemini 上的聊天记录存到自己电脑上。** 一个 Chrome / Edge 插件，不用装别的软件，不用申请任何密钥。

[English](#english)

- **三家都支持**：ChatGPT、Claude、Gemini。在网页、电脑 App、手机 App 上聊的都能存下来（它们和网页是同一个账号）。
- **每天自动一次**：第一次存全部对话，之后只存新的和更新过的。
- **消息带时间**：每条消息的时间和官方导出一样准。
- **存成 Markdown**：每个对话一个 `.md` 文件，可以直接用 Obsidian、Typora、记事本打开；也可以同时存网站返回的原始 `.json`。
- **内容不出你的电脑**：插件不连任何服务器，不调用 AI，不收集任何数据。

## 安装

1. 下载本仓库：点上面绿色的 **Code → Download ZIP**，解压到一个固定的地方（以后别删这个文件夹）。
2. Chrome 打开 `chrome://extensions`（Edge 是 `edge://extensions`），打开右上角 **开发者模式**。
3. 点 **加载已解压的扩展程序**，选刚才解压出来的文件夹（里面有 `manifest.json` 的那一层）。
4. 点浏览器工具栏上的插件图标（可能要先在拼图图标里把它固定出来）→ **现在同步**。

确认浏览器里登录着 ChatGPT、Claude、Gemini（不用的可以在「设置」里关掉）。对话会存进「下载」文件夹的 `ai-chat-sync/chatgpt/`、`ai-chat-sync/claude/`、`ai-chat-sync/gemini/`。

之后每天第一次打开浏览器 10 分钟后自动同步一次；没成功的每小时再试。点插件图标能看到每个网站上次同步的结果。

### 要多久

花时间的不是「下载」（文件在你电脑上直接生成），而是向网站取对话：为了不被当成机器刷网站，请求之间至少隔 2 秒，加上网站回复的时间，**每个对话大约 2.5–4 秒**。

| | 大约要多久 |
|---|---|
| 第一次（全部对话） | 每 100 个对话 4–7 分钟。比如 1,000 个 ChatGPT 对话 + 400 个 Gemini 对话，大约 1–1.5 小时 |
| 之后每天（只取新的和更新过的） | 一般一两分钟 |

第一次可以中途关掉浏览器，存完的都记下了，下次接着存剩下的。跑的时候可以照常用浏览器。

### 登录了多个 Google 账号

Gemini 的网址是 `gemini.google.com/u/1/app` 这样带账号编号的。先打开要同步的那个账号的 Gemini 页面再点同步，插件会记住这个账号。

## 存下来的文件长什么样

```text
下载/
└── ai-chat-sync/
    ├── chatgpt/
    │   ├── 怎么设计合作解谜游戏 676552c5.md
    │   └── 怎么设计合作解谜游戏 676552c5.json   ← 勾了「原始数据」才有
    ├── claude/
    │   └── 论文结构建议 cae95fc1.md
    └── gemini/
        └── 周末去哪里玩 a6f9bdff.md
```

文件名是「对话标题 + 编号前 8 位」。对话以后改了标题，也还是写回原来那个文件。每个 Markdown 文件：

```markdown
---
title: "怎么设计合作解谜游戏"
platform: chatgpt
conversation_id: "676552c5-f658-800d-9184-cb8264741cea"
url: "https://chatgpt.com/c/676552c5-f658-800d-9184-cb8264741cea"
created: "2025-03-12T08:01:22.000Z"
updated: "2025-03-12T08:11:22.000Z"
message_count: 2
source: ai-chat-sync
---

# 怎么设计合作解谜游戏

## 我 · 2025-03-12 16:01

合作解谜怎么设计？

## ChatGPT · 2025-03-12 16:02

让两个玩家掌握的信息不一样……
```

- 开头 `---` 之间是属性（Obsidian 里显示成「属性」面板）：标题、平台、对话编号、原对话链接、开始和最后更新的时间（UTC）、消息条数。
- 每条消息一个小标题：谁说的 · 你电脑时区的时间。只有你和 AI 说的文字；图片、附件只留一个占位，比如 `[图片]`、`[附件：论文.pdf]`。
- 同一个问题生成过好几个回答时，只存你最后选中的那个分支。
- 界面和文件里的文字（「我」、占位）跟随浏览器的语言：中文浏览器是中文，其他是英文，可以在设置里改。

## 它是怎么做到的、安全吗

三家 AI 公司都没有提供「读取我的聊天记录」的接口（它们的 API key 只能调用模型，读不到你的聊天记录）。所以插件在你**已经登录**的网页里，请求网站自己取聊天记录用的接口——和你打开网页时网页自己取的数据一样，所以有准确的时间、完整的长对话。

- **不碰你的账号**：不读密码、cookie；ChatGPT 需要的临时令牌只在那个网页里用，不存、不外传。
- **只读**：只用取数据的接口，不会发消息、改或删任何东西。
- **不出电脑**：存成文件时什么都不发；选「发给 eia」时只发到你自己电脑上的 `127.0.0.1`。
- **慢慢来**：请求之间隔 2 秒，每天一次；网站说「太频繁」就等，一天被限 3 次就停到明天。

要知道的风险：

- 这些接口没有公开，网站改版就可能失效。失效时插件图标会显示红色的「!」，不会写坏已有的文件。
- 平台条款不鼓励自动取数据。插件把频率压到和你自己翻看差不多，但风险不是零，请自己判断。
- 「临时对话」不在对话列表里，存不到。

## 设置

点插件图标 → **设置**：

| 选项 | 说明 |
|---|---|
| 存到哪里 | **存成文件**（默认）；或 **发给 eia**，写进 [everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) 的知识库 |
| 文件格式 | Markdown（默认）、网站返回的原始 JSON，可以都选 |
| 同步哪些 | ChatGPT、Claude、Gemini，各自可以关掉 |
| 语言 | 跟随浏览器（默认）、中文、English：影响界面、提示和 Markdown 里的文字 |
| 暂停自动同步 | 暂停后只有手动点「现在同步」才会同步 |

插件只记下每个对话存过时的更新时间和文件名，用来判断下次要不要再存；不记对话内容。你手动删掉某个文件后，对话没更新就不会再存；想全部重存，在 `chrome://extensions` 里删掉插件再重新加载。

## 配合 everything-in-ai

[everything-in-ai](https://github.com/CaoLongyang/everything-in-ai)（eia）是一个把 AI 对话变成 Obsidian 知识库、还能生成个人画像的工具。装了 eia 的话，在设置里选「发给 eia」，对话会按 eia 的格式写进你的知识库，你加的标签和笔记会保留，和官方导出包也不会重复：

```powershell
eia sync autostart --vault <你的vault>   # 登录 Windows 时自动在后台接收
eia sync token --vault <你的vault>       # 显示口令，填进插件设置
```

想自己写接收端（比如存进数据库），照 [PROTOCOL.md](PROTOCOL.md) 实现三个接口就行。

## 开发

不用构建，改完在 `chrome://extensions` 里点插件上的刷新图标即可。测试（Node 20 以上）：

```bash
node --test
```

| 文件 | 做什么 |
|---|---|
| `lib/sites.js` | 三个网站的接口地址、翻页、在网页里发请求 |
| `lib/sync.js` | 同步流程：取列表 → 挑要取的 → 逐个取；限速、出错处理 |
| `lib/convert.js` | 三家的原始对话 → 统一结构 → Markdown |
| `lib/local.js` | 「存成文件」模式：在插件里模拟 eia 的三个接口 |
| `background.js` | 每天定时、打开标签页、下载文件 |

本仓库是 [everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) 里 `extension/` 文件夹的拷贝（保留了提交历史），那边是源头。问题和改进欢迎提 issue。

## 许可证

MIT。部分代码改写自 [chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter)、[claude-exporter](https://github.com/agoramachina/claude-exporter)、[gemini-chat-exporter](https://github.com/CaoLongyang/gemini-chat-exporter)（都是 MIT），见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## English

**A Chrome / Edge extension that saves your ChatGPT, Claude and Gemini conversations to your own computer, automatically, once a day.** No extra software, no API keys.

- Works for all three, including chats you had in their desktop and mobile apps (same account as the web).
- First run saves everything; after that, only new or updated conversations.
- Every message keeps its timestamp, as precise as the official exports.
- One Markdown file per conversation (optionally the raw JSON too), in `Downloads/ai-chat-sync/<platform>/`.
- Nothing leaves your machine: no servers, no AI calls, no telemetry.

**Install:** download this repo (Code → Download ZIP) and unzip it somewhere permanent. Open `chrome://extensions`, turn on *Developer mode*, click *Load unpacked*, and pick the folder that contains `manifest.json`. Then click the extension icon and choose **现在同步** (*Sync now*). Make sure you are signed in to the sites you want to sync. With several Google accounts, open the Gemini page of the account you want first.

**Language:** the popup, messages and the text inside saved files follow your browser language (Chinese for a Chinese browser, English otherwise). You can change it in the settings.

**Output:**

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

**How it works:** none of the three companies offers an API for your chat history (API keys only call the models). The extension runs inside the site's own tab, where you are already signed in, and calls the same read-only endpoints the page itself uses. Your cookies and the short-lived ChatGPT session token never leave that tab. Requests are spaced 2 seconds apart, once a day, and it backs off on HTTP 429. Expect roughly 2.5–4 seconds per conversation: the first full run takes about 4–7 minutes per 100 conversations (it can be interrupted and resumes where it stopped), and later daily runs usually take a minute or two.

**Caveats:** these endpoints are undocumented and may break when a site changes. When that happens the icon shows a red "!" and no files are damaged. The platforms' terms discourage automated access; the extension keeps the load close to manual browsing, but the risk is not zero. Temporary chats are not listed, so they cannot be saved.

**With everything-in-ai:** pick *发给 eia* (*Send to eia*) in the settings to write conversations into an [everything-in-ai](https://github.com/CaoLongyang/everything-in-ai) vault instead. To write your own receiver, see [PROTOCOL.md](PROTOCOL.md).

**Development:** there is no build step. Run tests with `node --test` (Node 20+). This repo mirrors the `extension/` folder of everything-in-ai, which is the source of truth.

License: MIT. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for adapted code.
