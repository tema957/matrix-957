**English** · [Русский](README.ru.md)　／　[Download 957](#download-957) · [All releases](https://github.com/tema957/matrix-957/releases)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.webp"><img src="assets/banner-en.webp" width="100%" alt="957 on three phones: a bakery site, a chat and a game"></picture></p>

# 957 · The server in your pocket

**957 is a free messenger in which your own phone delivers your letters, keeps your site online and plays your music to friends.**

You text a friend, “Want to play?” They tap the address in the chat, and the game loads from the very phone you typed on. You didn’t rent a server for it. Every phone and computer running 957 is a node of the network behind Tor, and you get a **+957 number** of your own.

## Download 957

<!-- 957-platforms:v2:start -->
| Platform | Version | Download |
| --- | --- | --- |
| Android 8+ | 1.0.47 | [APK](https://github.com/tema957/matrix-957/releases/latest/download/957-community.apk) |
| Windows 10/11 x64 | 1.0.46 | [EXE](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.46/957-messenger-windows-x64.exe) |
| Linux Desktop x86-64 (glibc 2.35+) | 1.0.46 | [TAR.GZ](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.46/957-messenger-linux-x86_64-1.0.46.tar.gz) |
| Ubuntu Server amd64 | 1.0.46 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.46/957-node_1.0.46-1_amd64.deb) |
| Ubuntu Server arm64 | 1.0.46 | [DEB](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.46/957-node_1.0.46-1_arm64.deb) |
<!-- 957-platforms:v2:end -->

Android and desktop releases have separate version numbers. [Install or update](#install-or-update) · [Android release notes](https://github.com/tema957/matrix-957/releases/latest) · [All releases](https://github.com/tema957/matrix-957/releases)

## Your phone is the server

A small bakery needs a page with today’s menu. The owner adds a photo, writes a few lines, picks who may visit and drops the `.957` address into a chat. The guest gets the page straight from the owner’s phone. A `.957` address opens inside the 957 app, so the guest needs it too.

In our latest check between two devices, a project usually opened in about seven seconds. Your device has to be reachable when a new guest arrives.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/board-site-en-dark.webp"><img src="assets/board-site-en.webp" width="100%" alt="The publishing page of the Warm Bread site and how the site itself looks"></picture></p>

You can share a game by address too. We published a map of Pharos, our tower defense game, from an Android phone, opened it on a tablet, placed three towers and met the first wave. Once the map has loaded, a round can be finished even if the author’s phone goes offline.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="assets/screens/game-pharos-ru.webp"><img src="assets/screens/game-pharos-ru.webp" width="320" alt="Pharos 957: towers and a lighthouse during the first wave, Russian interface"></a><br><sub>Pharos: six waves, one lighthouse <i>(Russian interface)</i></sub></td>
<td width="50%" align="center" valign="top"><a href="assets/screens/game-orbit-en.webp"><img src="assets/screens/game-orbit-en.webp" width="320" alt="Orbit, a mini-app game: a small ship flying toward a planet"></a><br><sub>Orbit in the author’s preview</sub></td>
</tr>
</table>

Start from a template for a shop, a blog, an album or a portfolio, or import a folder with `index.html`. An order from your shop reaches you as a private letter, and the buyer sees all of it before sending.

## “Delivered” means delivered

Your friend is on a train and the signal drops at every hill. Your letter waits, then leaves when he is back. We switched off the receiver’s Wi-Fi for a minute, three times over: the letters arrived 51, 53 and 58 seconds after it returned. The word **Delivered** appears only after a receipt signed by the other person’s device.

A broken file transfer picks up where it stopped. On Android, the percentage shows what is already stored on the other side. Voice messages run up to five minutes. Listen first if you like: nothing leaves your phone until you press Send.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="assets/screens/chat-en.webp"><img src="assets/screens/chat-en.webp" width="320" alt="A chat with a song card, a voice message and the word Delivered"></a><br><sub>Letters, a song and a voice message in one chat</sub></td>
<td width="50%" align="center" valign="top"><a href="assets/screens/voice-ru.webp"><img src="assets/screens/voice-ru.webp" width="320" alt="Recording a voice message, six seconds in, Russian interface"></a><br><sub>Recording a voice message <i>(Russian interface)</i></sub></td>
</tr>
</table>

Between current versions, two locks guard every letter: the well-tested X25519 and the post-quantum ML-KEM-768. The chat or the letter’s details tell you which protection was used.

## Songs play straight from the author’s phone

Anya recorded a song and opened it to three friends. A card landed in the chat, and the sound came from her phone. Before sharing, she saw the page exactly as a guest would. If she changes her mind, she closes access. In our check the listener’s music stopped 1.3 seconds later.

A recording can also outlast its author’s battery. While the author is offline, the song comes from another device that has agreed to keep a copy. The author sees that copy and can end the sharing.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="assets/screens/music-en.webp"><img src="assets/screens/music-en.webp" width="320" alt="957 Music library with five tracks, covers and a playback queue"></a><br><sub>957 Music: your library and queue</sub></td>
<td width="50%" align="center" valign="top"><a href="assets/screens/music-who-ru.webp"><img src="assets/screens/music-who-ru.webp" width="320" alt="Choosing which contacts may listen to a recording, Russian interface"></a><br><sub>The author picks the listeners <i>(Russian interface)</i></sub></td>
</tr>
</table>

For now only WAV recordings can be opened to others. If the author loses the network, the song falls silent, and once they are back it goes on from the same place.

## A curious glance finds the weather

Your phone is on the table and someone taps the icon. Rain, six degrees, an hourly forecast. The home screen and the list of recent apps say Weather too, and notifications about new letters stop coming.

The app also has a page called **What stays visible**. It says plainly that Android still knows 957 by name. It will show it in the phone’s settings and sometimes in the notification shade: above Weather’s own background notice, or while a VPN is on. The cover helps against a passing glance. It won’t survive a careful search of the phone.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="assets/screens/weather-ru.webp"><img src="assets/screens/weather-ru.webp" width="320" alt="Weather screen for Istanbul: 6 degrees, rain and an hourly forecast, Russian interface"></a><br><sub>The forecast is real <i>(Russian interface)</i></sub></td>
<td width="50%" align="center" valign="top"><a href="assets/screens/weather-visible-ru.webp"><img src="assets/screens/weather-visible-ru.webp" width="320" alt="The page that lists what Android still shows, Russian interface"></a><br><sub>So is the list of what stays visible</sub></td>
</tr>
</table>

## It looks for a way when Tor is blocked

Some networks let a connection to a Tor bridge through and silently cut it a second later. 957 notices within seconds and moves on to another bridge. It finds out by itself which ones answer where you are.

On a home network where all five built-in bridges were silent, a phone that had connected before got back online eight times out of eight, in 7 to 12 seconds. The very first connection usually takes 10 to 40. If you have a bridge of your own, paste its line under **957 Network → Tor bridge**. We couldn’t test every network in the world, so tell us if yours is a hard one.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="assets/screens/network-en.webp"><img src="assets/screens/network-en.webp" width="320" alt="957 Network page: connection, Tor bridges obfs4 and WebTunnel in use, connection map"></a><br><sub>957 Network shows which bridges are in use</sub></td>
<td width="50%" align="center" valign="top"><a href="assets/screens/number-ru.webp"><img src="assets/screens/number-ru.webp" width="320" alt="First start: Tor bridge, registration, number received, Russian interface"></a><br><sub>First start: bridge, registration, number <i>(Russian interface)</i></sub></td>
</tr>
</table>

## The ordinary web, but through Tor

Besides your friends’ sites there is everything else. 957 now has a browser for that, **957 Browser**. It opens ordinary sites and .onion addresses and looks words up with Startpage and Brave. The browser itself has no permission to use the internet: every page is brought to it by the Tor inside 957. If the link to Tor breaks, loading stops. It will not go around Tor, even when a page asks for it.

Under the address you see which way the tab goes. Camera, microphone and location are given to one site for ten minutes or an hour, and you take them back whenever you like. **Close the session** wipes tabs, sign-ins and everything sites have stored.

Some sites turn visitors from Tor away. In that case try **Other relays for this tab**. Calls through websites don’t work yet.

<a href="assets/screens/browser-way-ru.webp"><img src="assets/screens/browser-way-ru.webp" width="100%" alt="First page of 957 Browser: a drawing of the way from you through a bridge and Tor to the site, Russian interface"></a>
<p align="center"><sub>The way of a page through Tor <i>(Russian interface)</i></sub></p>

<p align="center"><a href="assets/screens/browser-site-ru.webp"><img src="assets/screens/browser-site-ru.webp" width="320" alt="A Wikipedia article in 957 Browser with the way through Tor under the address"></a><br><sub>An ordinary site in 957 Browser</sub></p>

## A free VPN, from people

One member lets others reach the internet through their phone. Another connects. You see whose node it is, and you can send just one app through it. If the link breaks, 957 can keep that app offline until you decide what to do.

Nobody shares by accident: it starts after explicit consent and stops whenever you like. Pick the node of someone you trust, because your traffic will leave through their connection.

<p align="center"><a href="assets/screens/vpn-consent-en.webp"><img src="assets/screens/vpn-consent-en.webp" width="480" alt="Consent before sharing a VPN: sites will see your address and you can stop at any time"></a></p>

## Your own forum, no command line

**957 Box** starts a real Linux server on your computer. Choose memory, cores and a project, then press the start button. Ready to go: a forum, a library with private shelves, a workshop with roles, and Orbits, a game for two. Guests come in from Android phones through a `.957` address. On the first start 957 offers to download the Box environment from GitHub. One server runs at a time.

Here is how we tried it. One phone started a topic, a tablet replied, we restarted the server, and both texts were still there. With the processor 66 to 84 percent busy, ten forms out of ten reached the site, none of them twice.

<a href="assets/screens/pc-box-ru.webp"><img src="assets/screens/pc-box-ru.webp" width="100%" alt="957 Box on a computer: memory, cores, disk and the Forum project chosen, with a start button below, Russian interface"></a>

For Android there is a separate 957 Box app with a small Linux and a console, installed from inside 957. The ready-made forum and library are on the computer only for now.

## 957 PAY: the keys stay with you

Sometimes you like someone’s site or game enough to thank its author with more than words. That is what the wallet is for. It is optional: letters, sites, music and members’ VPN are free and work without it.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/board-pay-en-dark.webp"><img src="assets/board-pay-en.webp" width="100%" alt="957 PAY: the wallet, three kinds of card and a transfer before signing"></picture></p>

- **Three kinds of card.** An everyday one. A cold one, whose key is made with the network off. And a watch-only card that shows a balance and cannot spend it.
- **The key lives on your device.** Before saving it, the phone asks you to confirm that you are you. On a computer, the first card of a new account can only be made while the network is off.
- **You read first and sign second.** Sum, network, recipient and fee reserve share one page before the signature.
- **Paying twice by accident is harder.** While the fate of the last transfer is unknown, 957 won’t send a new one. Earlier transfers are listed in the journal.
- **Support the author.** Authors can add their own addresses to a project. 957 shows the address in full and sends nothing until you confirm.
- **A backup under your password.** The `.957wallet` file is separate from your account file. In our Linux check it brought back the same addresses in all ten networks, and it refused a wrong password.

**Good to know.** Only you have the recovery words. If the words, the device and your `.957wallet` backup with its password are all gone, nobody can restore access, and that includes us. A finished transfer can’t be undone. It moves real money, and the network charges a fee. Make your first one small, and check the network and the address.

<details>
<summary>More of 957 PAY: supporting an author, the journal, a coin page</summary>

<table>
<tr>
<td width="33%" align="center" valign="top"><a href="assets/screens/pay-support-address-en.webp"><img src="assets/screens/pay-support-address-en.webp" width="260" alt="Address of a project’s author with a warning that a transfer cannot be taken back"></a><br><sub>Support the author</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/pay-journal-en.webp"><img src="assets/screens/pay-journal-en.webp" width="260" alt="Transfer journal: carried out, not carried out, refused by the network"></a><br><sub>Transfer journal</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/pay-card-en.webp"><img src="assets/screens/pay-card-en.webp" width="260" alt="Solana page with the balance and the Send and Receive buttons"></a><br><sub>A coin’s page</sub></td>
</tr>
</table>

</details>

*People, sums, rates and cards in these pictures are fictional.*

## A big screen for long conversations

Some answers deserve a real keyboard. 957 runs on Windows and on a Linux desktop, and as a node without a window on Ubuntu Server. Photos and files of up to 8 MB go straight into the chat once the other person agrees. We tried letters between Windows, a phone and a tablet: twenty out of twenty arrived, the slowest in 26 seconds.

The window speaks English and Russian. You can make the text larger, change the theme, and write and send a letter without touching the mouse. If a file transfer breaks off, it goes on from the same place. Connection diagnostics tells you in one sentence what is happening and what you can do.

<a href="assets/screens/pc-chat-ru.webp"><img src="assets/screens/pc-chat-ru.webp" width="100%" alt="957 on a computer: list of chats and a conversation with a photo inside, Russian interface"></a>

*The desktop app in Russian.*

## 17 languages

English, German, Kazakh, Arabic from right to left… The app follows your phone’s language or the one you pick, and a new language takes effect at once.

<table>
<tr>
<td width="33%" align="center" valign="top"><a href="assets/screens/languages-ru.webp"><img src="assets/screens/languages-ru.webp" width="260" alt="Choosing the interface language"></a><br><sub>Choosing a language</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/chat-ru.webp"><img src="assets/screens/chat-ru.webp" width="260" alt="The same chat in Russian"></a><br><sub>The same chat in Russian</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/settings-ar.webp"><img src="assets/screens/settings-ar.webp" width="260" alt="957 settings in Arabic, right to left"></a><br><sub>Settings in Arabic</sub></td>
</tr>
</table>

## A few more screens

<table>
<tr>
<td width="33%" align="center" valign="top"><a href="assets/screens/chats-en.webp"><img src="assets/screens/chats-en.webp" width="260" alt="List of chats with search, sites and tools"></a><br><sub>Chats</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/site-published-en.webp"><img src="assets/screens/site-published-en.webp" width="260" alt="Published site with its address, sharing and a QR code"></a><br><sub>A site ready to share</sub></td>
<td width="33%" align="center" valign="top"><a href="assets/screens/profile-ru.webp"><img src="assets/screens/profile-ru.webp" width="260" alt="Profile card with a +957 number, Russian interface"></a><br><sub>Profile <i>(Russian interface)</i></sub></td>
</tr>
</table>

<a href="assets/screens/pc-tools-ru.webp"><img src="assets/screens/pc-tools-ru.webp" width="100%" alt="Catalogue of 957 tools on a computer, Russian interface"></a>

*Open any picture at full size. These are real 957 screens. The people, letters, numbers, songs and shops in them are fictional, and we have hidden the wallet addresses.*

## What makes 957 different

| Question | 957’s answer |
| --- | --- |
| Where is my site kept? | On your phone or computer |
| What does “Delivered” mean? | The other person’s device has signed a receipt |
| Where does the music play from? | The author’s device, or one that agreed to keep the recording |
| What if Tor is blocked? | 957 looks for a bridge that answers on your network, and you can add your own |
| Can I open an ordinary site? | Yes, in 957 Browser, and only through Tor |
| Where are the wallet keys? | On your device |
| What do letters, sites and members’ VPN cost? | Nothing |

## What you control

- **Your conversations.** Find someone by their +957 number. Choose the route of your letters: automatic, direct only or through the 957 relay only. Your encrypted account can move to another device as a file.
- **Your audience.** Keep a draft to yourself, invite chosen contacts, share a link or open the site to everyone. A project can be paused and brought back at the same address.
- **Your connection.** Inside **957 Network** you can choose a member’s VPN or volunteer your own. If you share, someone else’s traffic will use your internet connection.
- **Your storage.** Saved pages, pictures, music and mini-app entries can be cleared group by group. You see what will go before it goes.
- **What you open.** 957 rebuilds another member’s page, keeping only safe content, and shows it cut off from the internet.

### What 957 can’t do yet

- **Live without the registrar.** Registration and finding new people depend on the 957 registrar. Devices that know each other already keep in touch without it: in our trial two devices could not reach it for three days, and letters still arrived in 6 to 7 seconds.
- **Hide everything.** The text of your letters is encrypted. The 957 registrar and relay may be able to see who is in touch with whom. The app checks for updates directly on GitHub, outside Tor.
- **Open a .957 address in an ordinary browser.** A guest needs the 957 app.
- **Take back a copy.** Closing access stops new requests. What a visitor has already saved stays with them.
- **Show you an outside audit.** Nobody independent has reviewed 957’s security yet.
- **Be the same everywhere.** Voice messages, Weather mode, music for friends and the stored-file percentage are on Android only for now. A forum in 957 Box runs on a computer and is visited from Android. We have built and checked the ARM64 package but have not run it on a real device yet.
- **Install without questions.** The APK comes from GitHub, so Android will ask you to allow the installation and may offer to scan it.

## Install or update

- **Android.** For a new installation, open the [APK from the table](#download-957). Already using 957? Open **Settings → Updates → Download and install**, then confirm the update in Android. The app verifies the download and installs over your existing account and chats.
- **957 Keyboard.** If you use the separate keyboard, open **Settings → Tools → 957 Keyboard** after updating 957. Choose the update and confirm installation in Android.
- **Windows.** Open the x64 EXE. Windows may show **Unknown publisher** because the EXE lacks an Authenticode signature. The built-in 957 updater checks the signed update manifest and the file checksum.
- **Linux Desktop.** Extract the archive, open the extracted `957` folder and run `./957`.
- **Ubuntu Server.** Choose **amd64** for a 64-bit Intel or AMD machine, or **arm64** for a 64-bit ARM machine. The package provides the `957-node` command.

<details>
<summary>Updating an old Android installation signed with the previous key</summary>

On Android 9 or later, the in-app updater can select the migration APK for installations such as 0.44 that still use the previous signing key. If you need that file for a manual update, use the [one-time migration APK](https://github.com/tema957/matrix-957/releases/latest/download/957-migrate-android9.apk).

</details>

On Android, the wallet is under **Profile → 957 PAY** and the language under **Settings → Language**.

GitHub hosts the official installers, signed update manifests and release notes.

---

<p align="center"><img src="assets/957-seal.webp" width="96" alt="The 957 seal"></p>

<p align="center"><b>Anonymity, security and freedom</b> guide 957.<br><a href="#download-957">Download 957</a> · <a href="https://github.com/tema957/matrix-957/releases">All releases</a></p>
