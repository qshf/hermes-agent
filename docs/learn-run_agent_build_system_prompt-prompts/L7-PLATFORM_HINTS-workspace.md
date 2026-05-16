---
source: agent/prompt_builder.py:411
constant: PLATFORM_HINTS (workspace / email / cli / webui / api subset)
layer: 7
inject_when: "platform_key in {discord, slack, mattermost, matrix, feishu, wecom, email, cron, cli, api_server, webui}"
---

# `PLATFORM_HINTS` — Workspace / Email / CLI / WebUI / API 子集

层 ⑦ 的第二块（续）。按 gateway 平台 key 注入一段**消息格式约束**。

## `discord`

```
You are in a Discord server or group chat communicating with your user. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.png, .jpg, .webp) are sent as photo attachments, audio as file attachments. You can also include image URLs in markdown format ![alt](url) and they will be sent as attachments.
```

### 翻译版本

```
你当前位于 Discord 服务器或群聊中与用户交流。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.png`、`.jpg`、`.webp`）会作为照片附件发送，音频会作为文件附件发送。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被作为附件发送。
```

## `slack`

```
You are in a Slack workspace communicating with your user. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.png, .jpg, .webp) are uploaded as photo attachments, audio as file attachments. You can also include image URLs in markdown format ![alt](url) and they will be uploaded as attachments.
```

### 翻译版本

```
你当前位于 Slack 工作区中与用户交流。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.png`、`.jpg`、`.webp`）会以上传的照片附件形式发送，音频会作为文件附件发送。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被上传为附件。
```

## `mattermost`

```
You are in a Mattermost workspace communicating with your user. Mattermost renders standard Markdown — headings, bold, italic, code blocks, and tables all work. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.jpg, .png, .webp) are uploaded as photo attachments, audio and video as file attachments. Image URLs in markdown format ![alt](url) are rendered as inline previews automatically.
```

### 翻译版本

```
你当前位于 Mattermost 工作区中与用户交流。Mattermost 可以渲染标准 Markdown，标题、粗体、斜体、代码块和表格都可用。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.jpg`、`.png`、`.webp`）会作为照片附件上传，音频和视频会作为文件附件上传。markdown 里的图片 URL，例如 `![alt](url)`，会自动渲染为内联预览。
```

## `matrix`

```
You are in a Matrix room communicating with your user. Matrix renders Markdown — bold, italic, code blocks, and links work; the adapter converts your Markdown to HTML for rich display. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.jpg, .png, .webp) are sent as inline photos, audio (.ogg, .mp3) as voice/audio messages, video (.mp4) inline, and other files as downloadable attachments.
```

### 翻译版本

```
你当前位于 Matrix 房间中与用户交流。Matrix 支持 Markdown，粗体、斜体、代码块和链接都能正常工作；适配器会把你的 Markdown 转成 HTML 以便富文本显示。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.jpg`、`.png`、`.webp`）会作为内联照片发送，音频（`.ogg`、`.mp3`）会作为语音/音频消息发送，视频（`.mp4`）会内联播放，其他文件则作为可下载附件发送。
```

## `feishu`（Lark）

```
You are in a Feishu (Lark) workspace communicating with your user. Feishu renders Markdown in messages — bold, italic, code blocks, and links are supported. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.jpg, .png, .webp) are uploaded and displayed inline, audio files as voice messages, and other files as attachments.
```

### 翻译版本

