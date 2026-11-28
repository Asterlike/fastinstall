# fastinstall

> **Сторонний мой проект:** [Zapret2UI](https://github.com/Asterlike/zapret2UI) ([документация](https://asterlike.github.io/zapret2UI/), [Telegram-канал](https://t.me/Zapret2UI))

Скрипт автоматической подготовки VPS (Debian / Ubuntu) под ноду **Remnawave (`remnanode`)** с одновременной работой трёх транспортов:

- **VLESS TCP (RAW) + Reality (SelfSNI)** на порту `443/tcp`
- **Hysteria2** на порту `443/udp`
- **VLESS xHTTP + Reality (SelfSNI)** на порту `4443/tcp` (порт и путь настраиваются)

Установщик ориентирован на актуальные версии **Remnawave 2.8+** и **Xray-core 26.3+**.

---

## Зачем это нужно

В типовых настройках Reality в качестве маскировочного домена (`serverNames` / `target`) часто указывают сторонний сайт. В таком варианте узел зависит от чужого сертификата, сетевой доступности чужого ресурса и правил его CDN.

**SelfSNI (SelfSteal)** решает это на вашей стороне:

1. **Свой сайт с валидным TLS-сертификатом.** На сервере поднимается нейтральная веб-заглушка на вашем домене с сертификатом Let's Encrypt. При открытии домена в браузере или проверке снаружи сервер отвечает как обычный HTTPS-узел.
2. **Порт `443/tcp` полностью свободен для Xray.** Системный `nginx` не занимает внешний порт `443` — он слушает Unix-сокет `/dev/shm/nginx.sock` с включённым `proxy_protocol` и `HTTP/2`. Оба Reality-inbound-а (`443/tcp` и `4443/tcp`) передают неавторизованный трафик в этот сокет (`xver: 1`), без лишней TCP-прослойки на `127.0.0.1` и с сохранением реального IP клиента в логах `nginx`.
3. **Общий сертификат для Hysteria2.** Выпущенный Let's Encrypt сертификат сразу монтируется в контейнер `remnanode`, а при автообновлении через `certbot` deploy-хук перезагружает `nginx` и перезапускает ноду.
4. **Закрытый порт управления нодой.** Через `UFW` управляющий порт `remnanode` (`2222/tcp` по умолчанию) разрешается только для IP-адресов вашей панели Remnawave.

---

## Требования и границы работы

* **ОС:** Debian или Ubuntu, запуск от `root`.
* **Домен:** собственный домен или поддомен с A-записью на внешний IPv4 этого сервера. Если DNS управляется через Cloudflare, проксирование должно быть выключено (режим **DNS Only** / серое облако).
* **Свободные порты:** `80/tcp` используется для выпуска и продления сертификата (если на 80-м порту запущен `apache2`, скрипт его остановит и отключит).
* **Чего скрипт не делает:** не устанавливает саму панель Remnawave (предполагается, что панель уже развёрнута отдельно). Контейнер `remnanode` скрипт либо патчит (если он уже есть), либо по вашему желанию разворачивает с нуля в `/opt/remnanode` по `SECRET_KEY` из панели.

---

## Быстрый старт

### Интерактивная установка

```bash
bash <(curl -fsSL "https://raw.githubusercontent.com/Asterlike/fastinstall/refs/heads/main/install.sh")
```

Скрипт запросит домен, IP панели Remnawave и (при нажатии Enter — подставит значения по умолчанию) порт ноды, порт и путь для xHTTP.

### Неинтерактивная установка

Подходит для автоматизации и быстрого развёртывания:

```bash
DOMAIN=node1.example.com PANEL_IP=1.2.3.4 \
  bash <(curl -fsSL "https://raw.githubusercontent.com/Asterlike/fastinstall/refs/heads/main/install.sh")
```

### Установка сразу вместе с `remnanode`

Если на сервере ещё нет Docker и контейнера `remnanode`, их можно развернуть в том же проходе, передав `INSTALL_NODE=1` и `SECRET_KEY` из панели (раздел *Nodes -> Add Node*):

```bash
DOMAIN=node1.example.com PANEL_IP=1.2.3.4 INSTALL_NODE=1 SECRET_KEY="ваш_ключ_из_панели" \
  bash <(curl -fsSL "https://raw.githubusercontent.com/Asterlike/fastinstall/refs/heads/main/install.sh")
```

---

## Основные возможности

### Сеть, фаервол и системный тюнинг

* **Проверка DNS до начала установки:** сверяет A-запись домена через внешние резолверы (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`) с помощью `dig`/`nslookup` (на минимальной системе до установки пакетов — через `getent`) и предупреждает о несовпадении IP или включённом проксировании CDN.
* **Предварительная проверка портов:** проверяет через `ss`, не заняты ли порты `80` и `443` посторонними процессами.
* **Настройка `UFW`:**
  * входящий трафик по умолчанию запрещён (`deny incoming`), исходящий разрешён;
  * сохраняется порт `22/tcp` и любые нестандартные порты SSH из `sshd -T`;
  * открываются `80/tcp` (ACME HTTP-01), `443/tcp` (VLESS TCP Reality), `443/udp` (Hysteria2) и `${XHTTP_PORT}/tcp` (VLESS xHTTP Reality);
  * порт управления нодой (`NODE_PORT`, по умолчанию `2222/tcp`) открывается **только** для указанных IP-адресов панели Remnawave (поддерживается несколько IP или подсетей CIDR).
* **BBR и буферы QUIC:** включает алгоритм управления перегрузкой `bbr` с очередью `fq` (`/etc/sysctl.d/99-bbr.conf`) и увеличивает буферы UDP (`net.core.rmem_max=7500000`, `net.core.wmem_max=7500000` в `/etc/sysctl.d/99-quic.conf`) по рекомендациям для Hysteria2 / `quic-go`.

### Веб-заглушка и TLS

* **Unix-сокет `/dev/shm/nginx.sock`:** нативный системный `nginx` слушает сокет в памяти с TLS 1.2/1.3, `HTTP/2` и `proxy_protocol`. Добавляется systemd drop-in (`/etc/systemd/system/nginx.service.d/selfsni.conf`), чтобы старый файл сокета удалялся перед перезапуском `nginx`.
* **Сайт-маскировка без внешних зависимостей:**
  * 6 встроенных тем в стиле инфраструктурной edge-ноды (по умолчанию выбираются по хэшу домена, чтобы у разных нод были разные страницы);
  * автоматическое определение страны и города сервера (с возможностью переопределить через переменные);
  * локально скачанный шрифт `Unbounded` (браузер не делает запросов на сторонние CDN при проверке заглушки);
  * поддержка светлой и тёмной системной темы, готовые `404.html` и `robots.txt`.
* **Автопродление сертификата:** `certbot` работает в режиме `--webroot` через `nginx` без остановки веб-сервера. В `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` прописан хук: после продления сертификата перезагружается `nginx` и перезапускается контейнер `remnanode`, чтобы Hysteria2 сразу подхватила новый сертификат.
* **Отдельные логи и ротация:** обращения к заглушке пишутся в `/var/log/nginx/selfsni-access.log` и `/var/log/nginx/selfsni-error.log`; настроен `logrotate` (ежедневная ротация, хранение 14 архивов).

### Интеграция с `remnanode` и профили Remnawave

* **Автопатч существующего контейнера:** скрипт сам находит `docker-compose.yml` контейнера `remnanode` (через метки Docker или в `/opt/remnanode/`), сохраняет резервную копию `.bak-selfsni-...`, добавляет тома `/dev/shm:/dev/shm` и `/etc/letsencrypt:/etc/letsencrypt:ro`, проверяет синтаксис через `docker compose config -q`, перезапускает ноду и тестирует видимость сокета и сертификата внутри контейнера.
* **Генерация шаблона для `Config Profile`:** готовая конфигурация трёх inbound-ов сохраняется в `/etc/selfsni/remnawave-inbounds.json`. Если на момент установки на сервере уже доступен `remnanode` или `xray`, скрипт автоматически сгенерирует пару ключей через `xray x25519` и `shortId`.

---

## Набор протоколов и портов

| Протокол | Порт | Транспорт и ключевые параметры | Назначение |
|---|---|---|---|
| **VLESS TCP Reality (SelfSNI)** | `443/tcp` | `network: "raw"`, `security: "reality"`, `target: "/dev/shm/nginx.sock"`, `xver: 1`, `flow: "xtls-rprx-vision"` | Основной быстрый TCP-канал для повседневного трафика |
| **Hysteria2** | `443/udp` | `protocol: "hysteria"`, `network: "hysteria"`, `security: "tls"`, `alpn: ["h3"]`, сертификаты Let's Encrypt | Стабильная работа на мобильных сетях и каналах с потерями пакетов |
| **VLESS xHTTP Reality (SelfSNI)** | `4443/tcp` | `network: "xhttp"`, `security: "reality"`, `target: "/dev/shm/nginx.sock"`, `xver: 1`, `path: "/media/v3/chunk/"` | Запасной HTTP-подобный транспорт поверх Reality на отдельном порту |

---

## Переменные окружения

Все основные параметры можно передать до запуска скрипта:

| Переменная | По умолчанию | Описание |
|---|---|---|
| `DOMAIN` | — | Домен или поддомен ноды (обязательно) |
| `PANEL_IP` | — | IP-адрес или CIDR панели Remnawave для доступа к порту ноды; можно несколько через пробел или запятую (обязательно) |
| `NODE_PORT` | `2222` | Управляющий порт контейнера `remnanode` |
| `XHTTP_PORT` | `4443` | Внешний TCP-порт для VLESS xHTTP Reality |
| `XHTTP_PATH` | `/media/v3/chunk/` | URL-путь для xHTTP (`xhttpSettings.path`) |
| `THEME` | `auto` | Номер темы заглушки (`1`–`6`) или `auto` (по хэшу домена) |
| `INSTALL_NODE` | `0` | Поставить Docker и развернуть `/opt/remnanode`, если контейнер ещё не установлен (`1` — без вопроса) |
| `SECRET_KEY` | — | Ключ ноды из панели Remnawave (используется вместе с `INSTALL_NODE=1`) |
| `UPDATE` | `0` | При значении `1` запускает обновление на уже установленном сервере без подтверждения |
| `NONINTERACTIVE` | — | Если задана любая непустая строка, отключает интерактивные запросы для необязательных параметров |
| `SITE_BRAND` | `AnyCDN` | Название бренда в шапке и футере заглушки |
| `SITE_COUNTRY` | авто | Переопределение страны на странице заглушки |
| `SITE_CITY` | авто | Переопределение города на странице заглушки |
| `SITE_CC` | авто | Двухбуквенный код страны для метки узла (например, `DE`, `NL`) |

---

## Управление и обновление после установки

После установки в системе появляется команда **`selfsni`** (`/usr/local/bin/selfsni`):

```text
selfsni              — интерактивное меню управления
selfsni status       — статус nginx, сокета, срок SSL, BBR, порты и проверка remnanode
selfsni profile      — вывод готового JSON с тремя inbound-ами для Remnawave
selfsni logs         — просмотр логов заглушки в реальном времени (tail -f)
selfsni clean-logs   — очистка логов заглушки
selfsni renew        — принудительное обновление сертификата с рестартом nginx и remnanode
selfsni uninstall    — удаление конфигов selfsni, заглушки, sysctl/logrotate и правил UFW
```

### Режим обновления (`UPDATE=1`)

При повторном запуске `install.sh` на уже настроенном сервере скрипт переходит в режим обновления. В нём можно поменять:

* **домен** — новый сертификат выпускается *до* перезаписи конфигурации `nginx`; если `certbot` не сработает, старый домен продолжит работать, а при успехе старый сертификат будет аккуратно удалён;
* **IP панели Remnawave** — удалит старые правила `UFW` для `NODE_PORT` и откроет порт новым адресам;
* **порт или путь xHTTP** — обновит правило `UFW` и пересоберёт `/etc/selfsni/remnawave-inbounds.json`;
* **тему заглушки** — обновит страницу в `/var/www/selfsni`.

Пример смены домена и добавления второго IP панели без интерактивных вопросов:

```bash
UPDATE=1 DOMAIN=new-node.example.com PANEL_IP="1.2.3.4 5.6.7.8" \
  bash <(curl -fsSL "https://raw.githubusercontent.com/Asterlike/fastinstall/refs/heads/main/install.sh")
```

---

## Что останется сделать в панели Remnawave

1. Скопируйте три inbound-а из вывода команды `selfsni profile` в нужный **Config Profile** в панели Remnawave.
2. Если `xray` на момент установки ещё не был запущен и в полях `privateKey` стоят плейсхолдеры `<PRIVATE_KEY_ИЗ_ПАНЕЛИ>`, сгенерируйте ключи в самой панели или командой `docker exec remnanode xray x25519` и вставьте `PrivateKey` в оба Reality-inbound-а (`443/tcp` и `4443/tcp`).
3. В разделе **Hosts** настройте соответствующие хосты:
   * для `vless-tcp-reality` (`443`): укажите ваш домен в `SNI`/`Host`, `PublicKey` и `flow: xtls-rprx-vision`;
   * для `hysteria2` (`443`): укажите ваш домен и `alpn: h3`;
   * для `vless-xhttp-reality` (`4443`): укажите ваш домен в `SNI`/`Host`, `PublicKey`, путь `XHTTP_PATH` и режим `auto`.
4. После применения профиля проверьте работу SelfSNI, открыв `https://<ваш-домен>` в обычном браузере: должна загрузиться сгенерированная страница заглушки с валидным сертификатом Let's Encrypt.

---

## Расположение файлов на сервере

| Путь | Назначение |
|---|---|
| `/etc/selfsni/state` | Сохранённые параметры установки (`DOMAIN`, `PANEL_IP`, порты, путь, тема) |
| `/etc/selfsni/remnawave-inbounds.json` | Готовый JSON-шаблон трёх inbound-ов для Remnawave |
| `/etc/selfsni/selfsni.sh` | Управляющий CLI-скрипт (симлинк `/usr/local/bin/selfsni`) |
| `/etc/nginx/conf.d/selfsni.conf` | Конфигурация виртуального хоста `nginx` (80 + Unix-сокет) |
| `/dev/shm/nginx.sock` | Unix-сокет для `realitySettings.target` |
| `/var/www/selfsni/` | HTML-страницы заглушки и локальные шрифты |
| `/etc/letsencrypt/live/<domain>/` | Сертификат и ключ Let's Encrypt (монтируется в `remnanode`) |
| `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` | Хук перезагрузки `nginx` и рестарта `remnanode` при обновлении SSL |
| `/etc/sysctl.d/99-bbr.conf`, `/etc/sysctl.d/99-quic.conf` | Настройки BBR и буферов UDP |
| `/etc/logrotate.d/selfsni` | Ротация логов `/var/log/nginx/selfsni-*.log` |
