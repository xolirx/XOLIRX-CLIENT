<div align="center">
  <img src="assets/banner.png" alt="XOLIRX VPN — клиент подписок для Windows 10/11" width="100%">
</div>

<p align="center">
  <b>Клиент подписок для Windows 10/11 на Xray-core и sing-box.</b><br>
  Настоящий туннель, проверка IP, Happ-маршрутизация и терминальный интерфейс — в одном тёмном приложении.
</p>

<p align="center">
  <a href="https://github.com/xolirx/XOLIRX-CLIENT/releases/latest"><img src="https://img.shields.io/github/v/release/xolirx/XOLIRX-CLIENT?style=for-the-badge&label=release&labelColor=0a0a0a&color=7aa2f7&v=2" alt="Release"></a>
  <a href="https://github.com/xolirx/XOLIRX-CLIENT/releases"><img src="https://img.shields.io/github/downloads/xolirx/XOLIRX-CLIENT/total?style=for-the-badge&label=downloads&labelColor=0a0a0a&color=2ea043&v=2" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-7aa2f7?style=for-the-badge&logo=windows&logoColor=0a0a0a&labelColor=0a0a0a&v=2" alt="Windows 10/11 x64">
  <br>
  <img src="https://img.shields.io/badge/Electron-45-47848F?style=for-the-badge&logo=electron&logoColor=white&v=2" alt="Electron 45">
  <img src="https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-RU%20%2F%20EN-7aa2f7?style=for-the-badge&labelColor=0a0a0a&v=2" alt="RU / EN">
</p>

<p align="center">
  <a href="#скачать"><b>Скачать</b></a> &nbsp;·&nbsp;
  <a href="#скриншоты"><b>Скриншоты</b></a> &nbsp;·&nbsp;
  <a href="#возможности"><b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#как-начать"><b>Как начать</b></a> &nbsp;·&nbsp;
  <a href="#faq"><b>FAQ</b></a> &nbsp;·&nbsp;
  <a href="#english"><b>English</b></a>
</p>

<p align="center">
  <img src="assets/line.png" alt="" width="100%">
</p>

## Что это

**XOLIRX VPN** — авторский клиент подписок. Приложение принимает ссылку на подписку или отдельный ключ, поднимает туннель через **Xray-core** или **sing-box** и показывает реальное состояние соединения: сервер, внешний IP, пинг, скорость и журнал.

- Никаких встроенных подписок и «бесплатных» серверов — вы подключаете свою подписку.
- Нет телеметрии и аналитики: настройки, журнал и ссылки хранятся только на компьютере.
- Ядра проверяются по SHA-256 при скачивании, а Xray-core обновляется автоматически с GitHub.

## Скачать

<p align="center">
  <a href="https://github.com/xolirx/XOLIRX-CLIENT/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20%D0%B4%D0%BB%D1%8F%20Windows-XOLIRX%20VPN%202.4.0-7aa2f7?style=for-the-badge&logo=windows&logoColor=0a0a0a&labelColor=0a0a0a&v=2" alt="Скачать XOLIRX VPN 2.4.0 для Windows"></a>
</p>

