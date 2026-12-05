<!-- 957-downloads:start -->
# 957

## Downloads · Скачать

| Platform | Download | Версия |
| --- | --- | --- |
| Windows 10 / 11 · x64 | [**Download for Windows · Скачать EXE**](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.16/957-messenger-windows-x64.exe) | 1.0.16 |
| Android 8+ | [**Download for Android · Скачать APK**](https://github.com/tema957/matrix-957/releases/download/v1.0.16/957-community.apk) | 1.0.16 |
| Android 9+ · from 0.44 / переход с 0.44 | [One-time migration · Переходный APK](https://github.com/tema957/matrix-957/releases/download/v1.0.16/957-migrate-android9.apk) | 1.0.16 |
| Linux Desktop · x86-64 · glibc 2.35+ | [**Standalone desktop · Скачать приложение**](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.16/957-messenger-linux-x86_64-1.0.16.tar.gz) | 1.0.16 |
| Ubuntu Desktop / Server · amd64 | [**Download DEB · Скачать пакет**](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.16/957-node_1.0.16-1_amd64.deb) | 1.0.16 |
| Ubuntu Desktop / Server · arm64 | [**Download ARM64 DEB · Скачать пакет**](https://github.com/tema957/matrix-957/releases/download/clients-v1.0.16/957-node_1.0.16-1_arm64.deb) | 1.0.16 |

**Windows and Linux** open the desktop messenger and 957 PAY. Run `957-desktop` on a Linux desktop, `957-wallet` for the terminal wallet or `957-node` for the server node. Windows may show **Unknown publisher** for this EXE. Release files have a separate signed 957 manifest.

**Windows и Linux** открывают настольный мессенджер и «957 PAY». В Linux команда `957-desktop` запускает графическое приложение, `957-wallet` открывает кошелёк в терминале, `957-node` запускает серверный узел. Windows может показать «Неизвестный издатель». Подпись манифеста 957 проверяется отдельно.

**Linux Desktop archive** · Extract the archive and run `./957` in the extracted `957` folder. Распакуйте архив и запустите `./957` из папки `957`.

**Free Internet chats and Android VPN.** Update both devices. A participant can relay encrypted messages when a direct connection is unavailable. If no peer is reachable, the message waits on the sender's device. Android VPN uses an explicitly shared participant connection.

**Бесплатная переписка и VPN на Android.** Обновите оба устройства. Доставку подтверждает устройство адресата. Когда прямая связь недоступна, зашифрованное письмо может передать узел участника. Для VPN владелец отдельно разрешает использование своего подключения.

**Updating Android 1.0.11–1.0.14.** If the in-app installer does not open, download the regular Android APK above, open the file and choose **Update**. Installing over your existing 957 keeps its local data.

**Обновление Android с 1.0.11–1.0.14.** Если встроенная установка не открылась, скачайте обычный APK по ссылке выше, откройте файл и нажмите **Обновить**. Установка поверх 957 сохраняет данные приложения.

**Android 1.0.16.** Set a profile photo to share with peers. The updater shows download, verification and installation progress. Android asks you to confirm installation. VPN selects an available operator automatically. When direct access is unavailable, the network needs a reachable volunteer relay.

**Android 1.0.16.** В профиле можно выбрать фото для обмена между устройствами. При обновлении видны загрузка, проверка APK и установка. Android предложит подтвердить установку. Для подключения к VPN приложение само выбирает доступного оператора. Если прямой связи нет, для соединения нужен доступный узел добровольца.

957 PAY is optional. Кошелёк 957 PAY можно использовать отдельно.

[Android release notes](https://github.com/tema957/matrix-957/releases/tag/v1.0.16) · [Windows and Linux release notes](https://github.com/tema957/matrix-957/releases/tag/clients-v1.0.16)

## Network 957

[Signed developer directory · Серверы разработчика](https://github.com/tema957/matrix-957/blob/main/catalog.json) · [Registered public nodes · Общедоступные узлы](https://github.com/tema957/matrix-957/blob/public-nodes/public-nodes.json)

[Signed registrar addresses · Адреса регистраторов](https://github.com/tema957/matrix-957/blob/main/routes.json)

On Android, open **Сеть 957 → Интернет → Подключение → Подключиться к Сети 957** to review and publish your device address. The registrar accepts signed registration and renewal requests. Clients read GitHub and cache signed device records. Участники читают каталог без входа в GitHub. Сервер основателя принимает заявки и обновляет записи в каталоге.

Ubuntu automatically renews the signed directory used by 1.0.16. Ubuntu автоматически продлевает срок подписанного каталога для клиентов 1.0.16. [VPN directory · Каталог VPN](https://github.com/tema957/matrix-957/blob/public-nodes/vpn/participants.json)

**Host a volunteer relay on Ubuntu.** On a publicly reachable participant server, run `957-node serve-free-relay --vpn-relay`. Allow incoming TCP 39572 and TCP/UDP 53000–53031. The Android operator provides the Internet exit. 

**Как помочь телефонам за NAT.** На сервере участника с публичным адресом запустите `957-node serve-free-relay --vpn-relay`. Нужны входящие TCP 39572 и TCP/UDP 53000–53031. Посредник передаёт зашифрованные пакеты. Выход в интернет предоставляет телефон оператора.
<!-- 957-downloads:end -->
