**English** · [Русский](README.ru.md)　／　[Download 957](#download-957) · [All releases](https://github.com/tema957/matrix-957/releases)

# 957 · Your phone can be the server

You text a friend, “Want to play?” They open the game on a tablet. **The game loads from the very phone you sent the message from.**

957 is a free messenger for Android, Windows and Linux. It gives you a **+957 number** for conversations and a place to publish a site or a game on your own device. You can do this without renting a server. We want publishing something of your own to feel as easy as sending a message.

![A contact’s recent messages, the Orbit game and the site editor in 957](assets/screens/957-showcase.png)

<p align="center"><a href="assets/screens/profile.png">Contact profile</a>　·　<a href="assets/screens/orbit.png">Orbit</a>　·　<a href="assets/screens/editor.png">Site editor</a></p>

## Download 957

<!-- 957-platforms:v2:start -->
| Platform | Version | Download |
| --- | --- | --- |
| Android 8+ | 1.0.40 | [APK](https://github.com/tema957/matrix-957/releases/latest/download/957-community.apk) |
| Windows 10/11 x64 | 1.0.37 | [EXE](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.37/957-messenger-windows-x64.exe) |
| Linux Desktop x86-64 (glibc 2.35+) | 1.0.37 | [TAR.GZ](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.37/957-messenger-linux-x86_64-1.0.37.tar.gz) |
| Ubuntu Server amd64 | 1.0.37 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.37/957-node_1.0.37-1_amd64.deb) |
| Ubuntu Server arm64 | 1.0.37 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.37/957-node_1.0.37-1_arm64.deb) |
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

On Android, you’ll find the optional wallet under **Profile → 957 PAY**. You can message people for free without setting up a wallet. In **Settings → Language**, choose your preferred language or follow the device setting.

## A lighthouse running on a phone

We published **Pharos 957**, a tower defense game, on an Android phone. On a tablet we opened its `.957` address, placed three towers and started the first wave. The phone served the game. Once the map loaded, we could finish the round on the tablet even if the phone went offline.

You can try the same idea with a page of your own. Create a draft, add a photo or import a folder with `index.html`. Preview it, pick who can open it and share its address inside 957. The hosting device needs to be reachable for a new visitor to load the page.

| Publish a project | Choose who can visit | Play Pharos |
| :---: | :---: | :---: |
| [![Shop page with draft preview and publish controls](assets/screens/projects.png)](assets/screens/projects.png) | [![A site restricted to selected contacts](assets/screens/access.png)](assets/screens/access.png) | [![First wave approaching the lighthouse in Pharos 957](assets/screens/pharos.png)](assets/screens/pharos.png) |

*Open any screenshot at full size. These English interface examples come from several Android builds and game previews. The sample profile and address are fictional.*

## What you control

- **Your conversations.** Find someone by their +957 number. A message can wait in the queue when the connection drops. **Delivered** appears after the recipient’s device confirms receipt. You can export your encrypted account to another device.
- **Your audience.** Keep a draft on your device, invite selected contacts or publish a site. Closing access stops new requests. Copies visitors already saved stay with them.
- **Your connection.** Inside **957 Network**, you can choose a participant’s VPN or volunteer your own connection. Sharing your connection is opt-in. Someone else’s traffic will use your internet connection.
- **Your music.** On Android, 957 Music lets you play tracks in the background and see the size of each download.

## How far can a phone go?

We booted Alpine Linux on an Android phone using **957 Box** and hosted a site inside Linux. A tablet opened the page through 957. When access expired, the tablet could no longer fetch it. Linux kept running. This required a separate experimental build of Box.

**Anonymity, security and freedom** guide the project. Devices register through Tor. Messages can travel between devices over Tor or use a relay. Registration and discovery still rely on the 957 registrar. Our next goal is for trusted contacts to keep reaching each other even if that service goes down.

GitHub hosts the official installers, signed update manifests and release notes. Features vary by platform.
