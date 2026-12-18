# PHP, SQL & PostgreSQL, Laravel, Docker | 16 Уроков

## Уроки:

**Этап 1 - 4 урока: PHP**

1. Переменные и типы данных
2. Управление потоком и функции
3. ООП в PHP
4. Файлы и обработка ошибок

**Этап 2 - 3 урока: SQL & PostgreSQL**

5. **👉 SELECT, INSERT, UPDATE, DELETE**
6. JOIN, подзапросы, индексы
7. PHP + PostgreSQL через PDO

**Этап 3 - 6 урока: Laravel**

8. Composer и установка Laravel
9. Роутинг и контроллеры
10. Миграции и Eloquent ORM
11. REST API и валидация
12. Аутентификация и Middleware
13. Очереди и фоновые Jobs

**Этап 4 - 3 урока: Docker**

14. Образы, контейнеры, Dockerfile
15. Docker Compose
16. Докеризация Laravel + PostgreSQL

---

Принято, переходим к SQL.

## Урок 5 — SQL и PostgreSQL: SELECT, INSERT, UPDATE, DELETE

### Подготовка

Нужен PostgreSQL 15 или новее. Выбери один из вариантов:

```bash
# macOS
brew install postgresql@16
brew services start postgresql@16
psql postgres

# Ubuntu
sudo apt install postgresql
sudo -u postgres psql

# Если Docker уже стоит (быстрый путь, подробно разберём на этапе 4)
docker run --name pg-learn -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:16
docker exec -it pg-learn psql -U postgres
```

