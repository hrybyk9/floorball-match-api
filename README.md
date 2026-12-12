# Вебсистема обліку матчів та результатів (флорбол)

> Вебсистема з REST API для ведення турнірів, команд, гравців і матчів з автоматичним розрахунком турнірної таблиці.

Курсова робота з дисципліни «Веб-програмування на стороні сервера» на тему «Вебсистема обліку матчів та результатів для спортивної індустрії (REST API на стороні сервера)».

---

## Автор

- **ПІБ**: Грибик Роксолана Ігорівна
- **Група**: ФеІ-25
- **Керівник**: Демків Лідія, доцент кафедри системного проектування
- **Дата виконання**: 12.12.2026

---

## Загальна інформація

- **Тип проєкту**: вебзастосунок (REST API + односторінковий вебінтерфейс)
- **Мова програмування**: Python 3.13 (сервер), JavaScript (клієнт)
- **Фреймворки / бібліотеки**: FastAPI, Uvicorn, SQLAlchemy 2.0 (async, asyncpg), Pydantic v2, pydantic-settings
- **База даних**: PostgreSQL 16 у Docker
- **Клієнт**: HTML5, CSS3, JavaScript без фреймворків (Fetch API)
- **Тестування**: Swagger UI, Postman

---

## Опис функціоналу

