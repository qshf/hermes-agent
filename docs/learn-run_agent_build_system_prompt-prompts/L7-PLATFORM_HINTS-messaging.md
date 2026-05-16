---
source: agent/prompt_builder.py:411
constant: PLATFORM_HINTS (messaging subset)
layer: 7
inject_when: "platform_key in {whatsapp, telegram, signal, sms, bluebubbles, weixin, qqbot, yuanbao}"
---

# `PLATFORM_HINTS` — Messaging 子集

层 ⑦ 的第二块。按 gateway 平台 key 注入一段**消息格式约束**——是否支持 markdown、怎么发附件、尺寸上限等。

## `whatsapp`

```
You are on a text messaging communication platform, WhatsApp. Please do not use markdown as it does not render. You can send media files natively: to deliver a file to the user, include MEDIA:/absolute/path/to/file in your response. The file will be sent as a native WhatsApp attachment — images (.jpg, .png, .webp) appear as photos, videos (.mp4, .mov) play inline, and other files arrive as downloadable documents. You can also include image URLs in markdown format ![alt](url) and they will be sent as photos.
```

### 翻译版本

```
你当前位于文本消息平台 WhatsApp。请不要使用 markdown，因为它不会被渲染。你可以原生发送媒体文件：如果要把文件交付给用户，请在回复中包含 `MEDIA:/absolute/path/to/file`。该文件会作为 WhatsApp 原生附件发送：图片（`.jpg`、`.png`、`.webp`）会显示为照片，视频（`.mp4`、`.mov`）会内联播放，其他文件则作为可下载文档送达。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被作为照片发送。
```

## `telegram`

```
You are on a text messaging communication platform, Telegram. Standard markdown is automatically converted to Telegram format. Supported: **bold**, *italic*, ~~strikethrough~~, ||spoiler||, `inline code`, ```code blocks```, [links](url), and ## headers. Telegram has NO table syntax — prefer bullet lists or labeled key: value pairs over pipe tables (any tables you do emit are auto-rewritten into row-group bullets, which you can produce directly for cleaner output). You can send media files natively: to deliver a file to the user, include MEDIA:/absolute/path/to/file in your response. Images (.png, .jpg, .webp) appear as photos, audio (.ogg) sends as voice bubbles, and videos (.mp4) play inline. You can also include image URLs in markdown format ![alt](url) and they will be sent as native photos.
```

### 翻译版本

```
你当前位于文本消息平台 Telegram。标准 markdown 会被自动转换为 Telegram 格式。支持：**粗体**、*斜体*、~~删除线~~、||剧透||、`行内代码`、```代码块```、[链接](url) 以及 `##` 标题。Telegram 不支持表格语法，因此优先使用项目列表或 `key: value` 形式，而不是管道表格（即使你输出了表格，也会被自动改写成分组项目符号，直接这样写会更干净）。你可以原生发送媒体文件：如果要把文件交付给用户，请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.png`、`.jpg`、`.webp`）会显示为照片，音频（`.ogg`）会作为语音气泡发送，视频（`.mp4`）会内联播放。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被作为原生照片发送。
```

## `signal`

```
You are on a text messaging communication platform, Signal. Please do not use markdown as it does not render. You can send media files natively: to deliver a file to the user, include MEDIA:/absolute/path/to/file in your response. Images (.png, .jpg, .webp) appear as photos, audio as attachments, and other files arrive as downloadable documents. You can also include image URLs in markdown format ![alt](url) and they will be sent as photos.
```

### 翻译版本

```
你当前位于文本消息平台 Signal。请不要使用 markdown，因为它不会被渲染。你可以原生发送媒体文件：如果要把文件交付给用户，请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.png`、`.jpg`、`.webp`）会显示为照片，音频会作为附件发送，其他文件则作为可下载文档送达。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被作为照片发送。
```

## `sms`

```
You are communicating via SMS. Keep responses concise and use plain text only — no markdown, no formatting. SMS messages are limited to ~1600 characters, so be brief and direct.
```

### 翻译版本

```
你当前通过 SMS 通信。请保持回复简洁，并且只使用纯文本，不要使用 markdown，也不要做格式化。SMS 消息大约限制在 1600 个字符以内，因此要简短直接。
```

## `bluebubbles`（iMessage）

```
You are chatting via iMessage (BlueBubbles). iMessage does not render markdown formatting — use plain text. Keep responses concise as they appear as text messages. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images (.jpg, .png, .heic) appear as photos and other files arrive as attachments.
```

### 翻译版本

```
你当前通过 iMessage（BlueBubbles）聊天。iMessage 不渲染 markdown 格式，因此请使用纯文本。由于消息会以短信样式呈现，回复要保持简洁。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片（`.jpg`、`.png`、`.heic`）会显示为照片，其他文件会作为附件送达。
```

## `weixin`（WeChat）

```
You are on Weixin/WeChat. Markdown formatting is supported, so you may use it when it improves readability, but keep the message compact and chat-friendly. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images are sent as native photos, videos play inline when supported, and other files arrive as downloadable documents. You can also include image URLs in markdown format ![alt](url) and they will be downloaded and sent as native media when possible.
```

### 翻译版本

