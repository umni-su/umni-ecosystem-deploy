# UMNI Ecosystem — установка и обновление

Пакет для развёртывания UMNI Ecosystem из готовых Docker-образов
(`sazanof/umni-ecosystem-backend`, `sazanof/umni-ecosystem-frontend`, `postgres:16-alpine`).
Сборка из исходников на сервере не требуется.

Внутри только необходимое для установки:

| Файл | Назначение |
|------|------------|
| `install-umni-ubuntu.sh` | Установщик для Ubuntu: ставит Docker, создаёт каталоги и конфиги, запускает стек и проверяет здоровье |
| `docker-compose.release.yml` | Запуск postgres + backend + frontend из готовых образов (host-режим сети) |
| `nginx.host.conf` | Конфиг nginx для host-режима: раздаёт SPA и проксирует `/api/*` на `127.0.0.1:8000` |
| `.env.example` | Шаблон корневого `.env` (интерполяция compose: БД, owner/tag образов) |
| `env_config/.env.example` | Шаблон `env_config/.env` (настройки backend, `APP_MODE=production`) |
| `README.md` | Эта инструкция |
| `DEVELOPER.md` | Шпаргалка для разработчика: локальная сборка из двух репозиториев и публикация образов |

`env_config/.env` монтируется в backend **на запись**: туда автоматически сохраняется
`ENCRYPTION_KEY`. Не удаляйте его при обновлениях.

---

## 1. Быстрая установка скриптом (Ubuntu 24.04 / 26.04)

Рекомендуемый и самый простой способ. Нужен сервер/VM с Ubuntu и root/sudo.
Скрипт сам установит Docker Engine + Compose plugin из официального Ubuntu-репозитория
Docker (если их нет), создаст каталог установки, запишет конфиги, поправит права
(контейнеры работают от UID 1000), запустит контейнеры и дождётся `/api/health`.

```bash
chmod +x install-umni-ubuntu.sh
# если файл был скачан/скопирован с Windows и ругается на CRLF:
# sed -i 's/\r$//' install-umni-ubuntu.sh

sudo ./install-umni-ubuntu.sh
```

После установки откройте `http://<ip-сервера>/` и пройдите мастер установки.

### Полезные примеры

```bash
# свой каталог и порт 8080, открыть порты в ufw
sudo ./install-umni-ubuntu.sh --dir /srv/umni --web-port 8080 --open-firewall

# смонтировать каталоги хранилищ (через запятую или несколько --storage)
sudo ./install-umni-ubuntu.sh --storage /mnt/umni-data,/mnt/cam-records

# конкретная версия образов
sudo ./install-umni-ubuntu.sh --image-tag v1.2.3

# свой пароль БД (значения попадут и в .env, и в env_config/.env)
sudo ./install-umni-ubuntu.sh --db-user umni --db-password '<strong-password>' --db-name umni

# только подготовить файлы/докер, не запускать
sudo ./install-umni-ubuntu.sh --no-start

# остановить и удалить контейнеры (том БД и каталог установки сохраняются)
sudo ./install-umni-ubuntu.sh --uninstall

# полностью удалить данные, образы и каталог установки
sudo ./install-umni-ubuntu.sh --uninstall --purge --yes
```

Полный список опций: `sudo ./install-umni-ubuntu.sh --help`.

Важные умолчания:

- каталог установки: `/opt/umni-ecosystem`;
- веб-порт: `80`;
- образы: `sazanof/umni-ecosystem-backend:latest`, `sazanof/umni-ecosystem-frontend:latest`;
- БД: `postgres` / `postgres`, имя `ecosystem`;
- логи установщика: `/var/log/umni-install.log`.

Установщик пишет `docker-compose.release.yml`, `nginx.host.conf`, `.env`,
`env_config/.env` сам — исходные шаблоны из пакета копировать не нужно.
`--force-config` перезаписывает существующие конфиги (с бэкапом `*.bak.*`).

> **Важно про сеть:** `docker-compose.release.yml` использует `network_mode: host` для
> backend и frontend. Это нужно для mDNS-поиска устройств (`_umni_api._tcp.local.`) и
> приёма UDP syslog (порт 514). Host-режим рассчитан на Linux (Ubuntu VM/сервер).
> На Windows Docker Desktop host-сеть — это сеть WSL2, multicast в LAN не проходит;
> Windows используйте только для локальной разработки из исходников (см. `DEVELOPER.md`).

### Порты и firewall

- `80/tcp` (или `--web-port`) — веб-интерфейс и API через nginx;
- `514/udp` — syslog от устройств;
- `5353/udp` — mDNS-поиск устройств.

Если активен `ufw`, добавьте правила вручную или запустите установщик с `--open-firewall`.
Если порт 5353 занят `avahi-daemon`: `sudo systemctl stop avahi-daemon` (при необходимости
`disable`). Для не-root backend на порту 514 на Ubuntu может понадобиться:

