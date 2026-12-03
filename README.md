# Reins — installers

This repository only holds the installers of [Reins](https://reins.sanoriva.com), by Sanoriva. There is no code here.

Download Reins from its website: **https://reins.sanoriva.com/download**

| System  | Where                                                                                     |
| ------- | ----------------------------------------------------------------------------------------- |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9NWDJ7TKL68N)                         |
| Linux   | [AppImage](https://github.com/sanoriva/reins-releases/releases/latest/download/Reins-linux-x64.AppImage) (any distribution) · [.deb](https://github.com/sanoriva/reins-releases/releases/latest/download/Reins-linux-amd64.deb) (Ubuntu, Debian) |
| macOS   | Coming soon                                                                               |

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

## Help

support@sanoriva.com · [Terms](https://reins.sanoriva.com/terms) · [Privacy](https://reins.sanoriva.com/privacy)
