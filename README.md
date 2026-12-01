<p align="center">
  <img src="client/public/brand/logo.png" alt="HabitTrack" width="320">
</p>

<h1 align="center">HabitTrack MVP</h1>

<p align="center"><strong>Отслеживай. Закрепляй. Развивайся.</strong></p>

<p align="center">
  <a href="https://github.com/dmp11/habittrack-mvp/actions/workflows/ci.yml"><img src="https://github.com/dmp11/habittrack-mvp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ECC71" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/node-%3E%3D22.5-339933?logo=node.js&logoColor=white" alt="Node.js 22.5+">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
</p>

<p align="center">
  <a href="https://habittrack-mvp-production.up.railway.app/"><strong>Открыть демо →</strong></a>
</p>

## О проекте

**HabitTrack** — минималистичный трекер привычек со статистикой. Это SPA на React + TypeScript и REST API на Node.js/Express, которые раздаются с одного домена. Интерфейс полностью на русском, спроектирован mobile-first и работает с часовым поясом пользователя.

Приложение помогает пройти путь от «хочу завести привычку» до «вижу реальный прогресс»: создать привычку, отмечать выполнение каждый день, наблюдать серию и процент выполнения, получать напоминание в 18:00 и выгружать статистику в CSV.

## Скриншоты

<p align="center">
  <img src="docs/screenshots/login.png" alt="Вход в HabitTrack" width="260">
  <img src="docs/screenshots/habits.png" alt="Список привычек" width="560">
</p>
<p align="center"><em>Вход и список привычек</em></p>

<p align="center">
  <img src="docs/screenshots/stats.png" alt="Статистика привычек" width="720">
</p>
<p align="center"><em>Статистика: серия, процент выполнения, тепловая карта и график</em></p>

## Решаемая задача

Люди часто начинают полезные привычки, но быстро теряют мотивацию, потому что:

- отметки хранятся в голове или в заметках и легко забываются;
- непонятно, есть ли реальный прогресс или только ощущение старания;
- сложные трекеры перегружены геймификацией, соцсетями и настройками;
- напоминания приходят не вовремя или не приходят вовсе.

HabitTrack решает это тремя вещами: **простая ежедневная отметка**, **честная статистика за 7 и 30 дней** и **напоминание в 18:00 по местному времени**. Никакой лишней мотивационной шелухи — только данные, по которым видно, что работает, а что стоит изменить.

## Для кого

- Пользователи **18–45 лет без технических навыков**, которым нужен понятный личный инструмент.
- Люди, которые пользуются приложением **с телефона** и хотят отмечать привычки в пару касаний.
- Те, кто хочет видеть **объективную картину**: серию, процент выполнения, динамику счётчиков.
- Пользователи, которым важен **русский интерфейс**, локальные даты и часовой пояс.

## Пользовательские сценарии

1. **Новый пользователь.** Регистрируется, создаёт привычку «Пить воду» с целью 2000 мл, отмечает значение за сегодня и видит первую отметку в тепловой карте.
2. **Ежедневное использование.** Открывает приложение с телефона, отмечает выполненные привычки, при пропуске — исправляет отметку за прошлый день (до 30 дней назад).
3. **Анализ прогресса.** Открывает статистику, смотрит серию и процент за 7/30 дней, сравнивает недели на графике и выгружает CSV для таблицы.

## Возможности

### Аккаунт и сессия

- Регистрация по email, паролю и имени (имя опционально).
- Вход по email/паролю, выход, восстановление пароля по ссылке из письма.
- Профиль: имя и часовой пояс IANA.
- Access-токен живёт в памяти SPA, refresh-токен — в `HttpOnly` cookie с ротацией.

### Привычки

- Два типа: **бинарная** («сделано / не сделано») и **счётчик** (число + цель + единица измерения).
- Расписание по дням недели: ежедневно или выбранные дни.
- Название, описание, цель, единица измерения.
- Редактирование, архивирование и удаление.
- Валидация: название до 80 символов, цель 1…9999, значение отметки 0…9999.

### Отметки

- Отметка на сегодня одним действием.
- Редактирование отметок за прошедшие **30 дней**.
- Для счётчика — ввод значения за день.
- Данные разных пользователей изолированы.

### Статистика

- Тепловая карта активности за 30 дней: выполнено / пропущено / не отмечено.
- Линейный график счётчиков со средними значениями по неделям или месяцам.
- Метрики: выполненные дни, текущая серия (streak), процент выполнения за 7 и 30 дней.
- Экспорт CSV за 30 дней: `date,habit_name,type,value`.
- Пересчёт статистики сразу после изменения отметки.

