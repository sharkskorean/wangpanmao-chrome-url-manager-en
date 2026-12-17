# Wangpanmao URL Batch Manager — Chrome Extension (English Description)

> 🇬🇧 **This repository only holds the English description.** The source code, all releases and every update live in the Chinese repository — please download from there so everything stays in one place.
>
> 👉 **中文版仓库（源码 / 下载 / 更新都在这里）**: [sharkskorean/wangpanmao-chrome-url-manager](https://github.com/sharkskorean/wangpanmao-chrome-url-manager)

A **Chrome extension** that copies every tab URL in the current window with one click, opens a list of URLs in bulk, and doubles as a **URL bookmark manager** — save links into categories and open them when you need them. It replaces the classic `Copy All URLs` + `Bulk URL Opener` pair with a single Manifest V3 extension. **The UI is bilingual (Chinese + English) and switches automatically to your browser language.**

![Copy tab](screenshots/popup-copy.png)

## Download

Both links point to the same package in the Chinese repository:

| | Link |
| --- | --- |
| **中文下载地址** (Chinese download) | [Releases · wangpanmao-chrome-url-manager](https://github.com/sharkskorean/wangpanmao-chrome-url-manager/releases/latest) |
| **English download** | [Releases · wangpanmao-chrome-url-manager](https://github.com/sharkskorean/wangpanmao-chrome-url-manager/releases/latest) |

- Latest version: **v1.5.2**
- Package: `wangpanmao-url-manager_v1.5.2.zip` (unzip → load unpacked)
- **Language:** the popup, the extension name/description and the right-click menu follow your browser language — English browsers get an English UI, Chinese browsers get a Chinese UI, no setting needed. The screenshots below are the English UI.

## What it does

- **Copy URLs** — list every tab in the current window (title + URL), copy them in one click, one per line. Default output is URLs only; optional `Title - URL`, Markdown, JSON or a custom template (`{title}` `{url}` `{index}`). Shortcut `Alt + C`.
- **Bulk open** — paste a pile of URLs (extra titles or notes are fine, URLs are detected automatically) and open them all as tabs, with an optional delay. Accepts `http(s)://`, `www.` prefixes and bare domains. Shortcut `Alt + V`.
- **URL library / bookmark manager** — ships with a ready-made **Wallpapers** category holding 10 curated sites (English sites on English browsers), so there is something to click right after install. Categorize saved links (Wallpapers / Marketplace / Social / Unsorted, plus your own categories), search them, click to open one or tick several and open in bulk. Opened items are marked with a green bar and an "Opened 10:08" badge.
  - **After opening a URL**: *Keep* (default, only mark it) or *Remove from library*.
  - **Duplicate check**: URLs already open in the current window are focused instead of opened again.
  - **Import**: paste a big messy blob and only the URLs are extracted — inline text becomes the title, share-code noise is trimmed, duplicates merged, lines without a URL ignored.
- Right-click any page → **Save to the URL library**.
- Everything is stored locally in `chrome.storage.local`; nothing is uploaded anywhere.

![URL library](screenshots/popup-library.png)

![Bulk open](screenshots/popup-open.png)

![Import](screenshots/popup-import.png)

## Install (load unpacked)

1. Download the ZIP from the releases page linked above and unzip it
2. Open Chrome → `chrome://extensions`
3. Turn on **Developer mode** (top right)
4. Click **Load unpacked** and select the unzipped folder (it contains `manifest.json`)
5. Pin **Wangpanmao URL Batch Manager** from the puzzle menu (shown as 网盘猫URL批量管理 on Chinese browsers)

> To update, replace the folder contents and hit **Reload** on the extension card.

## Permissions

| Permission | Why |
| --- | --- |
| `tabs` | Read tab titles and URLs — the core of the copy feature |
| `storage` | Keep the URL library and settings on your machine |
| `contextMenus` | The right-click "Save to URL library" item |
| `clipboardRead` / `clipboardWrite` | Copy URLs, paste into the importer |
| `offscreen` | Writing to the clipboard from a hidden document (Manifest V3 requirement) |
| Host access | Only reads the current tab's address when you click Copy or open the popup |

## Privacy

No network calls, no analytics, no uploads. Your URL library stays in local browser storage. Full text: [PRIVACY.md](PRIVACY.md).

## What's new

- **v1.5.2** — presets point at real pages of our wallpaper site (home + latest 9), banner copy no longer undersells the site
- **v1.5.1** — opens a welcome page on first install (what's new + our sites), preset library now points at our own wallpaper site only
- **v1.5.0** — ships with a ready-made **Wallpapers** category of 10 curated sites (our own wallpaper site's pages)
- **v1.4.0** — bilingual UI that follows your browser language (one package, no setting)
- **v1.3.1** — selection clears after opening; already-open URLs are focused instead of opened twice
- **v1.3.0** — Import: paste a messy blob, only the URLs are kept
- Full changelog: [Chinese repository](https://github.com/sharkskorean/wangpanmao-chrome-url-manager#更新日志)

## More

- Full Chinese documentation, changelog and source: [Chinese repository](https://github.com/sharkskorean/wangpanmao-chrome-url-manager)
- Author: Wangpanmao · [wangpanmao.com](https://wangpanmao.com/)
- License: MIT
