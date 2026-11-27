# 接收端接口 / Receiver protocol

选「发给 eia」时，插件把对话发到 `http://127.0.0.1:<端口>`（默认 27771）。任何程序实现下面三个接口，就能接收插件的对话。参考实现：everything-in-ai 的 [`src/eia/sync/server.py`](https://github.com/CaoLongyang/everything-in-ai/blob/main/src/eia/sync/server.py)。

When *Send to eia* is selected, the extension talks to `http://127.0.0.1:<port>` (default 27771). Any program that implements these three endpoints can receive conversations.

## 通用 / Common

- 每个请求都带请求头 `X-Eia-Token: <口令>`（用户在插件设置里填的）。口令不对回 `401`。
- 请求和回复都是 JSON（`Content-Type: application/json`）。
- 请求来自插件的后台（`Origin: chrome-extension://…`）。建议拒绝 `Origin` 是 `http://` / `https://` 网页的请求、`Host` 不是 `127.0.0.1` / `localhost` 的请求，只监听 `127.0.0.1`。
- 出错时回 `{"error": "原因"}`。

## `GET /status`

插件每次同步前先问一下。回 `200` 就继续；`401` 时插件提示口令不对；连不上时提示接收端没开。

```json
{"ok": true}
```

## `POST /plan`

插件取到某个网站的对话列表后，问哪些要取。

请求：

```json
{"platform": "chatgpt", "items": [{"id": "对话编号", "updated": 1764061700.25}, ...]}
```

- `platform`：`chatgpt` / `claude` / `gemini`
- `updated`：网站列表里的更新时间。ChatGPT 是秒数或 ISO 字符串，Claude 是 ISO 字符串，Gemini 是秒数。比较时建议截到秒。

回复：要取的编号，插件会按这个顺序逐个取。

```json
{"need": ["对话编号", ...]}
```

## `POST /conversation`

一个对话的**网站原始数据**，插件不做转换。

```json
{"platform": "chatgpt", "data": { ... }}
```

| 平台 | `data` |
|---|---|
| `chatgpt` | `GET /backend-api/conversation/<id>` 的返回，和官方导出 `conversations.json` 里每个对话的结构基本一样（`mapping`、`current_node`、`create_time`…） |
| `claude` | `GET /api/organizations/<org>/chat_conversations/<id>?tree=True&rendering_mode=messages` 的返回，和官方导出的结构基本一样（`chat_messages`、`parent_message_uuid`、`current_leaf_message_uuid`…） |
| `gemini` | 插件拼的：`{"conversationId", "title", "updated": [秒, 纳秒], "url", "turns": [接口 hNvQHb 返回的每一轮，原样], "possiblyIncomplete"}`。每一轮各位置的含义见 `lib/convert.js` 的 `gemini()` |

回复：

```json
{"result": "新建", "reason": ""}
```

`result` 是 `新建` / `更新` / `未变` / `跳过` 之一，插件只用来显示统计。格式认不出时回 `422`：插件连续收到 3 个 `422` 就停掉这个网站（认为网站改版了）。

转换规则的参考：`lib/convert.js`（插件「存成文件」用的），或者 everything-in-ai 的 `src/eia/sync/convert.py`。