### Напоминания и PWA

- Ежедневное напоминание в **18:00 по часовому поясу пользователя**.
- Каналы: email и Web Push.
- Повторная отправка в тот же день блокируется, даже если планировщик сработал несколько раз.
- PWA-манифест, фирменные иконки и service worker для показа уведомлений.

### Интерфейс и доступность

- Mobile-first вёрстка, удобные touch-цели.
- Контраст текста не ниже **4.5:1**.
- Lighthouse Accessibility — **100** на экранах входа и статистики.
- Локальный шрифт Montserrat без внешних запросов.
- Единый фирменный стиль по `brandbook.txt`.

## Стек технологий

| Слой | Технологии |
| --- | --- |
| Frontend | React 19, TypeScript 5.9, Vite 7, Tailwind CSS 4, React Router 7 |
| Графики | Chart.js 4, react-chartjs-2 |
| Backend | Node.js 22.5+, Express 4, Zod |
| Аутентификация | JWT (access + refresh), bcryptjs, httpOnly cookie |
| База данных | SQLite через `node:sqlite` (по умолчанию) или PostgreSQL 16 через `pg` |
| Уведомления | Nodemailer (SMTP), web-push (VAPID) |
| Документация API | OpenAPI 3, Swagger UI |
| Тесты | `node:test`, supertest |
| Инфраструктура | Docker, Docker Compose, GitHub Actions, Railway |

## Архитектура

```mermaid
flowchart TB
    Browser["Браузер / PWA"] --> SPA["React + TypeScript SPA"]
    SPA -->|"REST /api"| API["Express API"]
    API --> Auth["JWT, bcrypt, CSRF, rate limit"]
    API --> DB[("SQLite / PostgreSQL")]
    API --> Mail["SMTP"]
    API --> Push["Web Push (VAPID)"]
    Scheduler["Планировщик напоминаний"] --> Mail
    Scheduler --> Push
```

- SPA и API могут работать на одном домене: Express раздаёт собранный фронтенд из `client/dist`.
- В dev-режиме Vite проксирует `/api` на Express.
- SQLite подходит для локального запуска и MVP; PostgreSQL — для постоянного хранения в production.
- Планировщик работает внутри процесса API и проверяет локальное время пользователей раз в минуту.

## Структура проекта

```text
.
├── client/                     # React + TypeScript SPA
│   ├── public/
│   │   ├── brand/              # логотип, иконки, PWA-ассеты
│   │   ├── manifest.webmanifest
│   │   └── sw.js               # service worker для уведомлений
│   └── src/
│       ├── pages/              # вход, привычки, статистика, настройки
│       ├── components/         # карточки, формы, календарь, график
│       ├── context/            # AuthContext
│       ├── api.ts              # клиент REST API
│       └── index.css           # токены палитры и стили
├── server/                     # Express REST API
│   ├── routes/                 # auth, habits, records, stats, misc
│   ├── services/               # JWT, статистика, почта, push, планировщик
│   ├── db/                     # адаптеры SQLite/PostgreSQL и запросы
│   ├── middleware/             # CSRF, валидация, обработка ошибок
│   ├── validation/             # Zod-схемы
│   ├── test/                   # интеграционные тесты
│   ├── openapi.js              # OpenAPI-спецификация
│   └── index.js                # точка входа
├── docs/                       # wireframes, чек-лист тестирования и скриншоты
├── Logo/                       # исходные фирменные логотипы
├── TZ.txt                      # техническое задание
├── brandbook.txt               # правила фирменного стиля
├── Dockerfile
├── docker-compose.yml
└── .github/workflows/ci.yml    # CI: typecheck, tests, build
```

## Быстрый старт

### Требования

- **Node.js 22.5+** (рекомендуется 22 LTS или 24).
- npm 10+.
- Опционально: Docker и Docker Compose.

### Локальный запуск

```bash
git clone https://github.com/dmp11/habittrack-mvp.git
cd habittrack-mvp
npm ci
npm run dev
```

После запуска:

- Frontend: <http://localhost:5173>
- API: <http://localhost:4000/api>
- Swagger UI: <http://localhost:4000/api/docs>
- OpenAPI JSON: <http://localhost:4000/api/openapi.json>

По умолчанию используется SQLite-файл `data/habittrack.db`. Создавать `.env` не обязательно: в dev-режиме временные JWT-секреты генерируются автоматически, но после перезапуска сервера сессии сбрасываются. Для постоянных секретов скопируйте `.env.example` в `.env`.

### Production-сборка

```bash
npm ci
npm run build
npm start
```

