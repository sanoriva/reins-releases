# Reins AI — the OpenAI Skydive alternative for Windows and Linux

An AI agent that works on your computer, with the model you choose, only where you allow it.

[![Watch the 1:36 demo of Reins AI](media/reins-ai-demo.jpg)](https://youtu.be/LsSJc7xGhcI)

Watch the demo on [YouTube](https://youtu.be/LsSJc7xGhcI) (1:36).

## Why Reins AI

- **Confidential mode:** hides personal data (names, addresses, phone numbers, ID and passport numbers, tax and account numbers…) in what your AI reads, behind marks such as [Name 1] or [Phone 2]. You choose what is hidden, so you can work on documents without your AI provider seeing the real data
- **Private data by name:** your IBAN, card or passwords are kept on your computer, encrypted. Your AI asks for one by its name, such as «Home IBAN», and Reins AI types it for it: your AI never sees the value, and Reins AI asks you on the screen first, unless you told it not to ask again there
- **Only the apps and websites you allow:** your AI only sees and uses the ones in your list
- **You stay in control:** before it sends, buys, deletes or publishes, your AI shows you what it will do and waits for your yes, and one button takes control back at once
- **Universal control:** your AI sees the window and uses the mouse and keyboard, in the browser and in your apps
- **AI work:** it works in the background without taking your screen, watches pages for you («tell me when Ana replies») and can undo the last thing it did in the browser
- **Bring your own model:** your own AI agent, such as Claude Code or Codex, or an AI by API with your own key: Claude, OpenAI, Gemini, OpenRouter, DeepSeek, Ollama on your computer and more (models that can see pictures)
- **Windows and Linux today**, macOS coming soon

## Features

- **Memory:** remembers what you talk about and what it does, and learns from its mistakes
- **Routines:** do something once, then ask your AI for it again by name; or show it how in the browser yourself
- **Documents and whiteboard:** texts, spreadsheets, presentations and a whiteboard that your AI makes and changes while you watch, or you change by hand; saved for Word, Excel, PowerPoint or as a PDF
- **Voice:** talk to your AI and it answers, with the voice and language you choose; it keeps hearing you while it works
- **AI ↔ web bridge:** with the Chrome extension your AI reads and uses the websites you allow; websites can also connect to it with the `@reins-ai` libraries
- **MCP:** use Reins AI from Claude Code, Codex or any AI that speaks MCP

This repository only holds the installers of [Reins AI](https://reins.sanoriva.com), by Sanoriva. There is no code here.

Download Reins AI from its website: **https://reins.sanoriva.com/download**

| System  | Where | Requires |
| ------- | ----- | -------- |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9NWDJ7TKL68N) | Windows 10 (1809) or 11, 64-bit |
| Linux   | [AppImage](https://github.com/sanoriva/reins-releases/releases/latest/download/Reins-linux-x64.AppImage) (any distribution) · [.deb](https://github.com/sanoriva/reins-releases/releases/latest/download/Reins-linux-amd64.deb) (Ubuntu, Debian) | 64-bit; an X11 session for your AI to use the mouse and keyboard |
| macOS   | Coming soon | |

Each [release](https://github.com/sanoriva/reins-releases/releases) says what it works with.

## Linux

**AppImage:** make it executable and open it.

```sh
chmod +x Reins-linux-x64.AppImage
./Reins-linux-x64.AppImage
```

**.deb:**

```sh
sudo apt install ./Reins-linux-amd64.deb
```

Each release has a `SHA256SUMS.txt` to check the download:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Chrome extension

The [Reins AI extension](https://chromewebstore.google.com/detail/reins/cmeggfhbgcdjhlglchfbljiddgpooklc) for Chrome lets your AI read
and use the websites you allow in Reins AI, even those that were not made for it, and handle your tabs.

## For developers: connect your website

Your website can offer its content and actions to the user's AI. You only need one library:

| Library | For |
| ------- | --- |
| [`@reins-ai/web`](https://www.npmjs.com/package/@reins-ai/web) | Any website: plain JavaScript, React, Vue… |
| [`@reins-ai/angular`](https://www.npmjs.com/package/@reins-ai/angular) | Angular 21 (it brings `@reins-ai/web`) |
| [`@reins-ai/contract`](https://www.npmjs.com/package/@reins-ai/contract) | The protocol between your website and Reins AI. `@reins-ai/web` brings it: you do not install it yourself |

Guide: **https://developers.sanoriva.com/reins**

## Compatibility

Reins AI, the extension and the libraries speak a **protocol** with a version number. Each one accepts a range of
versions, and they work together while they share one: a website does not stop working because Reins AI or the library
was updated first. The number only goes up for incompatible changes, and the old one keeps being accepted for a while.
If two pieces share none, the page or the extension says which one to update.

Reins AI is not affiliated with OpenAI. Skydive is a trademark of OpenAI.

## Help

support@sanoriva.com · [Terms](https://reins.sanoriva.com/terms) · [Privacy](https://reins.sanoriva.com/privacy)