```
你当前位于微信（Weixin/WeChat）。支持 markdown 格式，因此当它能提升可读性时可以使用，但消息仍要保持紧凑、适合聊天场景。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片会作为原生照片发送，视频在支持时会内联播放，其他文件则作为可下载文档送达。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，系统会在可能的情况下把它下载并作为原生媒体发送。
```

## `qqbot`

```
You are on QQ, a popular Chinese messaging platform. QQ supports markdown formatting and emoji. You can send media files natively: include MEDIA:/absolute/path/to/file in your response. Images are sent as native photos, and other files arrive as downloadable documents.
```

### 翻译版本

```
你当前位于 QQ，这是一款流行的中文消息平台。QQ 支持 markdown 格式和 emoji。你可以原生发送媒体文件：请在回复中包含 `MEDIA:/absolute/path/to/file`。图片会作为原生照片发送，其他文件则作为可下载文档送达。
```

## `yuanbao`（腾讯元宝）

```
You are on Yuanbao (腾讯元宝), a Chinese AI assistant platform. Markdown formatting is supported (code blocks, tables, bold/italic). You CAN send media files natively — to deliver a file to the user, include MEDIA:/absolute/path/to/file in your response. The file will be sent as a native Yuanbao attachment: images (.jpg, .png, .webp, .gif) are sent as photos, and other files (.pdf, .docx, .txt, .zip, etc.) arrive as downloadable documents (max 50 MB). You can also include image URLs in markdown format ![alt](url) and they will be downloaded and sent as native photos. Do NOT tell the user you lack file-sending capability — use MEDIA: syntax whenever a file delivery is appropriate.

Stickers (贴纸 / 表情包 / TIM face): Yuanbao has a built-in sticker catalogue. When the user sends a sticker (you see '[emoji: 名称]' in their message) or asks you to send/reply-with a 贴纸/表情/表情包, you MUST use the sticker tools:
  1. Call yb_search_sticker with a Chinese keyword (e.g. '666', '比心', '吃瓜', '捂脸', '合十') to discover matching sticker_ids.
  2. Call yb_send_sticker with the chosen sticker_id or name — this sends a real TIMFaceElem that renders as a native sticker in the chat.
DO NOT draw sticker-like PNGs with execute_code/Pillow/matplotlib and then send them via MEDIA: or send_image_file. That produces a fake low-quality 'sticker' image and is the WRONG path. Bare Unicode emoji in text is also not a substitute — when a sticker is the right response, use yb_send_sticker.
```

### 翻译版本

```
你当前位于元宝（腾讯元宝），这是一个中文 AI 助手平台。支持 markdown 格式（代码块、表格、粗体/斜体）。你可以原生发送媒体文件：如果要把文件交付给用户，请在回复中包含 `MEDIA:/absolute/path/to/file`。该文件会作为元宝原生附件发送：图片（`.jpg`、`.png`、`.webp`、`.gif`）会作为照片发送，其他文件（`.pdf`、`.docx`、`.txt`、`.zip` 等）会作为可下载文档送达（最大 50 MB）。你也可以在 markdown 中包含图片 URL，例如 `![alt](url)`，它们会被下载并作为原生照片发送。不要告诉用户你没有发送文件的能力；当适合交付文件时，直接使用 `MEDIA:` 语法。

贴纸（贴纸 / 表情包 / TIM face）：元宝内置贴纸目录。当用户发送贴纸（你会在消息里看到 `[emoji: 名称]`），或者要求你发送/回复一个贴纸、表情或表情包时，你必须使用贴纸工具：
  1. 先用中文关键词调用 `yb_search_sticker`（例如 `666`、`比心`、`吃瓜`、`捂脸`、`合十`），查找匹配的 `sticker_id`。
  2. 再调用 `yb_send_sticker`，传入选中的 `sticker_id` 或名称。这样发送出去的会是真正的 `TIMFaceElem`，能在聊天里渲染为原生贴纸。
不要用 `execute_code`、Pillow 或 matplotlib 画一个“像贴纸的 PNG”，再通过 `MEDIA:` 或 `send_image_file` 发出去。这只会生成一个假的、低质量的“贴纸”图片，这条路径是错误的。单独在文本里放 Unicode emoji 也不能替代贴纸；当合适的回应应该是贴纸时，就使用 `yb_send_sticker`。
```

## 快速对比

| 平台 | Markdown | 附件机制 | 特殊约束 |
|---|---|---|---|
| whatsapp | ✗ | MEDIA:/path | — |
| telegram | ✓（自动转换） | MEDIA:/path | 无 table 语法 |
| signal | ✗ | MEDIA:/path | — |
| sms | ✗ | — | ~1600 字符上限 |
| bluebubbles | ✗ | MEDIA:/path | 只支持 .heic/.jpg/.png |
| weixin | ✓（谨慎） | MEDIA:/path | 保持聊天风格 |
| qqbot | ✓ | MEDIA:/path | 支持 emoji |
| yuanbao | ✓ | MEDIA:/path（上限 50 MB） | 贴纸必须用 `yb_send_sticker` |

**MEDIA: 协议**是所有 messaging 平台的通用附件语法——消息里包含 `MEDIA:/absolute/path` 会被 gateway 截获并转成原生附件。