Ты окажешься в консоли `psql`. Полезные команды (они начинаются с `\` и не требуют `;`):

```
\l          список баз данных
\c shop     подключиться к базе shop
\dt         список таблиц
\d products описание таблицы
\q          выход
```

Создай базу и подключись к ней:

```sql
CREATE DATABASE shop;
\c shop
```

Несколько правил синтаксиса:
- Каждый запрос заканчивается `;`.
- Ключевые слова не зависят от регистра, но по соглашению их пишут заглавными.
- Строки берутся в **одинарные** кавычки: `'Ноутбук'`. Двойные кавычки нужны для имён таблиц и колонок.
- Комментарии: `-- до конца строки`.

### 1. Таблицы и типы данных

Данные в реляционной БД хранятся в таблицах: колонки задают структуру, строки содержат записи. Создаём таблицу товаров:

```sql
CREATE TABLE products (
    id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(100)   NOT NULL,
    price       NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    discount    NUMERIC(5, 2)  NOT NULL DEFAULT 0 CHECK (discount BETWEEN 0 AND 100),
    in_stock    BOOLEAN        NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMP      NOT NULL DEFAULT NOW()
);
```

Основные типы:

| Тип | Для чего |
|---|---|
| `INTEGER`, `BIGINT` | целые числа |
| `NUMERIC(10, 2)` | точные десятичные числа: 10 цифр всего, 2 после запятой |
| `VARCHAR(n)`, `TEXT` | строки с ограничением длины и без него |
| `BOOLEAN` | `TRUE` / `FALSE` |
| `TIMESTAMP`, `DATE` | дата и время, только дата |

Деньги всегда хранят в `NUMERIC`, не в `FLOAT`. Помнишь урок 1, где мы считали цены? Числа с плавающей точкой дают ошибки округления вроде `0.1 + 0.2 = 0.30000000000000004`, а в финансах это недопустимо.

Что значат ограничения:
- `PRIMARY KEY` — уникальный идентификатор строки.
- `GENERATED ALWAYS AS IDENTITY` — база сама выдаёт `id` по порядку (1, 2, 3…).
- `NOT NULL` — значение обязательно.
- `DEFAULT` — значение, если при вставке ничего не указали.
- `CHECK` — произвольное условие. Цена `-5` база не пропустит.

Ограничения защищают данные на уровне БД, даже если в коде приложения есть баг.

### 2. INSERT — добавление данных

```sql
-- Одна строка. Колонки, которые не указаны, берут DEFAULT
INSERT INTO products (name, price, discount)
VALUES ('Ноутбук', 75000.00, 10);

-- Несколько строк сразу
INSERT INTO products (name, price)
VALUES
    ('Мышь', 2500.00),
    ('Клавиатура', 11052.63);

-- RETURNING (особенность PostgreSQL) возвращает данные вставленной строки
INSERT INTO products (name, price)
VALUES ('Монитор', 24990.00)
RETURNING id;
```

`RETURNING id` пригодится в Laravel и PDO: так ты сразу узнаешь id новой записи, без лишнего запроса.

### 3. SELECT — чтение данных

```sql
SELECT * FROM products;             -- все колонки (в реальном коде лучше перечислять нужные)
SELECT name, price FROM products;   -- только нужные колонки
```

**Фильтрация через WHERE:**

```sql
SELECT name, price FROM products WHERE price > 5000;
SELECT * FROM products WHERE discount > 0 AND in_stock = TRUE;
SELECT * FROM products WHERE price < 1000 OR price > 50000;
SELECT * FROM products WHERE NOT in_stock;
```

**Полезные операторы:**

```sql
-- BETWEEN включает обе границы
SELECT * FROM products WHERE price BETWEEN 2000 AND 30000;

-- IN — одно из значений списка
SELECT * FROM products WHERE name IN ('Мышь', 'Монитор');

-- LIKE — поиск по шаблону: % значит «любые символы», _ значит «один символ»
SELECT * FROM products WHERE name LIKE 'К%';       -- начинается с К
SELECT * FROM products WHERE name ILIKE '%к%';     -- ILIKE не учитывает регистр (только PostgreSQL)

-- NULL нельзя сравнивать через =, нужен IS NULL
SELECT * FROM products WHERE discount IS NULL;
SELECT * FROM products WHERE discount IS NOT NULL;
```

**Сортировка и ограничение:**

```sql
SELECT name, price FROM products ORDER BY price DESC;            -- от дорогих к дешёвым
SELECT name, price FROM products ORDER BY discount DESC, name;   -- по нескольким полям

SELECT name, price FROM products ORDER BY price DESC LIMIT 3;    -- топ-3
SELECT name, price FROM products ORDER BY id LIMIT 10 OFFSET 20; -- пагинация: пропустить 20, взять 10
```

Без `ORDER BY` порядок строк не гарантирован. Если порядок важен, указывай его явно.

**Вычисляемые колонки и алиасы:**

```sql
SELECT
    name,
    price,
    ROUND(price * (1 - discount / 100), 2) AS final_price
FROM products;
```

`AS final_price` даёт колонке имя. Ровно то же самое считала функция `calcTotal` в PHP, только теперь расчёт происходит в базе.

**Агрегатные функции** сворачивают много строк в одно значение:

```sql
SELECT
    COUNT(*)   AS total_products,
    SUM(price) AS total_price,
    AVG(price) AS avg_price,
    MIN(price) AS cheapest,
    MAX(price) AS most_expensive
FROM products
WHERE in_stock = TRUE;
```

`WHERE` сначала отфильтровывает строки, потом агрегат считается по оставшимся. Группировку `GROUP BY` разберём в следующем уроке.

### 4. UPDATE — изменение данных

```sql
-- Изменить одну строку
UPDATE products SET price = 79000.00 WHERE id = 1;

-- Изменить несколько колонок сразу
UPDATE products SET price = 2700.00, discount = 5 WHERE name = 'Мышь';

-- Значение можно считать от текущего
UPDATE products SET price = price * 1.10 WHERE price < 5000;
```

### 5. DELETE — удаление данных

```sql
DELETE FROM products WHERE id = 3;
DELETE FROM products WHERE in_stock = FALSE;
```

**Главное правило:** `UPDATE` или `DELETE` без `WHERE` затронет **все строки таблицы**. Без отката это одна из самых частых причин потери данных.

Две защитные привычки:

1. Перед `UPDATE` или `DELETE` напиши тот же `WHERE` в `SELECT` и посмотри, какие строки попадут под удар.
2. Используй транзакцию. `BEGIN` открывает её, `ROLLBACK` откатывает всё, `COMMIT` фиксирует:

```sql
BEGIN;
DELETE FROM products WHERE price < 500;
SELECT * FROM products;   -- проверяем результат
ROLLBACK;                 -- не понравилось, откатываем (или COMMIT; чтобы сохранить)
```

Транзакции мы подробно разберём позже, пока достаточно знать этот приём.

---

## Практическое задание

Создай файл `lesson5.sql` и пиши в него все запросы по порядку. Запускай так:

```bash
psql -U postgres -d shop -f lesson5.sql
```

(для варианта с Docker: `docker exec -i pg-learn psql -U postgres -d shop < lesson5.sql`)

**Часть 1. Структура и данные**

Создай таблицу `products` с колонками: `id` (автоинкремент, первичный ключ), `name`, `price`, `discount` (по умолчанию 0), `category` (`VARCHAR(50)`, обязательная), `in_stock` (по умолчанию `TRUE`), `created_at` (по умолчанию текущее время). Добавь `CHECK` на цену и скидку. Если таблица осталась с примера выше, удали её командой `DROP TABLE products;` и создай заново.

Затем одним `INSERT` добавь 8 товаров:

| name | price | discount | category |
|---|---|---|---|
| Ноутбук | 75000.00 | 10 | электроника |
| Мышь | 2500.00 | 0 | электроника |
| Клавиатура | 11052.63 | 5 | электроника |
| Монитор | 24990.00 | 15 | электроника |
| Стол | 18000.00 | 0 | мебель |
| Кресло | 32000.00 | 20 | мебель |
| Лампа | 1500.00 | 0 | мебель |
| Блокнот | 250.00 | 0 | канцелярия |

**Часть 2. Запросы на чтение (по одному на пункт)**

1. Все товары, отсортированные по цене от дорогих к дешёвым.
2. Товары категории `электроника` с ценой от 2000 до 30000 включительно.
3. Товары, в названии которых есть буква «к» (без учёта регистра).
4. Название, цена и итоговая цена со скидкой (`final_price`, округлённая до 2 знаков) для каждого товара, отсортированные по `final_price` по возрастанию.
5. Три самых дорогих товара.
6. Количество товаров, средняя цена и максимальная цена в категории `электроника`.

**Часть 3. Изменение данных**

7. Подними цену всех товаров категории `мебель` на 10%.
8. Пометь `Лампу` как отсутствующую на складе (`in_stock = FALSE`).
9. Удали все товары дешевле 500 рублей.
10. Выведи итоговое состояние таблицы, чтобы проверить результат.

Перед пунктами 7–9 сделай проверочный `SELECT` с тем же `WHERE`, как в разделе про `UPDATE` и `DELETE`. Можешь по желанию обернуть их в `BEGIN` / `ROLLBACK` и убедиться, что откат работает.

---

## Решение практического задания

Вот полное решение `lesson5.sql` с комментариями.

```sql
-- ===== Часть 1. Структура и данные =====

DROP TABLE IF EXISTS products;   -- IF EXISTS: файл можно запускать повторно без ошибок

CREATE TABLE products (
    id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       VARCHAR(100)   NOT NULL,
    price      NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    discount   NUMERIC(5, 2)  NOT NULL DEFAULT 0 CHECK (discount BETWEEN 0 AND 100),
    category   VARCHAR(50)    NOT NULL,
    in_stock   BOOLEAN        NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP      NOT NULL DEFAULT NOW()
);

INSERT INTO products (name, price, discount, category) VALUES
    ('Ноутбук',    75000.00, 10, 'электроника'),
    ('Мышь',        2500.00,  0, 'электроника'),
    ('Клавиатура', 11052.63,  5, 'электроника'),
    ('Монитор',    24990.00, 15, 'электроника'),
    ('Стол',       18000.00,  0, 'мебель'),
    ('Кресло',     32000.00, 20, 'мебель'),
    ('Лампа',       1500.00,  0, 'мебель'),
    ('Блокнот',      250.00,  0, 'канцелярия');


-- ===== Часть 2. Чтение =====

-- 1. Все товары от дорогих к дешёвым
SELECT * FROM products ORDER BY price DESC;

-- 2. Электроника с ценой от 2000 до 30000 (BETWEEN включает обе границы)
SELECT *
FROM products
WHERE category = 'электроника'
  AND price BETWEEN 2000 AND 30000;
-- Результат: Мышь, Клавиатура, Монитор (Ноутбук дороже 30000)

-- 3. Название содержит «к» в любом регистре
SELECT * FROM products WHERE name ILIKE '%к%';
-- Результат: Ноутбук, Клавиатура, Кресло, Блокнот

-- 4. Цена со скидкой, по возрастанию
SELECT
    name,
    price,
    ROUND(price * (1 - discount / 100), 2) AS final_price
FROM products
ORDER BY final_price;

-- 5. Топ-3 по цене
SELECT name, price FROM products ORDER BY price DESC LIMIT 3;
-- Результат: Ноутбук, Кресло, Монитор

-- 6. Статистика по электронике
SELECT
    COUNT(*)             AS total_products,
    ROUND(AVG(price), 2) AS avg_price,
    MAX(price)           AS max_price
FROM products
WHERE category = 'электроника';
-- Результат: 4 | 28385.66 | 75000.00


-- ===== Часть 3. Изменение данных =====

BEGIN;

-- 7. Мебель дорожает на 10%
SELECT name, price FROM products WHERE category = 'мебель';   -- проверка перед UPDATE
UPDATE products SET price = ROUND(price * 1.10, 2) WHERE category = 'мебель';

-- 8. Лампы нет на складе
SELECT * FROM products WHERE name = 'Лампа';                  -- проверка
UPDATE products SET in_stock = FALSE WHERE name = 'Лампа';

-- 9. Удаляем всё дешевле 500
SELECT * FROM products WHERE price < 500;                     -- проверка
DELETE FROM products WHERE price < 500;

COMMIT;   -- если хочешь потренировать откат, замени на ROLLBACK;

-- 10. Итоговое состояние
SELECT * FROM products ORDER BY id;
```

Итоговый `SELECT` должен показать такое (без колонки `created_at`):

| id | name | price | discount | category | in_stock |
|---|---|---|---|---|---|
| 1 | Ноутбук | 75000.00 | 10.00 | электроника | t |
| 2 | Мышь | 2500.00 | 0.00 | электроника | t |
| 3 | Клавиатура | 11052.63 | 5.00 | электроника | t |
| 4 | Монитор | 24990.00 | 15.00 | электроника | t |
| 5 | Стол | 19800.00 | 0.00 | мебель | t |
| 6 | Кресло | 35200.00 | 20.00 | мебель | t |
| 7 | Лампа | 1650.00 | 0.00 | мебель | f |

**На что стоит обратить внимание:**

`ORDER BY final_price` в запросе 4 использует алиас из `SELECT`. В PostgreSQL так можно только в `ORDER BY`. В `WHERE` алиас уже не сработает, потому что `WHERE` выполняется раньше, чем вычисляются выражения из `SELECT`. Там пришлось бы повторить всё выражение целиком.

`ROUND(AVG(price), 2)` в запросе 6 нужен, потому что `AVG` возвращает `NUMERIC` с длинным хвостом знаков (`28385.6575000000000000`). Без округления вывод был бы неудобным.

`ILIKE` в запросе 3 с кириллицей зависит от локали базы. В образе `postgres` из Docker и в обычной установке с UTF-8 всё работает. Если база создана с локалью `C`, регистр у не-ASCII символов может не учитываться. Если найдёшь только «Клавиатуру» и «Кресло» или только «Ноутбук» и «Блокнот», причина в этом.

В пункте 7 `ROUND` формально не обязателен: колонка `NUMERIC(10, 2)` сама округлит значение при записи. Но явное округление показывает намерение и делает запрос понятнее.

Строки с `id = 8` в таблице нет, а новая вставка получит `id = 9`, а не 8. Счётчик `IDENTITY` никогда не переиспользует выданные номера, даже после `DELETE`. Это нормально и даже полезно: старые ссылки на `id` никогда случайно не укажут на другую запись.

Транзакция вокруг части 3 здесь для привычки. В реальной работе так делают всегда, когда запускают `UPDATE` или `DELETE` руками на живой базе.

Запусти файл, сверь вывод с таблицей выше, и переходим к Уроку 6: JOIN, подзапросы и индексы.
