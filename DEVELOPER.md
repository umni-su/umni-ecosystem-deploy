# UMNI Ecosystem — шпаргалка разработчика

Фронтенд и бэкенд — **два отдельных git-репозитория**:

- `umni-ecosystem-backend` — FastAPI + SQLModel + PostgreSQL, свой `Dockerfile` и CI.
- `umni-ecosystem-frontend` — Vue 3 + Vite + Vuetify, свой `Dockerfile` и CI.
- `umni-ecosystem-deploy` — этот пакет: только файлы для развёртывания из готовых
  образов пользователем (compose release, nginx host, установщик, шаблоны env, инструкции).

Оба CI уже собирают и публикуют каждый свой образ на Docker Hub по тегу `v*`
(`.github/workflows/docker-publish.yml` в каждом репозитории).

## Структура каталогов для локальной сборки

```text
C:\Develop\UMNI\Ecosystem\
├── umni-ecosystem-backend/     # отдельный git-репозиторий
├── umni-ecosystem-frontend/    # отдельный git-репозиторий
├── umni-ecosystem-deploy/      # пакет развёртывания (этот каталог)
├── docker-compose.yml          # ЛОКАЛЬНАЯ сборка из исходников (оба контекста)
├── nginx.conf                  # nginx для bridge-режима локальной сборки
├── .env.example                # шаблон корневого .env для compose
├── env_config/.env.example     # шаблон настроек backend
├── DOCKER.md                   # подробности локальной сборки и хранилищ
└── DOCKER_PUBLISH.md           # публикация образов
```

Если репозитории ещё не склонированы рядом:

```powershell
cd C:\Develop\UMNI\Ecosystem
git clone https://github.com/umni-su/umni-ecosystem-backend.git
git clone https://github.com/umni-su/umni-ecosystem-frontend.git
```

`docker-compose.yml` использует build-контексты `./umni-ecosystem-backend` и
`./umni-ecosystem-frontend`, поэтому имена каталогов должны совпадать.

## Первичная настройка локального окружения

```powershell
cd C:\Develop\UMNI\Ecosystem
Copy-Item .env.example .env
Copy-Item env_config\.env.example env_config\.env
# при желании поправьте пароли; DB_* в корневом .env и env_config/.env держите синхронными
```

В `env_config/.env` обязательно `APP_MODE=production` (иначе миграции не запустятся).
Файлы `.env` и `env_config/.env` содержат секреты — не коммитьте их.
Backend `.dockerignore` теперь исключает вложенные `.env`, так что локальный секрет
не попадёт в образ.

## Локальная сборка и запуск из исходников

```powershell
cd C:\Develop\UMNI\Ecosystem

docker compose build              # соберёт backend и frontend из ./umni-ecosystem-*
docker compose up -d
docker compose ps                 # все три контейнера Healthy
Invoke-RestMethod http://localhost/api/health

docker compose logs -f backend
docker compose down               # остановить (том БД сохраняется)
docker compose down -v            # остановить и удалить том БД
```

Пересборка после изменений:

```powershell
docker compose up -d --build
# или конкретный сервис:
docker compose build backend; docker compose up -d backend
```

Образы локальной сборки называются по `image:` в compose:
`${IMAGE_OWNER:-sazanof}/umni-ecosystem-backend:${IMAGE_TAG:-latest}` и
`.../umni-ecosystem-frontend:${IMAGE_TAG:-latest}` (owner/tag задаются в корневом
`.env` или переменными окружения). Проще всего для пользователя — запуск
`umni-ecosystem-deploy/install-umni-ubuntu.sh` или `docker-compose.release.yml`
из этого пакета.

## Локальные проверки

```powershell
# backend (Python 3.13 в .venv)
cd C:\Develop\UMNI\Ecosystem\umni-ecosystem-backend
.\.venv\Scripts\python.exe -m compileall -q classes config database routes services

# frontend
cd C:\Develop\UMNI\Ecosystem\umni-ecosystem-frontend
npm.cmd run build
```

Отдельных тестов/lint скриптов в репозиториях нет.

## Публикация образов (релиз)

CI в каждом репозитории срабатывает на push git-тега `v*` и собирает **только образ
своего репозитория** (мультиарх `linux/amd64, linux/arm64`). Поэтому релиз — это
одинаковый тег в **обоих** репозиториях:

```bash
cd umni-ecosystem-backend
git tag v1.2.3
git push origin v1.2.3

cd ../umni-ecosystem-frontend
git tag v1.2.3
git push origin v1.2.3
```

В настройках **обоих** GitHub-репозиториев должны быть секреты:
`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (Read/Write).
На выходе: `<user>/umni-ecosystem-backend:v1.2.3` (+ `latest`) и
`<user>/umni-ecosystem-frontend:v1.2.3` (+ `latest`).
Кнопка «Run workflow» тоже публикует, но тегом берёт имя ветки/ref — для релиза
используйте именно git-тег.

### Ручная публикация без CI

```powershell
cd C:\Develop\UMNI\Ecosystem
$env:IMAGE_OWNER = "<dockerhub-user>"
$env:IMAGE_TAG   = "v1.2.3"

docker login
docker compose build              # имена образов уже совпадают с Docker Hub
docker compose push               # отправит оба образа с IMAGE_TAG

# также обновите latest, если нужно:
docker tag "$env:IMAGE_OWNER/umni-ecosystem-backend:$env:IMAGE_TAG" "$env:IMAGE_OWNER/umni-ecosystem-backend:latest"
docker tag "$env:IMAGE_OWNER/umni-ecosystem-frontend:$env:IMAGE_TAG" "$env:IMAGE_OWNER/umni-ecosystem-frontend:latest"
docker push "$env:IMAGE_OWNER/umni-ecosystem-backend:latest"
docker push "$env:IMAGE_OWNER/umni-ecosystem-frontend:latest"
```

Мультиарх одной командой (buildx):

```powershell
docker buildx build --platform linux/amd64,linux/arm64 `
  -t <user>/umni-ecosystem-backend:v1.2.3 -t <user>/umni-ecosystem-backend:latest `
  --push ./umni-ecosystem-backend

docker buildx build --platform linux/amd64,linux/arm64 `
  -t <user>/umni-ecosystem-frontend:v1.2.3 -t <user>/umni-ecosystem-frontend:latest `
  --push ./umni-ecosystem-frontend
```

## Обновление пакета `umni-ecosystem-deploy`

При изменении release-compose/nginx/установщика помните:

- `install-umni-ubuntu.sh` содержит **встроенные копии** `docker-compose.release.yml`
  и `nginx.host.conf` — синхронизируйте их при правках;
- в пакете только файлы для пользователя, без исходников и dev-конфигов;
- перед публикацией пакета как отдельного git-репозитория нужен `.gitignore`
  (уже лежит в этом каталоге).

## Полезное

- `DOCKER.md` (корень `Ecosystem`) — локальная bridge-схема, хранилища, troubleshooting.
- `DOCKER_PUBLISH.md` (корень `Ecosystem`) — публикация образов и release-развёртывание.
- `README.md` (этот каталог) — инструкция конечного пользователя.
