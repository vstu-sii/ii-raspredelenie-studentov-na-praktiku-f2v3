# Продуктовое ревью: AI Review Analyzer (vstu-sii/bachelor-2025-team-berries)

**Лаба 7 · Шаг 1 (Product/VO).** Ревью чужого проекта с альтернативами и ценой каждой. Порог значимости: **3 блокирующих / 4 существенных / 3 мелочи**. Каждое замечание — с местом (path:line), примером и предложением.

---

## 1. Объект и метод

- **Репо:** https://github.com/vstu-sii/bachelor-2025-team-berries (проект «AI Review Analyzer» — анализ отзывов с маркетплейсов). Версия: `origin/main @ ad93d49`, последний коммит 29.12.2025. Тегов/релизов нет.
- **Метод:** каждое заявление README и docs/ сверено с кодом и конфигами; grep-проверки фиксируются. Все выводы воспроизводимы: `git grep` по указанным строкам.
- **Этика:** их код и прод не трогали; единственная правка — отдельная ветка с фиксом одной строки README (см. `readme-fix-pr/README-FIX.md`), всё остальное — письменно.
- **Итог ревью:** главная тема проекта — **расхождение «доки vs код»**: документация описывает другой стек и другую функциональность, чем то, что реально в репозитории.

## 2. Блокирующие (блокируют запуск или приёмку)

### Б1. Бэкенд не стартует: зависимость `express-session` отсутствует в backend/package.json
- **Место:** `backend/server.js:4` — `const session = require('express-session')`; `backend/package.json:14-22` — зависимости express/bcrypt/cors/dotenv/jsonwebtoken/mysql2/axios, **express-session нет**; в `backend/package-lock.json` — 0 вхождений.
- **Пример:** `docker compose up --build` → npm install ставит только заявленное → `node server.js` падает `Cannot find module 'express-session'` → `CMD ["node","server.js"]` (backend/Dockerfile:15) → рестарт-луп контейнера. Корневой `package.json` содержит express-session, но его `start: node server.js` ищет server.js в корне, где его нет — два package.json противоречат друг другу.
- **Предложение:** добавить `express-session` в backend/package.json (одна строка), удалить корневой package.json или превратить в workspace-обёртку; перед merge проверить старт контейнера.

### Б2. Вход без проверки подлинности: JWT по одному Telegram ID
- **Место:** `backend/server.js:240-267` — `/api/auth/login` принимает только `telegram_id` и выдаёт JWT на 7 дней; `:370-432` — `/api/auth/telegram` доверяет присланным `id/first_name` без проверки подписи; `bcrypt` заявлен в `backend/package.json:16`, но в коде **0 вхождений** (grep).
- **Пример:** `curl -X POST .../api/auth/login -H 'Content-Type: application/json' -d '{"telegram_id": 123456789}'` → валидный токен чужого аккаунта со всеми его товарами и анализами. Их же `docs/requirements.md` (UC2) предусматривает Telegram Widget — но hash-подпись Telegram никто не верифицирует.
- **Предложение:** проверять HMAC-подпись Telegram Login Widget (data-check-string с bot token) либо классический пароль + bcrypt; после фикса ротация JWT_SECRET. Сюда же их признанный риск «нет rate limiting» (`docs/quality-report.md:56-57`).

### Б3. Анализ — имитация Math.random при заявленной точности 88%
- **Место:** `backend/server.js:776-794` — комментарий «Имитация анализа», значения `total_reviews/average_rating/positive_count/neutral_count/negative_count` генерируются `Math.random()` и пишутся в БД; `README.md:33-34` — «Точность AI-анализа тональности: ≥ 88% (текущий результат: 88%)»; `docs/testing-report.md:55-64` — «LLM_B: точность 88%».
- **Пример:** POST `/api/projects/:id/analyses` возвращает «Анализ запущен», через 2 секунды статус становится `completed` со случайными числами. Парсер Wildberries и Mistral-клиент лежат в `ml/`, но к API не подключены (см. С3) — метрика 88% измеряет несуществующую функцию.
- **Предложение:** подключить ml-сервис к `/analyses` и провести измеряемый прогон на размеченной выборке (в `data/raw/` есть 7 CSV с реальными отзывами) — либо честно пометить в README и testing-report, что анализ — демо-заглушка, а 88% — offline-эксперимент, и снизить заявленную цифру.