`npm start` выставляет `NODE_ENV=production` и запускает сервер, который раздаёт уже собранный SPA из `client/dist` вместе с API и Swagger на одном порту. Сборка выполняется отдельным шагом `npm run build`. В production обязательны:

- `JWT_ACCESS_SECRET` и `JWT_REFRESH_SECRET` — минимум 16 символов каждый;
- HTTPS на reverse proxy, иначе не будут работать `Secure` cookie и Web Push;
- `APP_URL` и `APP_ORIGINS`, совпадающие с публичным адресом приложения.

### Docker Compose

```bash
cp .env.example .env
# заполните JWT_ACCESS_SECRET и JWT_REFRESH_SECRET
docker compose up --build
```

Приложение будет доступно на <http://localhost:4000>, PostgreSQL поднимется в отдельном контейнере. В PowerShell вместо `cp` используйте `Copy-Item .env.example .env`.

## Деплой на Railway

1. В Railway выберите **Deploy from GitHub** и укажите репозиторий.
2. В **Settings → Variables** задайте:

```text
NODE_ENV=production
NODE_VERSION=22
APP_URL=https://<ваш-домен>.up.railway.app
API_URL=https://<ваш-домен>.up.railway.app/api
APP_ORIGINS=https://<ваш-домен>.up.railway.app
JWT_ACCESS_SECRET=<случайная строка не короче 16 символов>
JWT_REFRESH_SECRET=<другая случайная строка не короче 16 символов>
```

Сгенерировать секреты:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

3. В **Settings → Build & Deploy** укажите Build Command `npm ci && npm run build` и Start Command `npm start`.
4. В **Settings → Networking** сгенерируйте публичный домен. Target port должен совпадать с `PORT` (Railway по умолчанию использует `8080`).
5. После изменения переменных нажмите **Redeploy**.

Без `DATABASE_URL` приложение использует SQLite в `data/habittrack.db`, но файловая система Railway не постоянна: данные исчезнут при следующем деплое. Для постоянного хранения добавьте **New → Database → PostgreSQL** — Railway передаст `DATABASE_URL`, и приложение автоматически переключится на PostgreSQL.

## Переменные окружения

Полный шаблон — [`.env.example`](.env.example).

| Переменная | Обязательна | По умолчанию | Назначение |
| --- | --- | --- | --- |
| `NODE_ENV` | В production | `development` | Включает production-проверки, `Secure` cookie и требует JWT-секреты |
| `PORT` | Нет | `4000` | Порт API и SPA |
| `APP_URL` | В production | `http://localhost:5173` | Публичный адрес приложения; используется в письмах и ссылке сброса пароля |
| `API_URL` | Нет | — | Публичный адрес API, если фронтенд и бэкенд разнесены |
| `APP_ORIGINS` | В production | Вычисляется из `APP_URL`/`API_URL` | Разрешённые CORS-origins через запятую |
| `JWT_ACCESS_SECRET` | В production | Временный в dev | Секрет access-токена, минимум 16 символов |
| `JWT_REFRESH_SECRET` | В production | Временный в dev | Секрет refresh-токена, минимум 16 символов |
| `JWT_ACCESS_TTL` | Нет | `15m` | Время жизни access-токена |
| `JWT_REFRESH_TTL_DAYS` | Нет | `30` | Время жизни refresh-токена в днях |
| `DATABASE_URL` | Нет | — | Строка подключения PostgreSQL; при отсутствии используется SQLite |
| `SQLITE_PATH` | Нет | `data/habittrack.db` | Путь к файлу SQLite |
| `SMTP_HOST` | Для писем | — | SMTP-сервер |
| `SMTP_PORT` | Нет | `587` | Порт SMTP |
| `SMTP_USER` | Для писем | — | Логин SMTP |
| `SMTP_PASS` | Для писем | — | Пароль или app password |
| `SMTP_FROM` | Нет | `HabitTrack <noreply@habittrack.local>` | Отправитель писем |
| `VAPID_PUBLIC_KEY` | Для Web Push | — | Публичный VAPID-ключ |
| `VAPID_PRIVATE_KEY` | Для Web Push | — | Приватный VAPID-ключ |
| `VAPID_SUBJECT` | Нет | `mailto:admin@habittrack.local` | Контакт для push-сервисов |
| `RATE_LIMIT_TRUST_PROXY` | За reverse proxy | `false` | Доверять `X-Forwarded-For` для корректного rate limiting |

Сгенерировать VAPID-ключи:

```bash
npm run keys
```

## Скрипты

