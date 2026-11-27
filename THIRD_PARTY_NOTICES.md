# 第三方代码声明 / Third-party notices

本插件的部分代码改写自下列开源项目，按其许可证要求保留原版权声明。
Parts of this extension are adapted from the following MIT-licensed projects.

## chatgpt-exporter

- 项目：https://github.com/pionxzh/chatgpt-exporter （参考的版本：提交 `9364915`，2026-11-27）
- 用到的地方：`lib/sites.js`：ChatGPT 对话列表和单个对话的接口地址、分页方式、先向 `/api/auth/session` 取临时令牌再带上的写法（改写自 `src/api.ts`、`src/constants.ts`）
- 说明：见 everything-in-ai 仓库的 docs/specs/chat-sync.md。

```
MIT License

Copyright (c) 2022-Present Pionxzh

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## claude-exporter

- 项目：https://github.com/agoramachina/claude-exporter （参考的版本：提交 `d5adf03`，2026-11-27）
- 用到的地方：`lib/sites.js`：Claude 取组织编号（挑带 `chat` 能力的）、对话列表和单个对话的接口地址与参数（改写自 `chrome/content.js`）
- 说明：见 everything-in-ai 仓库的 docs/specs/chat-sync.md。

```
MIT License

Copyright 2025 agoramachina

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## gemini-chat-exporter

- 项目：https://github.com/CaoLongyang/gemini-chat-exporter （本项目作者自己的另一个项目，MIT；参考的是 2026-11-25 的版本）
- 用到的地方：`lib/sites.js` 的 Gemini 部分（`batchexecute` 的请求写法、`MaZiqc` / `hNvQHb` 的参数和翻页，改写自 `gemini-export.js` 的 `rpc()`、`parseBatch()`、`listAll()`、`readConversation()`）；`lib/convert.js` 的 Gemini 部分（每一轮各位置的含义，改写自 `turnToMessages()`、`buildRecord()`）
- 说明：见 everything-in-ai 仓库的 docs/specs/chat-sync.delta-gemini.md。

```
MIT License

Copyright (c) 2026 CaoLongyang
```