## 3. Существенные

### С1. Секреты в репо — признанный и отложенный риск
- **Место:** `docker-compose.yml:8` — `MYSQL_ROOT_PASSWORD: root`; `:31` — `JWT_SECRET=62863f...` в открытом виде; `keys.json:2-3` — `{"secret": "aboba", "bd_pass": "root"}`; `.env` закоммичен в корне при том, что `.gitignore:9-11` исключает `.env`; `backend/server.js:24,44,54` — fallback-секреты в коде (`'review-analysis-jwt-secret'`, пароль `'root'`).
- **Факт:** их собственный `docs/quality-report.md:52-54` признаёт «API ключи Mistral AI хранятся в конфигурационных файлах» — и откладывает решение до «перехода на Vault».
- **Предложение:** не откладывать: вычистить секреты из истории (`git filter-repo`), `.env.example` в репо, реальные значения в GitHub Secrets/локальном .env, ротация всех ключей (Mistral, JWT, пароль БД). Цена — пара часов, риск — бесплатный.

### С2. README описывает другой проект; раздела «Запуск» нет
- **Место:** `README.md:17-18` — «Backend: Python/FastAPI», «Database: SQLite»; фактически `backend/package.json:13-22` — Node.js/Express 5, `docker-compose.yml:4-5` — MySQL 8 (Python есть только в `ml/`, и тот не запускается — С3). `README.md:20-21` — интеграция «LLM API (**подбор рецептов**)» — копипаста из чужого проекта про рецепты; этот проект про отзывы.
- **Пример:** новый проверяющий по README не может запустить проект: ни одного шага запуска в README нет; существующие `docs/endpoints.md` и `docs/environments.md` не проставлены ссылками.
- **Предложение:** Quickstart в README (`docker compose up -d` → http://localhost:3000 → `POST /api/test/setup` → `GET /api/health`), стек по факту, строку про рецепты удалить.

### С3. ML-сервис не интегрирован и сам не стартует
- **Место:** `ml/Dockerfile:6,8` — `COPY requirements.txt .` и `COPY app/ ./app/` — в `ml/` нет ни requirements.txt, ни папки app/ (файлы api.py, main.py лежат в корне ml/ — проверено `ls`); `ml/main.py:2` — `from app.api import router` — импорт несуществующего пакета; `docker-compose.yml` не содержит ml-сервиса; в `backend/server.js` — 0 обращений к ml (нет ни fetch, ни axios на порт 8000).
- **Факт:** `data/analysed/*.json` — артефакты offline-прогонов существуют, но воспроизвести их из репо нельзя.
- **Предложение:** починить Dockerfile (копировать фактические файлы), добавить ml-сервис в compose, вызвать его из `/analyses` через axios, зафиксировать полный прогон с артефактом в testing-report.

### С4. Заявленные тесты и метрики не воспроизводятся из репо
- **Место:** `docs/testing-report.md:17-21` — «Unit-тесты API: 9 из 9 (100%)»; в репо **нет ни одного тестового файла**; `backend/package.json:7` — `"test": "echo \"Error: no test specified\" && exit 1"`; `.github/` содержит только `.keep` — ни одного workflow/CI.
- **Пример:** сравнение LLM_A/LLM_B (`testing-report.md:55-93`) не содержит ни размера выборки, ни датасета, ни протокола разметки; «пользовательская оценка 86%» опирается на 6 тестировщиков (`:105`).
- **Предложение:** залить тесты (jest + supertest: auth, projects, analyses) и CI-workflow на push; в testing-report — раздел «методология»: датасет, размер выборки, критерий вердикта. Пока — пометить цифры как нес reproduced.

## 4. Мелочи

### М1. Битая ссылка в README:9 — кириллическая «с» в имени файла
`[C4 Diagrams](docs/с4-diagrams.md)` — «с» кириллическая (U+0441), файл на диске `docs/c4-diagrams.md` (латиница) → 404. Готовый однострочный PR: `readme-fix-pr/README-FIX.md`.

### М2. Дубли и шум в server.js
`/api/projects` (:499) и `/api/projects2` (:559) — два эндпоинта одного ресурса; пагинация в первом грузит все строки и режет `slice` (:522-528); `logQuery` (:68-74) печатает SQL и параметры в прод-логи; `error.message` отдаётся клиенту в 8+ местах (:234, :317, :599...).

### М3. Зоопарк портов и прочее
`backend/Dockerfile:13` — `EXPOSE 8081` при приложении на 3000 (`server.js:9`) и маппинге 3000:3000 (`docker-compose.yml:21`); `docker-compose.yml:11-12` публикует 9091 у mysql; `/api/test/setup` (:1020-1064) создаёт данные без авторизации; `frontend/test-auth.html` в прод-статике; `docs/stakeholders.md` — пустой файл; `ml/main.py` — `allow_origins=["*"]` вместе с `allow_credentials=True`.

## 5. Use-cases по их собственному DoD (`docs/definitions.md:15-23`)

| UC | Работает? | Тесты | Деплой | Крит. баги | Вывод |
|----|-----------|-------|--------|-----------|-------|
| UC1 Регистрация | частично (без безопасности) | нет | нет (Б1) | Б2 | условно |
| UC2 Вход | частично (ID без проверки) | нет | нет (Б1) | Б2 | уязвим |
| UC3 Выход | да (`server.js:479-492`) | нет | нет (Б1) | — | ок |
| UC4 Первый анализ | **нет — заглушка** | нет | нет (Б1) | Б3 | не готов |
| UC5 Список товаров | да (`:499-556`) | нет | нет (Б1) | М2 (пагинация) | ок |
| UC6 Просмотр товара | да (`:670-701`) | нет | нет (Б1) | — | ок |

Их `docs/quality-report.md:15` заявляет «все 6 UC работают end-to-end» — противоречит Б1 (деплой не поднимается) и Б3 (UC4 — имитация). DoD-критерий «нет критических багов (severity 1–2)» не выполнен тремя пунктами.

## 6. «Что бы я сделал иначе» — с ценой каждой альтернативы

1. **Сделать запуск и вход честными** (~1–2 дня, $0): `+express-session` в package.json, проверка подписи Telegram (или пароль + bcrypt), `.env.example`, ротация секретов, удаление второго package.json. Эффект: приёмка в принципе становится возможной, главный риск безопасности закрыт.
2. **Подключить ml к продукту** (2–3 дня + <$2 на API): чинить `ml/Dockerfile`, добавить сервис в compose, вызывать из `/analyses`, прогнать `data/raw/` (7 CSV реальных отзывов) через Mistral-бейзлайн с разметкой. Эффект: 88% становится живой цифрой с артефактом, а не таблицей в отчёте.
3. **Привести доки к коду** (2–3 часа): README Quickstart + фактический стек + методология метрик в testing-report + CI-workflow на push. Эффект: проверяющий поднимает проект за 10 минут, а не никогда.

## 7. Забираем себе (3 приёма)

1. Секция «признанные и отложенные риски» в quality-report — у нас в `docs/acceptance.md` появится такой же блок «известные ограничения» с датой решения.
2. Мониторинг as-code с первого релиза: их `monitoring/` (prometheus, grafana provisioning, loki, promtail, alertmanager) — компактный полный набор; перенесём паттерн в прод-репо.
3. `docs/endpoints.md` как единый рукописный справочник API рядом с кодом — заведём такой же в прод-репо в следующем спринте.

## 8. Сверка

Все утверждения проверены по файлам `@ad93d49`: grep `bcrypt` в server.js — 0; `express-session` в backend/package-lock.json — 0; упоминаний ml/порта 8000 в server.js — 0; `docs/с4-diagrams.md` в README — кириллический байт `0xD1 0x81` (cat -A). Против каждого пункта — воспроизводимая команда проверки.