| Команда | Что делает |
| --- | --- |
| `npm run dev` | Запускает API и Vite одновременно |
| `npm run dev:server` | Только API с `node --watch` |
| `npm run dev:client` | Только Vite dev server |
| `npm run build` | Проверка типов + production-сборка SPA в `client/dist` |
| `npm run typecheck` | `tsc --noEmit` для клиента |
| `npm start` | Production-режим: `NODE_ENV=production node server/index.js` |
| `npm run serve` | Запуск API без принудительного `NODE_ENV=production` |
| `npm test` | Интеграционные тесты API и планировщика |
| `npm run test:watch` | Тесты в watch-режиме |
| `npm run keys` | Генерация VAPID-ключей для Web Push |

## API

Базовый префикс — `/api`. Защищённые методы ожидают:

```http
Authorization: Bearer <accessToken>
```

Access-токен хранится в памяти SPA. Refresh-токен — в cookie `ht_refresh` с флагами `HttpOnly`, `SameSite=Strict`, `Secure` (в production), `Path=/api/auth`; при обновлении он ротируется, а старый хеш сессии удаляется.

Для мутирующих запросов без Bearer-токена (регистрация, логин, refresh, восстановление пароля) нужен заголовок:

```http
X-Requested-With: XMLHttpRequest
```

Это дополнительная защита от CSRF вместе с проверкой `Origin`.

### Эндпоинты

| Метод | Путь | Назначение |
| --- | --- | --- |
| POST | `/api/auth/register` | Регистрация |
| POST | `/api/auth/login` | Авторизация |
| POST | `/api/auth/refresh` | Обновление access/refresh токенов |
| POST | `/api/auth/logout` | Выход и удаление сессии |
| POST | `/api/auth/forgot-password` | Запрос сброса пароля |
| POST | `/api/auth/reset-password` | Установка нового пароля по токену |
| GET/PATCH | `/api/auth/me` | Профиль: имя и часовой пояс |
| GET/POST | `/api/habits` | Список и создание привычек |
| PATCH/DELETE | `/api/habits/{id}` | Редактирование и удаление |
| GET/POST | `/api/records` | Отметки за сегодня и прошлые дни |
| GET | `/api/stats?days=30&period=week` | Статистика, график и метрики |
| GET | `/api/stats/export` | CSV за последние 30 дней |
| GET | `/api/config` | Публичная конфигурация (VAPID-ключ) |
| POST/DELETE | `/api/push/subscribe` | Подписка и отписка Web Push |

Полная спецификация: [`server/openapi.js`](server/openapi.js). В запущенном приложении — `/api/openapi.json` и `/api/docs`.

### Пример: создание привычки

```http
POST /api/habits
Authorization: Bearer <accessToken>
Content-Type: application/json

{
  "name": "Пить воду",
  "type": "counter",
  "frequency": ["mon", "tue", "wed", "thu", "fri", "sat", "sun"],
  "target": 2000,
  "unit": "мл",
  "description": "Восемь стаканов в течение дня"
}
```

### Пример: отметка

```http
POST /api/records
Authorization: Bearer <accessToken>
Content-Type: application/json

{
  "habitId": "00000000-0000-0000-0000-000000000000",
  "date": "2026-11-25",
  "value": 2100
}
```