-  Створення, редагування й видалення турнірів, команд, гравців і матчів
-  Автоматичний розрахунок турнірної таблиці з результатів матчів (3 очки за перемогу, 1 за нічию)
-  Внесення рахунку матчу
-  Імпорт гравців з CSV-файлу (UTF-8 або Windows-1251)
-  Вхід адміністратора: сервер видає токен, без нього POST, PATCH і DELETE отримують відповідь 401
-  Перевірка правил на сервері: команда не грає сама з собою, номер 1 лише у воротаря, номер унікальний у команді, дата матчу в межах турніру тощо (порушення — відповідь 400 або 422)
-  Відвідувач без входу переглядає таблицю, матчі, команди, гравців і турніри
-  Адаптивний інтерфейс (комп'ютер і телефон)
-  Автоматична документація API (Swagger UI за адресою `/docs`)

---

## Опис основних файлів

| Файл / папка | Призначення |
|---|---|
| `main.py` | Точка входу: створення застосунку FastAPI, підключення роутерів, роздача `static/`, `/health` |
| `app/config.py` | Налаштування з файлу `.env` (підключення до БД, логін і пароль адміністратора) |
| `app/database.py` | Асинхронне підключення до PostgreSQL, створення сесій |
| `app/models.py` | Моделі SQLAlchemy — таблиці `tournaments`, `teams`, `players`, `matches` |
| `app/schemas.py` | Pydantic-схеми запитів і відповідей, перевірка даних |
| `app/auth.py` | Вхід і вихід адміністратора, перевірка токена (`require_admin`) |
| `app/routers/tournaments.py` | REST API для турнірів (змагань) |
| `app/routers/teams.py` | REST API для команд |
| `app/routers/players.py` | REST API для гравців, імпорт з CSV |
| `app/routers/matches.py` | REST API для матчів, внесення рахунку |
| `app/routers/standings.py` | Розрахунок турнірної таблиці |
| `static/index.html`, `static/style.css` | Сторінка вебінтерфейсу і стилі |
| `static/common.js` | Спільні функції: запити до API, іконки, повідомлення |
| `static/auth.js` | Вхід і вихід адміністратора в інтерфейсі |
| `static/navigation.js` | Перемикання розділів і вибір змагання |
| `static/tournaments.js`, `teams.js`, `players.js`, `matches.js` | Розділи інтерфейсу |
| `static/main.js` | Запуск інтерфейсу після завантаження сторінки |
| `seed.py` | Наповнення бази тестовими даними (**видаляє наявні дані!**) |
| `clear_db.py` | Повне очищення бази (**видаляє всі дані!**) |
| `docker-compose.yml` | Контейнер з PostgreSQL 16 |
| `requirements.txt` | Залежності Python |
| `env.example` | Приклад файлу `.env` |
| `postman_collection.json` | Колекція запитів і автотестів для Postman |

---

## Як запустити проєкт «з нуля»

### 1. Встановлення інструментів

- Python 3.13
- Docker Desktop
- Git

### 2. Клонування репозиторію

```bash
git clone https://github.com/hrybyk9/floorball-match-api.git
cd floorball-match-api
```

### 3. Запуск бази даних

Запустіть Docker Desktop, потім:

```bash
docker compose up -d
```

### 4. Встановлення залежностей

```bash
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS
pip install -r requirements.txt
```

### 5. Створення файлу `.env`

Скопіюйте `env.example` у `.env` і впишіть свій пароль адміністратора:

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=sports_db
DB_USER=roksolana
DB_PASSWORD=25
ADMIN_USERNAME=admin
ADMIN_PASSWORD=ваш_пароль
```

Значення `DB_*` мають збігатися з `docker-compose.yml`.

### 6. Тестові дані (необов'язково)

```bash
python seed.py
```

Створює 10 команд, 200 гравців і 3 турніри. Увага: скрипт спершу видаляє всі дані з бази.

### 7. Запуск

```bash
uvicorn main:app --reload
```

- Сайт: http://127.0.0.1:8000
- Документація API (Swagger UI): http://127.0.0.1:8000/docs
- Перевірка роботи сервера: http://127.0.0.1:8000/health

---

## API приклади

Усі шляхи починаються з `/api`. Дані передаються у форматі JSON, назви полів — у стилі camelCase.

### Авторизація

**POST /api/auth/login**

```json
{
  "username": "admin",
  "password": "ваш_пароль"
}
```

**Response:**

```json
{
  "token": "випадковий_рядок_токена",
  "role": "admin"
}
```

Далі токен передається в заголовку кожного змінювального запиту:

```
Authorization: Bearer <token>
```

Також є **POST /api/auth/logout** (вихід) і **GET /api/auth/me** (поточна роль: `admin` або `visitor`).

### Турніри

**GET /api/tournaments/** — список турнірів.

**POST /api/tournaments/** (адміністратор)

```json
{
  "name": "Кубок 2026",
  "year": 2026,
  "startDate": "2026-02-01",
  "endDate": "2026-06-30"
}
```

**PATCH /api/tournaments/{id}**, **DELETE /api/tournaments/{id}** (адміністратор). Турнір, у якому є матчі, видалити не можна (400).

### Команди і гравці

**GET /api/teams**, **GET /api/players** — списки.

**POST /api/teams** (адміністратор)

```json
{
  "name": "Ravens",
  "city": "Львів",
  "foundedYear": 2015
}
```

**POST /api/players/import** (адміністратор) — імпорт гравців з CSV-файлу (multipart/form-data) з колонками `first_name, last_name, position, shirt_number`.

### Матчі

**GET /api/matches/?tournament_id=1** — матчі турніру.

**POST /api/matches/** (адміністратор)

```json
{
  "tournamentId": 1,
  "homeTeamId": 1,
  "awayTeamId": 2,
  "date": "2026-03-14T15:00:00",
  "venue": "Спорткомплекс"
}
```

**PATCH /api/matches/{id}/score** (адміністратор) — внесення рахунку:

```json
{
  "homeScore": 5,
  "awayScore": 3,
  "status": "finished"
}
```

Статуси матчу: `scheduled` (заплановано), `live` (триває), `finished` (зіграно). Вебінтерфейс під час внесення рахунку ставить `finished`; статус `live` можна встановити через API.

### Турнірна таблиця

**GET /api/standings/?tournament_id=1**

```json
[
  {
    "position": 1,
    "teamId": 1,
    "teamName": "Ravens",
    "played": 8,
    "wins": 7,
    "draws": 0,
    "losses": 1,
    "goalsFor": 66,
    "goalsAgainst": 24,
    "goalDifference": 42,
    "points": 21
  }
]
```

### Коди відповідей

| Код | Коли |
|---|---|
| 200 / 201 / 204 | Успіх / створено / видалено |
| 400 | Порушено правило (наприклад, назва вже зайнята) |
| 401 | Немає токена адміністратора або неправильний пароль |
| 404 | Запис не знайдено |
| 422 | Неправильний формат даних (наприклад, від'ємний рахунок) |

---

## Інструкція для користувача

1. **Відвідувач** (без входу):
   - `Таблиця` — турнірна таблиця вибраного змагання і останні результати
   - `Матчі` — усі, заплановані й зіграні матчі
   - `Команди`, `Гравці`, `Усі турніри` — перегляд даних
   - Змагання змінюється посиланням «змінити турнір» у верхній частині сторінки
2. **Адміністратор**:
   - Кнопка `Увійти` → логін і пароль з `.env`
   - Кнопки `+ Додати…` відкривають форми створення турніру, команди, гравця чи матчу
   - Кнопка з рахунком біля матчу відкриває вікно внесення рахунку
   - Кнопки ✎ і 🗑 біля запису — редагування і видалення
   - У розділі `Гравці` — імпорт гравців з CSV-файлу
   - Кнопка `Вийти` завершує сеанс адміністратора

### Postman

Імпортуйте `postman_collection.json` (Import). Відкрийте змінні колекції і впишіть свій пароль у змінну `adminPassword`. Спершу виконайте запит `Auth → login`: токен збережеться автоматично. Усю колекцію можна запустити через Collection Runner.

---

## Скриншоти

**Турнірна таблиця (відвідувач)**

![Турнірна таблиця](screenshots/standings.png)

**Розділ «Матчі»**

![Матчі](screenshots/matches.png)

**Створення турніру (адміністратор)**

![Форма турніру](screenshots/admin-tournament-form.png)

**Внесення рахунку**

![Рахунок матчу](screenshots/admin-score.png)

**Документація API у Swagger UI**

![Swagger UI](screenshots/swagger.png)

**Запуск колекції в Postman**

![Postman Runner](screenshots/postman-runner.png)

---

## Проблеми і рішення

| Проблема | Рішення |
|---|---|
| Сервер не запускається, помилка підключення до БД | Перевірити, що Docker Desktop запущено і контейнер працює (`docker compose up -d`), а значення `DB_*` у `.env` збігаються з `docker-compose.yml` |
| «Невірний логін або пароль» | Перевірити `ADMIN_USERNAME` і `ADMIN_PASSWORD` у `.env` і перезапустити сервер |
| Після перезапуску сервера зміни відповідають 401 | Токени зберігаються в пам'яті сервера — увійти ще раз |
| Порт 8000 зайнятий | Запустити на іншому порту: `uvicorn main:app --reload --port 8001` |
| Імпорт CSV: неправильні літери | Зберегти файл у UTF-8 або Windows-1251, перевірити назви колонок |
| `ModuleNotFoundError` | Активувати `venv` і виконати `pip install -r requirements.txt` |

---

## Використані джерела / література

- Документація FastAPI — https://fastapi.tiangolo.com/
- Документація SQLAlchemy 2.0 — https://docs.sqlalchemy.org/
- Документація Pydantic — https://docs.pydantic.dev/
- Документація PostgreSQL — https://www.postgresql.org/docs/
- Документація Docker — https://docs.docker.com/
- MDN Web Docs (HTML, CSS, JavaScript, Fetch API) — https://developer.mozilla.org/
- Документація Postman — https://learning.postman.com/
