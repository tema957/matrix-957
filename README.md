# <img src="assets/957-seal.webp" width="56" height="56" alt=""> 957

**English** · [Русский](README.ru.md)

957 is a messenger for Android, Windows and Linux. You get a **+957 number** and an encrypted account you can export to another device. Internet messaging is free. A message shows **Delivered** when the recipient’s device confirms receipt.

## Download 957

<!-- 957-platforms:v2:start -->
| Platform | Version | Download |
| --- | --- | --- |
| Android 8+ | 1.0.31 | [APK](https://github.com/tema957/matrix-957/releases/latest/download/957-community.apk) |
| Windows 10/11 x64 · manual update | 1.0.30 | [EXE](https://github.com/tema957/matrix-957/releases/download/windows-v1.0.30/957-messenger-windows-x64.exe) · [Release notes](https://github.com/tema957/matrix-957/releases/tag/windows-v1.0.30) |
| Windows 10/11 x64 + 957 Box | 1.0.26 | [ZIP](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.26/957-windows-box-x64-1.0.26.zip) |
| Linux Desktop x86-64 (glibc 2.35+) | 1.0.26 | [TAR.GZ](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.26/957-messenger-linux-x86_64-1.0.26.tar.gz) |
| Ubuntu Server amd64 | 1.0.26 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.26/957-node_1.0.26-1_amd64.deb) |
| Ubuntu Server arm64 | 1.0.26 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.26/957-node_1.0.26-1_arm64.deb) |
<!-- 957-platforms:v2:end -->

Android and desktop releases have separate version numbers. [Android release notes](https://github.com/tema957/matrix-957/releases/latest) · [All releases](https://github.com/tema957/matrix-957/releases)

### Install or update

- **Android.** For a new installation, open the APK from the table. Already using 957? Open **Settings → Updates → Download and install**, then confirm the update in Android. The app verifies the download and installs over your existing account and chats.
- **957 Keyboard.** If you use the separate keyboard, open **Settings → Tools → 957 Keyboard** after updating 957. Choose the update and confirm installation in Android.
- **Windows.** Open the x64 EXE. Windows may show **Unknown publisher** because the EXE lacks an Authenticode signature. The built-in 957 updater checks the signed update manifest and the file checksum.
- **Linux Desktop.** Extract the archive, open the extracted `957` folder and run `./957`.
- **Ubuntu Server.** Choose **amd64** for a 64-bit Intel or AMD machine, or **arm64** for a 64-bit ARM machine. The package provides the `957-node` command.

<details>
<summary>Updating an old Android installation signed with the previous key</summary>

On Android 9 or later, the in-app updater can select the migration APK for installations such as 0.44 that still use the previous signing key. If you need that file for a manual update, use the [one-time migration APK](https://github.com/tema957/matrix-957/releases/latest/download/957-migrate-android9.apk).

</details>

## Inside the app

Find a contact by their +957 number and open a chat. **Network 957** also lets participants host sites and offer VPN connections. On Android, **Profile → 957 PAY** opens the optional wallet, and **Settings → Language** lets you choose a language or follow the device setting.

GitHub hosts the official installers, signed update manifests and release notes. The app registers devices with the 957 registrar over Tor.
