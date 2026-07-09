# Privacy Policy · 隐私政策

**Context Vocab Companion**
Last updated / 最后更新：2026-07-07

## 中文

### 数据存在哪里

本扩展默认**完全本地运行**。你的生词、原句、上下文、复习记录和设置只保存在你浏览器的本地存储（IndexedDB / extension storage）中。我们没有服务器，不收集、不上传、不出售任何数据，也不含任何统计或广告 SDK。

### 唯一的联网场景：可选的 AI 助手

AI 语境助手默认**关闭**。只有你在设置页主动开启并填入自己的 API key 后，扩展才会在你查词或检查造句时，把**当前所选单词和它所在的句子**发送到你自己配置的接口（OpenAI 或 DeepSeek 等 OpenAI 兼容服务）。

- API key 只保存在你的本机，不会发给我们（我们也没有服务器可收）。
- 发送内容仅限当前查询所需的词与句子，不包含浏览历史或整个网页。
- 关闭 AI 开关后，扩展恢复 100% 本地运行。
- 第三方接口如何处理这些请求，适用其各自的隐私政策（OpenAI / DeepSeek）。

### 权限说明

- `storage`：保存生词本、复习进度和设置。
- `api.openai.com` / `api.deepseek.com` 访问权限：仅用于上述可选 AI 功能。
- 内容脚本：用于在你划选单词时显示查词卡片；不读取、不记录页面其他内容。

### 数据删除与迁移

设置页提供 Export JSON（导出全部数据）、Import JSON（恢复备份）和 Clear data（一键清空）。卸载扩展会由浏览器删除全部本地数据（建议先导出备份）。

### 联系方式

qxiaopi1025@gmail.com

## English

### Where your data lives

This extension is **local-first by default**. Your saved words, source sentences, context, review history and settings are stored only in your browser's local storage (IndexedDB / extension storage). We run no servers, collect nothing, upload nothing, sell nothing, and bundle no analytics or ads SDKs.

### The only network feature: the optional AI assistant

The AI context assistant is **off by default**. Only after you enable it in Settings and enter your own API key will the extension send **the currently selected word and its sentence** to the endpoint you configured (OpenAI, DeepSeek, or any OpenAI-compatible service) when you look up a word or check a practice sentence.

- Your API key stays on your device; it is never sent to us (there is no "us" server to send it to).
- Only the word and sentence needed for the current query are sent — never your browsing history or full pages.
- Turn the toggle off and the extension is 100% local again.
- Requests to third-party APIs are governed by their own privacy policies (OpenAI / DeepSeek).

### Permissions

- `storage`: saves your vocabulary, review progress and settings.
- Host access to `api.openai.com` / `api.deepseek.com`: used only for the optional AI feature above.
- Content script: shows the lookup card when you select a word; it does not read or record anything else on the page.

### Deleting or moving your data

Settings provides Export JSON (full backup), Import JSON (restore) and Clear data. Uninstalling the extension makes the browser delete all local data — export a backup first.

### Contact

qxiaopi1025@gmail.com