Ошибки возвращаются в едином формате:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Ошибка валидации данных",
    "details": [
      {
        "path": "password",
        "message": "Пароль должен содержать минимум 8 символов"
      }
    ]
  }
}
```

## База данных

Схема создаётся автоматически при старте (`CREATE TABLE IF NOT EXISTS`) и одинакова для SQLite и PostgreSQL:

- `users` — пользователи, email, bcrypt-хеш пароля, имя, часовой пояс;
- `sessions` — refresh-сессии, хранится только SHA-256 хеш токена;
- `reset_tokens` — одноразовые токены восстановления пароля;
- `habits` — привычки, тип, расписание, цель, единица, статус;
- `records` — отметки по датам с уникальностью `(habit_id, date)`;
- `push_subscriptions` — Web Push-подписки;
- `reminders` — защита от повторных напоминаний за день.

Для PostgreSQL задайте `DATABASE_URL` — адаптер автоматически заменит `?` на `$1…$n`. Для SQLite файл создаётся в `data/` (папка создаётся при старте).

## Уведомления

- **Email.** Планировщик раз в минуту проверяет пользователей, у которых локальное время 18:00, и отправляет письмо, если есть активные привычки без отметки на сегодня. Без SMTP в dev-режиме письмо и ссылка сброса пароля пишутся в консоль и `data/emails.log`.
- **Web Push.** В «Настройках» браузер запрашивает разрешение и создаёт подписку. Нужны VAPID-ключи и HTTPS. Service worker показывает уведомление; офлайн-режим намеренно не реализован.
- **Повторные отправки.** Таблица `reminders` хранит факт отправки по `(user_id, date, channel)`, поэтому дубли исключены.

## Как считается статистика

- Бинарная привычка выполнена, если значение равно `1`.
- Счётчик выполнен, если значение ≥ цели; если цель не задана — если значение > 0.
- Текущая серия не обрывается из-за ещё не отмеченного сегодняшнего дня, но прерывается на пропущенном запланированном дне.
- Процент выполнения считается только по запланированным дням, начиная с даты создания привычки.
- График показывает среднее значение по дням **с отметками** в 7- или 30-дневных корзинах.
- «Выполненных дней» — количество уникальных дат, где выполнена хотя бы одна привычка.

## Безопасность

- Пароли хешируются **bcrypt** с cost 12, открытый пароль никогда не хранится и не возвращается API.
- Access JWT живёт 15 минут и хранится только в памяти SPA; refresh JWT — 30 дней в `HttpOnly` cookie с `SameSite=Strict` и ротацией.
- Сессии и токены восстановления хранятся в БД только в виде SHA-256 хешей.
- CSRF: проверка `Origin` + обязательный `X-Requested-With` для запросов без Bearer-токена.
- Rate limiting: 10 попыток за 15 минут для регистрации/входа/сброса, 5 запросов в час для «Забыли пароль?».
- CORS только для явно разрешённых origins; `helmet` и CSP для SPA.
- Все входные данные проходят валидацию Zod; SQL-запросы параметризованы.
- В production обязательны собственные JWT-секреты; HTTPS обязателен для `Secure` cookie и Web Push.
- Тестами проверена изоляция данных разных пользователей.

## Тестирование и CI

```bash
npm test          # 18 интеграционных тестов: API + планировщик
npm run typecheck # проверка TypeScript
npm run build     # production-сборка
```

Покрыто тестами: регистрация и вход, ротация refresh-токена, CSRF, CRUD привычек, валидация отметок за прошлые дни, пересчёт статистики, CSV за 30 дней, восстановление пароля, изоляция данных, часовые пояса и однократная отправка напоминания.

Ручной чек-лист из 21 кейса: [`docs/testing-checklist.md`](docs/testing-checklist.md).

GitHub Actions (`.github/workflows/ci.yml`) на каждый push и pull request запускает `npm ci`, `npm run typecheck`, `npm test` и `npm run build`.

## Доступность и брендинг

Интерфейс, письма и PWA-уведомления оформлены по [`brandbook.txt`](brandbook.txt):

- **Палитра:** градиент `#2ECC71 → #3498DB`, графитовый текст `#2C3E50`, светло-голубой акцент `#85C1E9`. Токены зафиксированы в `client/src/index.css`; производные оттенки подобраны так, чтобы контраст был не ниже 4.5:1.
- **Типографика:** Montserrat (заголовки 700/800, интерфейс 400–600), локально через `@fontsource/montserrat`.
- **Логотип:** исходники из `Logo/` конвертированы в прозрачные PNG в `client/public/brand/`; цветная версия — на экранах входа, иконка — в шапке, favicon, PWA и уведомлениях.
- **Тон голоса:** поддерживающие лаконичные фразы без фамильярности; слоган — «Отслеживай. Закрепляй. Развивайся».

## Ограничения MVP

- Нет офлайн-режима, геймификации и социальных функций — по приоритету «Won't» из ТЗ.
- Нет тёмной темы, месячных целей, импорта CSV и Redis-кэша — приоритет «Could».
- Figma-прототип заменён текстовыми wireframes: [`docs/wireframes.md`](docs/wireframes.md).
- SQLite подходит для локального запуска; в Railway без PostgreSQL данные не переживают redeploy.

## Дорожная карта

- Тёмная тема и системная тема оформления.
- Месячные цели и гибкие периоды статистики.
- Импорт привычек и отметок из CSV.
- Redis-кэш агрегатов для больших выборок.
- Напоминания с настраиваемым временем и несколькими каналами.
- Экспорт в другие форматы (JSON, XLSX).

## Лицензия

Проект распространяется по лицензии [MIT](LICENSE). Copyright (c) 2026 dmp11.

## Автор

**dmp11** — GitHub: [@dmp11](https://github.com/dmp11)

Если нашли ошибку или хотите предложить улучшение, создайте issue в репозитории. Перед pull request запустите `npm test` и `npm run build`.