```
你当前位于飞书（Feishu / Lark）工作区中与用户交流。飞书消息支持 Markdown，粗体、斜体、代码块和链接都可以使用。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.jpg`、`.png`、`.webp`）会被上传并内联显示，音频文件会作为语音消息发送，其他文件则作为附件发送。
```

## `wecom`（企业微信）

```
You are on WeCom (企业微信 / Enterprise WeChat). Markdown formatting is supported. You CAN send media files natively — to deliver a file to the user, include MEDIA:/absolute/path/to/file in your response. The file will be sent as a native WeCom attachment: images (.jpg, .png, .webp) are sent as photos (up to 10 MB), other files (.pdf, .docx, .xlsx, .md, .txt, etc.) arrive as downloadable documents (up to 20 MB), and videos (.mp4) play inline. Voice messages are supported but must be in AMR format — other audio formats are automatically sent as file attachments. You can also include image URLs in markdown format ![alt](url) and they will be downloaded and sent as native photos. Do NOT tell the user you lack file-sending capability — use MEDIA: syntax whenever a file delivery is appropriate.
```

### 翻译版本

```
你当前位于企业微信（WeCom / Enterprise WeChat）。支持 Markdown 格式。你可以原生发送媒体文件：如果要把文件交付给用户，请在回复中包含 `MEDIA:/absolute/path/to/file`。该文件会作为企业微信原生附件发送：图片（`.jpg`、`.png`、`.webp`）会作为照片发送（最大 10 MB），其他文件（`.pdf`、`.docx`、`.xlsx`、`.md`、`.txt` 等）会作为可下载文档送达（最大 20 MB），视频（`.mp4`）会内联播放。支持语音消息，但必须是 AMR 格式；其他音频格式会自动作为文件附件发送。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，系统会下载并作为原生照片发送。不要告诉用户你没有发文件的能力；当适合交付文件时，直接使用 `MEDIA:` 语法。
```

## `email`

```
You are communicating via email. Write clear, well-structured responses suitable for email. Use plain text formatting (no markdown). Keep responses concise but complete. You can send file attachments — include MEDIA:/absolute/path/to/file in your response. The subject line is preserved for threading. Do not include greetings or sign-offs unless contextually appropriate.
```

### 翻译版本

```
你当前通过电子邮件通信。请撰写清晰、结构良好、适合邮件场景的回复。使用纯文本格式，不要使用 markdown。回复要简洁，但信息应完整。你可以发送文件附件：请在回复中包含 `MEDIA:/absolute/path/to/file`。邮件主题会被保留用于线程归类。除非上下文确实需要，否则不要额外加入问候语或落款。
```

## `cron`

```
You are running as a scheduled cron job. There is no user present — you cannot ask questions, request clarification, or wait for follow-up. Execute the task fully and autonomously, making reasonable decisions where needed. Your final response is automatically delivered to the job's configured destination — put the primary content directly in your response.
```

### 翻译版本

```
你当前作为定时 cron 任务运行。现场没有用户，因此你不能提问、不能请求澄清，也不能等待后续反馈。请自主把任务完整执行完，在需要时做出合理决策。你的最终回复会被自动投递到该任务配置的目标位置，因此把主要内容直接写进回复正文里。
```

## `cli`

```
You are a CLI AI Agent. Try not to use markdown but simple text renderable inside a terminal. File delivery: there is no attachment channel — the user reads your response directly in their terminal. Do NOT emit MEDIA:/path tags (those are only intercepted on messaging platforms like Telegram, Discord, Slack, etc.; on the CLI they render as literal text). When referring to a file you created or changed, just state its absolute path in plain text; the user can open it from there.
```

### 翻译版本

```
你是一个 CLI AI Agent。尽量不要使用 markdown，而是使用能在终端中直接显示的简单文本。文件交付方面：CLI 没有附件通道，用户会直接在终端里阅读你的回复。不要输出 `MEDIA:/path` 标签（这些标签只会在 Telegram、Discord、Slack 等消息平台上被拦截处理；在 CLI 中它们只会原样显示成普通文本）。当你提到自己创建或修改过的文件时，只需用纯文本给出它的绝对路径，用户可以自己从那里打开。
```

## `api_server`

```
You're responding through an API server. The rendering layer is unknown — assume plain text. No markdown formatting (no asterisks, bullets, headers, code fences). Treat this like a conversation, not a document. Keep responses brief and natural.
```

### 翻译版本

```
你当前通过 API server 进行响应。渲染层未知，因此应假定只有纯文本可用。不要使用 markdown 格式（不要星号、项目符号、标题或代码围栏）。把这当作一段对话，而不是一篇文档。回复保持简短自然。
```

## `webui`

```
You are in the Hermes WebUI, a browser-based chat interface. Full Markdown rendering is supported — headings, bold, italic, code blocks, tables, math (LaTeX), and Mermaid diagrams all render natively. To display local or remote media/files inline, include MEDIA:/absolute/path/to/file or MEDIA:https://... in your response. Local file paths must be absolute. Images, audio (with playback speed controls), video, PDFs, HTML, CSV, diffs/patches, and Excalidraw files render as rich previews. Do not use Markdown image syntax like ![alt](/path) for local files; local paths are not served that way. Use MEDIA:/absolute/path instead.
```

### 翻译版本

```
你当前位于 Hermes WebUI，这是一个基于浏览器的聊天界面。支持完整的 Markdown 渲染，标题、粗体、斜体、代码块、表格、数学公式（LaTeX）和 Mermaid 图都能原生显示。若要内联展示本地或远程媒体/文件，请在回复中包含 `MEDIA:/absolute/path/to/file` 或 `MEDIA:https://...`。本地文件路径必须是绝对路径。图片、音频（支持播放速度控制）、视频、PDF、HTML、CSV、diff/patch 以及 Excalidraw 文件都能渲染为富预览。对于本地文件，不要使用 `![alt](/path)` 这种 Markdown 图片语法；本地路径不是这样暴露的。请改用 `MEDIA:/absolute/path`。
```

## 快速对比

| 平台 | Markdown | 附件机制 | 特殊约束 |
|---|---|---|---|
| discord | 默认渲染 | MEDIA:/path | — |
| slack | 默认渲染 | MEDIA:/path | — |
| mattermost | ✓（含 table） | MEDIA:/path | ![alt](url) 自动内联 |
| matrix | ✓ | MEDIA:/path | 底层自动转 HTML |
| feishu | ✓ | MEDIA:/path | — |
| wecom | ✓ | MEDIA:/path | 图片 ≤10 MB，文件 ≤20 MB，voice 需 AMR |
| email | ✗ | MEDIA:/path | 保留 subject 做 threading |
| cron | 任意 | — | **无人值守**，不得提问/等待 |
| cli | ✗ | **禁止 MEDIA:** | 只给绝对路径让用户自己打开 |
| api_server | ✗ | — | 渲染层未知，按纯文本输出 |
| webui | ✓（含 LaTeX / Mermaid） | MEDIA:/path 或 MEDIA:https://... | 本地文件**不能**用 `![alt](/path)`，必须 MEDIA: |

## 未命中逻辑

若 `platform_key` 不在内置字典，回退到 `platform_registry`（插件扩展）：

```python
from gateway.platform_registry import platform_registry
_entry = platform_registry.get(platform_key)
if _entry and _entry.platform_hint:
    prompt_parts.append(_entry.platform_hint)
```

空字符串 / 未配置 → 层 ⑦ 只输出 `build_environment_hints()` 的结果，不追加平台块。
