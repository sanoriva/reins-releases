# Reins AI — installers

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

## Help

support@sanoriva.com · [Terms](https://reins.sanoriva.com/terms) · [Privacy](https://reins.sanoriva.com/privacy)
