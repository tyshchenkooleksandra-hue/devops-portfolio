# Лабораторна робота 5 — Контейнеризація

Застосунок для списків побажань з Лаб. 4 тепер цілком живе в контейнерах: API, інтерфейс, Postgres і Redis
піднімаються однією командою, а готові образи публікуються в GitHub Container Registry.

| Репозиторій | Образ | Документація |
|---|---|---|
| [wishlist-api](https://github.com/tyshchenkooleksandra-hue/wishlist-api) | [`ghcr.io/tyshchenkooleksandra-hue/wishlist-api`](https://github.com/tyshchenkooleksandra-hue/wishlist-api/pkgs/container/wishlist-api) | [`docs/containers.md`](https://github.com/tyshchenkooleksandra-hue/wishlist-api/blob/main/docs/containers.md) |
| [wishlist-ui](https://github.com/tyshchenkooleksandra-hue/wishlist-ui) | [`ghcr.io/tyshchenkooleksandra-hue/wishlist-ui`](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/pkgs/container/wishlist-ui) | [`docs/containers.md`](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/blob/main/docs/containers.md) |

Релізи: [wishlist-api v1.0.0](https://github.com/tyshchenkooleksandra-hue/wishlist-api/releases/tag/v1.0.0),
[wishlist-ui v1.0.0](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/releases/tag/v1.0.0).

## Мій внесок

Основна робота — [wishlist-api #4](https://github.com/tyshchenkooleksandra-hue/wishlist-api/pull/4)
і [wishlist-ui #4](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/pull/4); докази з реєстру —
[wishlist-api #5](https://github.com/tyshchenkooleksandra-hue/wishlist-api/pull/5)
і [wishlist-ui #5](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/pull/5).

- **Образ API**: `python:3.11-slim`, залежності окремим шаром (зміна коду їх не перевстановлює),
  користувач без root, `.dockerignore` без `.git`, `.env`, тестів. 300 MB.
- **Образ UI**: багатоетапна збірка — Node лише в стадії `build`, у фінальному образі тільки nginx і статика:
  **90 MB замість 582 MB**. Адреса API — аргумент збірки; `try_files` у nginx прибрав 404 при оновленні сторінки.
- **Compose**: чотири сервіси з перевірками стану, API чекає на healthy бази, дані Postgres в іменованому томі,
  секрети лише з `.env` (без них стек не стартує), назовні відкриті тільки UI й API.
- **CI**: у PR образ лише збирається; з `main` публікується як `sha-<коміт>` і `main`, з тегу `v1.0.0` —
  як `1.0.0`, `1.0`, `1`, `latest`. Збірка образу — обов'язкова перевірка перед злиттям.
- **Діагностика**: API, що слухає `127.0.0.1`, знайдено за чек-листом із лекції (5 кроків з командами й виводом).
  Окремо знайшла й виправила справжню проблему: UI був `unhealthy`, бо в Alpine `localhost` спершу йде на IPv6.
- Старі `docker-compose.yml`, `Dockerfile.dev`, `.env.docker` апстріму прибрано; стан Лаб. 4 збережено тегом `lab-04`.

### Бонуси

| Бонус | Що зроблено |
|---|---|
| Режим розробки | профіль `dev`: `docker compose --profile dev watch` — правки коду API синхронізуються й підхоплюються `--reload`, зміна `requirements.txt` перезбирає образ; UI — Vite з bind mount і окремим томом `node_modules` |
| Сканування образу | задача Trivy в CI, звіт артефактом, конвеєр не блокує; знахідки — старі закріплені Python-залежності й системні пакети базових образів |
| Багатоархітектурний образ | `linux/amd64` + `linux/arm64` під одним тегом, перевірено `docker buildx imagetools inspect` |

## Запуск стеку

Потрібні Git і Docker із Compose v2. Обидва репозиторії клонуються поруч — compose збирає UI з `../wishlist-ui`.

```bash
git clone https://github.com/tyshchenkooleksandra-hue/wishlist-api.git
git clone https://github.com/tyshchenkooleksandra-hue/wishlist-ui.git
cd wishlist-api
cp .env.example .env
```

У `.env` заповнити `POSTGRES_PASSWORD` і `SECRET_KEY` (будь-які довгі рядки), потім:

```bash
docker compose up -d --build
docker compose ps          # усі чотири сервіси — healthy
```

| Адреса | Що там |
|---|---|
| http://localhost:8080 | інтерфейс |
| http://localhost:8000/docs | Swagger API |
| http://localhost:8000/health | стан API |

Зупинити: `docker compose down` (дані залишаються в томі), `docker compose down -v` — разом з даними.

Готові образи без збирання:

```bash
docker pull ghcr.io/tyshchenkooleksandra-hue/wishlist-api:1.0.0
docker pull ghcr.io/tyshchenkooleksandra-hue/wishlist-ui:1.0.0
```

Якщо `docker compose up` обривається з `tls: bad record MAC`, це збій мережі під час завантаження образу:
повторіть команду, за потреби вимкнувши VPN.