```bash
echo 'net.ipv4.ip_unprivileged_port_start=0' | sudo tee /etc/sysctl.d/99-umni.conf
sudo sysctl --system
```

---

## 2. Ручная установка (без скрипта)

Подходит, если Docker уже установлен и хочется разложить файлы самостоятельно.

```bash
sudo mkdir -p /opt/umni-ecosystem/{env_config,logs,storage,plugins/custom}
sudo cp docker-compose.release.yml nginx.host.conf .env.example /opt/umni-ecosystem/
sudo cp env_config/.env.example /opt/umni-ecosystem/env_config/.env.example
cd /opt/umni-ecosystem

cp .env.example .env
cp env_config/.env.example env_config/.env
# отредактируйте .env и env_config/.env: пароли/имена БД должны совпадать!
# в env_config/.env обязательно оставьте APP_MODE=production

sudo chown -R 1000:1000 env_config logs storage plugins

docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
docker compose -f docker-compose.release.yml ps
```

Проверка:

```bash
curl http://127.0.0.1/api/health
# {"status":"healthy","shutting_down":false,"stream_state":"running"}
```

Откройте `http://<ip-сервера>/` и пройдите мастер установки.

### Хранилища (записи камер, скриншоты)

В UI путь указывается как на хосте. Для Linux-хоста добавьте bind-маунт в
`docker-compose.release.yml` в сервис `backend` и используйте тот же путь в UI:

```yaml
    volumes:
      # ...
      - type: bind
        source: /mnt/rec
        target: /mnt/rec
```

Если диск не смонтирован в контейнер, добавление хранилища вернёт 404 «Path not found» —
это ожидаемо. Для Windows-хоста маунт диска описан в `../DOCKER.md`.

---

## 3. Обновление

```bash
cd /opt/umni-ecosystem
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

Данные БД хранятся в named-volume `postgres_data` и переживают обновление.
`env_config/.env` с `ENCRYPTION_KEY` тоже сохраняется — **не перезаписывайте его**,
иначе перестанут расшифровываться сохранённые пароли устройств/камер.
Для фиксации версии задайте `IMAGE_TAG=vX.Y.Z` в `.env` (или `--image-tag` в скрипте)
и выполните `pull` / `up -d`.

### Резервная копия БД

```bash
docker exec umni_postgres pg_dump -U postgres ecosystem > backup-$(date +%F).sql
```

Пользователя и имя БД подставьте свои (из `.env`). Дополнительно сохраните
`env_config/.env` (там `ENCRYPTION_KEY`) и каталог `storage/`.

---

## 4. Удаление

```bash
# остановить и удалить контейнеры, данные и каталог сохраняются
sudo ./install-umni-ubuntu.sh --uninstall

# удалить также том БД, образы UMNI и каталог установки (ДАННЫЕ БУДУТ ПОТЕРЯНЫ)
sudo ./install-umni-ubuntu.sh --uninstall --purge --yes

# дополнительно удалить Docker и его репозиторий
sudo ./install-umni-ubuntu.sh --uninstall --purge --remove-docker --yes
```

---

## 5. Частые проблемы

- **`database "..." does not exist` / пустая БД:** значения `DB_NAME`, `DB_USER`,
  `DB_PASSWORD` в корневом `.env` и `env_config/.env` должны совпадать. В compose
  приоритет у корневого `.env` (он передаётся в `environment` backend и postgres).
  После смены имени БД пересоздайте том: `docker compose -f docker-compose.release.yml down -v`
  (данные старой БД будут потеряны) и `up -d`.
- **Миграции не применились / странные ошибки старта:** проверьте
  `APP_MODE=production` в `env_config/.env`. В любом другом режиме миграции молча пропускаются.
- **Backend не может писать логи или `ENCRYPTION_KEY`:** каталоги `env_config`, `logs`,
  `storage`, `plugins` должны принадлежать UID 1000: `sudo chown -R 1000:1000 ...`.
- **Порт 80 занят:** остановите nginx/apache или установите с `--web-port 8080`.
- **Порт 5432 уже занят локальным Postgres:** освободите порт или остановите системный
  PostgreSQL — release-compose публикует БД на `127.0.0.1:5432`.
- **Live-видео (WebRTC) не работает:** проверьте, что используется host-режим и
  браузер видит сервер по LAN-адресу; при необходимости задайте `WEBRTC_STUN_URLS`.
- **Устройства не находятся / нет syslog:** проверьте firewall (5353/udp, 514/udp),
  что сервер и устройства в одном L2-сегменте, и что `avahi-daemon` не держит 5353.
- **Проверить статус и логи:**

```bash
cd /opt/umni-ecosystem
docker compose -f docker-compose.release.yml ps
docker compose -f docker-compose.release.yml logs -f backend
```