**Текущий установщик:** [`XOLIRX_Setup_2.4.0.exe`](https://github.com/xolirx/XOLIRX-CLIENT/releases/latest/download/XOLIRX_Setup_2.4.0.exe) (~111 МБ) · SHA-256 `81cdc70a1877723c3629c4281de3b31690f1cb8a7e8604ebfb900580e93d9628`

Ярлыки в меню «Пуск» и на рабочем столе, штатное удаление через «Программы и компоненты». Устанавливается для текущего пользователя, права администратора не нужны.

> [!WARNING]
> Windows SmartScreen может предупредить, потому что сборка не подписана сертификатом: **«Подробнее» → «Выполнить в любом случае»**. Скачивайте установщик только со страницы [Releases](https://github.com/xolirx/XOLIRX-CLIENT/releases) этого репозитория.

Ядра Xray-core и sing-box скачиваются автоматически при первом подключении и проверяются по SHA-256. Для этого нужен интернет один раз. После этого Xray-core сам проверяет новые версии на GitHub, скачивает их в фоне, проверяет SHA-256 и совместимость с текущим конфигом, а затем заменяет ядро — обновление подхватится при следующем подключении.

> [!NOTE]
> Права администратора требуются только для режима **TUN** и **Kill Switch**. Системный прокси работает без повышения прав.

## Скриншоты

<p align="center">
  <img src="docs/screenshots/main-ru.png" alt="XOLIRX VPN — главная: туннель активен" width="100%">
</p>

| Главная · English | Подписки |
| :---: | :---: |
| ![Main EN](docs/screenshots/main-en.png) | ![Subscriptions](docs/screenshots/subscriptions-ru.png) |

| Маршрутизация | Журнал |
| :---: | :---: |
| ![Routing](docs/screenshots/routing-ru.png) | ![Log](docs/screenshots/log-ru.png) |

Интерфейс выполнен в терминальной эстетике (`#0a0a0a`, `#d4d4d4`, `#7aa2f7`, `#6ee7a0`), шрифт — JetBrains Mono. Русский и английский языки переключаются на лету, темы и акцент настраиваются во вкладке «Настройки». На скриншотах — демонстрационные данные.

## Возможности

### Подключение

- **VLESS** (Reality / TLS, TCP / XHTTP / WS / gRPC), **VMess**, **Trojan**, **Shadowsocks**, **Hysteria2**, **SOCKS5**, **HTTP-прокси**.
- Два режима: **системный прокси** (быстро, без прав администратора) и **TUN** (весь трафик системы через адаптер sing-box).
- **Проверка по факту:** приложение запрашивает внешний IP до и после подключения и не показывает «Подключено», если адрес не изменился. Дополнительно IP сверяется из браузерного сетевого стека Windows — если системный прокси не применился, подключение отменяется.
- **Группы автовыбора** (selector / urltest / balancer) сохраняются как группы: клиент перебирает участников и берёт первый рабочий.
- **Watchdog** следит за фактическим внешним IP и отключает туннель при утечке.
- **Kill Switch** на Windows Firewall блокирует прямой выход при обрыве туннеля.
- **DNS через туннель (DoH):** Cloudflare, Google, Quad9.

### Подписки

- Ссылка на подписку, base64-список, отдельный ключ.
- Форматы: **Xray JSON** (включая 3x-ui с плоскими outbounds), **sing-box JSON**, **Clash / Meta / Mihomo / Stash YAML**.
- Название, остаток трафика, срок действия, announce, support-url, refill и HWID — если провайдер их отдаёт.
- Стабильный User-Agent и HWID-заголовки (`x-hwid`, `x-device-os`, `x-ver-os`, `x-device-model`).
- **Автообновление подписок** по расписанию провайдера (`profile-update-interval`) и **при каждом запуске** приложения. Обновление идёт в фоне и не сбрасывает выбранный сервер.
- Понятные ошибки, если сервер вернул HTML, пустой ответ или отказ по HWID.

### Маршрутизация

- **Профили в формате Happ:** deeplink `happ://routing/add/…` и `happ://routing/onadd/…`, JSON-профиль, ссылка на файл, HTTP-заголовок `routing` и GitHub-репозиторий.
- Поддержаны поля Happ: `GlobalProxy`, `RouteOrder`, `DirectSites`, `DirectIp`, `ProxySites`, `ProxyIp`, `BlockSites`, `BlockIp`, `DomainStrategy`, `DnsHosts`, `Geoipurl`, `Geositeurl` и DNS-настройки.
- Импорт из репозитория: например, [`hydraponique/roscomvpn-routing`](https://github.com/hydraponique/roscomvpn-routing) — XOLIRX сам найдёт JSON и deeplink-файлы.
- **GlobalProxy: false** — через VPN идут только правила, остальное напрямую. **RouteOrder** задаёт приоритет block / proxy / direct.
- Geo-правила (`geosite:` / `geoip:`) работают в Xray-core после загрузки `geoip.dat` и `geosite.dat`. В sing-box (Hysteria2) используются только явные домены и IP — приложение предупреждает об этом.
- Экспорт любого профиля обратно в Happ-ссылку одной кнопкой.

### Интерфейс

- Терминальная эстетика: моноширинный шрифт, тонкие линии, тёмный фон, цветные акценты.
- Вкладки: **Главная**, **Подписки**, **Маршрутизация**, **Настройки**, **Журнал**, **О программе** (клавиши `1`–`6`).
- Реальный список серверов с флагами, пингом и деталями узла.
- **Темы и акцент:** Ice, Amber, Green, Mono, Night и любой свой цвет акцента.
- **Анимации подключения:** индикатор сигнала, прогресс и мягкая пульсация активного узла.
- **Онбординг:** короткий мастер для первой подписки и выбора режима; понятные пустые состояния.
- **Уведомление о новой версии** при запуске и значок обновления в шапке — с переходом к загрузке.
- Пинг — настоящий HTTPS-запрос через туннель каждого сервера, а не TCP-хендшейк. Пока проверка не выполнена, пинг нейтральный; `N/A` — только после исчерпания попыток.
- **Русский и английский** интерфейс, переключение без перезапуска. Названия стран и городов тоже переводятся.
- Трей: закрытие окна скрывает его, туннель продолжает работать. Полный выход — через меню иконки.
- Автозапуск при старте Windows (отдельно от автоподключения).
- Проверка обновлений через GitHub Releases прямо на вкладке «О программе».
- **Своя картинка на фоне:** по умолчанию фон пустой; JPG, PNG или WebP до 25 МБ можно выбрать в настройках. Файл копируется в данные приложения, поэтому оригинал можно удалить; кнопка «Сбросить» убирает фон полностью.
- Раздел «Об авторе» с Telegram-каналом и необязательной поддержкой.

### Надёжность

- **Восстановление сети** после сбоя или аварийного завершения: системный прокси, правила firewall, TUN-адаптер и порты возвращаются в исходное состояние.
- **Быстрое подключение:** системный прокси применяется сразу после запуска ядра (~1 с), а проверка IP и трафика идёт в фоне. Если сервер не пропускает трафик или IP не изменился — соединение сбрасывается и автоматически выбирается следующий сервер.
- **Автообновление Xray-core:** проверка новых релизов на GitHub, загрузка в фоне, проверка SHA-256 и тестовый запуск конфига. При ошибке или несовместимости остаётся рабочая версия. Отключается в настройках, там же есть ручная проверка.
- **Диагностика:** ядра, версии, порты, DNS, системный прокси, TUN, права, Kill Switch, автозапуск, файл лога.
- **Журнал без секретов:** UUID, пароли и токены маскируются.

## Под капотом

| Компонент | Версия и роль |
| --- | --- |
| **Xray-core** | `26.11.9` — VLESS / VMess / Trojan / Shadowsocks, Reality, XHTTP, Happ-маршрутизация |
| **sing-box** | `1.14.4` — Hysteria2 и TUN-режим (`xolirx-tun`) |
| **Electron** | `45.3.1` · Node.js 24 — десктопная оболочка для Windows 10/11 x64 |
| **Интерфейс** | HTML / CSS / JavaScript, JetBrains Mono, темы и произвольный акцент |

## Как начать

1. Установите `XOLIRX_Setup_2.4.0.exe`.
2. Откройте вкладку **Подписки** и вставьте ссылку на подписку или ключ.
3. Дождитесь загрузки списка серверов.
4. Выберите узел (или включите **авто**) и нажмите **Подключить**.

Горячие клавиши:

| Клавиши | Действие |
| --- | --- |
| `Ctrl+Enter` | Подключить / отключить |
| `Ctrl+R` | Обновить подписку |
| `Esc` | Скрыть окно / закрыть модальное окно |
| `1`–`6` | Переключение вкладок |

## Системные требования

- Windows 10 или Windows 11, x64.
- Интернет для первой загрузки ядер и, конечно, для самого VPN.
- Права администратора — только для TUN и Kill Switch.

## Безопасность и приватность

- Приложение не отправляет данные никуда, кроме выбранных вами серверов и запроса самой подписки.
- Конфигурации, настройки и список подписок хранятся локально.
- Журнал не содержит ключей, UUID и паролей.
- Сборка не подписана сертификатом — это единственная причина предупреждения SmartScreen.

## FAQ

**Почему SmartScreen предупреждает?**<br>
Сборка не подписана платным сертификатом кода. Нажмите «Подробнее» → «Выполнить в любом случае». Хэш файла указан в описании релиза.

**Где взять подписку?**<br>
У вашего провайдера. XOLIRX VPN — клиент, а не сервис подписок.

**Почему сервер показывает `N/A`?**<br>
Сервер не ответил на тестовые HTTPS-запросы после всех повторов. Причина видна в подсказке при наведении на пинг. Мёртвые узлы — проблема стороны подписки; приложение не подставляет выдуманный пинг.

**Почему TUN просит права администратора?**<br>
TUN создаёт виртуальный сетевой адаптер и меняет маршруты системы — Windows разрешает это только с повышенными правами.

**Почему после подключения полоса сразу доходит до 100%, а проверка IP ещё идёт?**<br>
Ядро уже подтвердило смену IP, поэтому интерфейс сразу показывает «Подключено». Дополнительная проверка браузерного стека выполняется в фоне: если системный прокси не применился, клиент честно отключится.

**Подписка не обновляется автоматически. Что делать?**<br>
Начиная с версии 2.2.3 подписки обновляются при запуске и по расписанию провайдера. Проверьте, что ссылка доступна и не истекла; при необходимости нажмите «Обновить» на карточке подписки.

**Как обновляется Xray-core?**<br>
Приложение периодически проверяет последний релиз [XTLS/Xray-core](https://github.com/XTLS/Xray-core), скачивает Windows-сборку, сверяет SHA-256 и проверяет текущий конфиг пробным запуском. Обновление ставится, когда туннель выключен; при любой ошибке остаётся прежняя рабочая версия. Автообновление можно отключить в разделе «Настройки → Ядро», там же есть кнопка ручной проверки.

**Есть ли версия для macOS / Linux / Android / iOS?**<br>
Сейчас поддерживается только Windows 10/11 x64.

## Обратная связь

- Telegram: [@xolirx](https://t.me/xolirx)
- Канал проекта: [@xolirxxx](https://t.me/xolirxxx)
- Ошибки и предложения: [Issues](https://github.com/xolirx/XOLIRX-CLIENT/issues)
- Релизы: [github.com/xolirx/XOLIRX-CLIENT/releases](https://github.com/xolirx/XOLIRX-CLIENT/releases)

Поддержка необязательна: реквизиты Ozon Банка есть на вкладке «О программе».

<p align="center">
  <img src="assets/line.png" alt="" width="100%">
</p>

## English

**XOLIRX VPN** is a Windows 10/11 subscription client built on Xray-core and sing-box. It supports VLESS (Reality/TLS, TCP/XHTTP/WS/gRPC), VMess, Trojan, Shadowsocks, Hysteria2, SOCKS5 and HTTP proxies; imports Xray JSON, sing-box JSON, Clash/Mihomo YAML, base64 lists and single keys; verifies the external IP before and after connecting; refreshes subscriptions at startup and on the provider's schedule; and ships with Russian and English UI. You can also set your own background image (JPG, PNG or WebP up to 25 MB).

Version 2.4.0 adds **automatic Xray-core updates**: the client checks the official GitHub release, downloads the Windows build in the background, verifies SHA-256 and tests the current config before switching, and keeps the previous working core on any failure. The update is installed while the tunnel is off and is picked up on the next connection; it can be disabled in Settings → Core. This release also ships with Xray-core 26.11.9 and the Happ-compatible routing profiles, themes, onboarding and fast verified connections introduced in 2.3.0.

Download the latest release from [Releases](https://github.com/xolirx/XOLIRX-CLIENT/releases/latest): `XOLIRX_Setup_2.4.0.exe` (installer with Start Menu and desktop shortcuts, per-user, no admin rights). Administrator rights are needed only for TUN mode and Kill Switch.

> Windows SmartScreen may warn because the build is not code-signed: **More info → Run anyway**.

---

<p align="center">
  <sub>© 2026 XOLIRX · Windows 10/11 x64 · <a href="https://github.com/xolirx">github.com/xolirx</a></sub>
</p>
