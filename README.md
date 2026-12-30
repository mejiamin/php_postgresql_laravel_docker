# PHP, SQL & PostgreSQL, Laravel, Docker | 16 Уроков

## Уроки:

**Этап 1 - 4 урока: PHP**

1. Переменные и типы данных
2. Управление потоком и функции
3. ООП в PHP
4. Файлы и обработка ошибок

**Этап 2 - 3 урока: SQL & PostgreSQL**

5. SELECT, INSERT, UPDATE, DELETE
6. **👉 JOIN, подзапросы, индексы**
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

## Урок 6: JOIN, подзапросы и индексы

В уроке 5 всё лежало в одной таблице, и категория была просто строкой. В реальных проектах данные раскладывают по нескольким таблицам и связывают ключами. Сегодня научимся собирать их обратно запросами.

### 1. Зачем несколько таблиц

Если хранить `'электроника'` строкой в каждом товаре, опечатка `'электроннка'` создаст «новую» категорию, а переименование потребует обновить тысячи строк. Поэтому категорию выносят в отдельную таблицу, а в товаре хранят только ссылку на неё. Эта ссылка называется **внешним ключом** (`FOREIGN KEY`), и база не позволит сослаться на несуществующую категорию.

Мы построим мини-магазин из пяти таблиц:

```
categories ──< products ──< order_items >── orders >── customers
```

Связи «один ко многим»: в одной категории много товаров, у одного клиента много заказов. Заказ и товар связаны «многие ко многим» (в заказе много товаров, товар входит в разные заказы), и эту связь реализует промежуточная таблица `order_items`.

### 2. Подготовка схемы

Скрипт удалит таблицу `products` из прошлого урока. Твой `lesson5.sql` остаётся в файле, поэтому ничего не потеряется. Если хочешь оставить старую базу нетронутой, сначала выполни `CREATE DATABASE shop2;` и подключись к ней через `\c shop2`.

Сохрани как `setup6.sql`:

```sql
DROP TABLE IF EXISTS order_items, orders, customers, products, categories;

CREATE TABLE categories (
    id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE products (
    id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_id INTEGER NOT NULL REFERENCES categories(id),
    name        VARCHAR(100)  NOT NULL,
    price       NUMERIC(10,2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE customers (
    id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name  VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    city  VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INTEGER     NOT NULL REFERENCES customers(id),
    status      VARCHAR(20) NOT NULL DEFAULT 'new',
    created_at  TIMESTAMP   NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id   INTEGER       NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id INTEGER       NOT NULL REFERENCES products(id),
    quantity   INTEGER       NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL   -- цена на момент заказа
);

INSERT INTO categories (name) VALUES
    ('электроника'), ('мебель'), ('канцелярия'), ('книги');

INSERT INTO products (category_id, name, price) VALUES
    (1, 'Ноутбук',    75000.00),
    (1, 'Мышь',        2500.00),
    (1, 'Клавиатура', 11000.00),
    (2, 'Стол',       18000.00),
    (2, 'Кресло',     32000.00),
    (3, 'Блокнот',      250.00);

INSERT INTO customers (name, email, city) VALUES
    ('Анна',  'anna@example.com',  'Москва'),
    ('Борис', 'boris@example.com', 'Казань'),
    ('Вера',  'vera@example.com',  'Москва'),
    ('Глеб',  'gleb@example.com',  'Сочи');

INSERT INTO orders (customer_id, status) VALUES
    (1, 'paid'), (1, 'paid'), (2, 'new'), (3, 'paid');

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1,  1, 75000.00),
    (1, 2,  2,  2500.00),
    (2, 6, 10,   250.00),
    (3, 4,  1, 18000.00),
    (3, 5,  1, 32000.00),
    (4, 3,  1, 11000.00),
    (4, 2,  1,  2500.00);
```

Обрати внимание: в `order_items` есть `unit_price`, хотя цена уже лежит в `products`. Это не ошибка. Цена товара завтра изменится, а сумма уже оформленного заказа меняться не должна, поэтому цену на момент покупки копируют в строку заказа.

`ON DELETE CASCADE` означает: при удалении заказа его строки удалятся автоматически.

Запуск: `psql -U postgres -d shop -f setup6.sql`

В категории «книги» нет товаров, а у клиента Глеба нет заказов. Это сделано намеренно: на них мы увидим разницу между видами JOIN.

### 3. JOIN

Алиасы (`p`, `c`) сокращают запись. Без них пришлось бы писать `products.category_id = categories.id`.

**INNER JOIN** (или просто `JOIN`) оставляет только строки, у которых нашлась пара в обеих таблицах:

```sql
SELECT p.name, p.price, c.name AS category
FROM products p
JOIN categories c ON c.id = p.category_id;
```

Категории «книги» в результате нет: товаров с ней не связано.

**LEFT JOIN** оставляет все строки левой таблицы, а если пары нет, подставляет `NULL`:

```sql
SELECT c.name AS category, p.name AS product
FROM categories c
LEFT JOIN products p ON p.category_id = c.id;
```

Теперь «книги» присутствуют, а в колонке `product` у них `NULL`. Это основной инструмент для вопросов вида «покажи всех клиентов, даже тех, кто ничего не заказывал».

Есть ещё `RIGHT JOIN` (зеркальный LEFT, на практике используется редко: проще поменять таблицы местами) и `FULL JOIN` (все строки с обеих сторон).

**Цепочка JOIN** собирает больше двух таблиц:

```sql
SELECT o.id AS order_id, cu.name AS customer, p.name AS product, oi.quantity
FROM orders o
JOIN customers   cu ON cu.id = o.customer_id
JOIN order_items oi ON oi.order_id = o.id
JOIN products    p  ON p.id = oi.product_id
ORDER BY o.id;
```

**Типичная ловушка.** Условие на правую таблицу в `WHERE` ломает LEFT JOIN:

```sql
-- Неверно: строки с NULL отфильтруются, получится обычный INNER JOIN
SELECT c.name, p.name
FROM categories c
LEFT JOIN products p ON p.category_id = c.id
WHERE p.price > 1000;

-- Верно: условие внутри ON
SELECT c.name, p.name
FROM categories c
LEFT JOIN products p ON p.category_id = c.id AND p.price > 1000;
```

### 4. GROUP BY и HAVING

`GROUP BY` разбивает строки на группы, а агрегатные функции считаются внутри каждой группы:

```sql
SELECT c.name AS category, COUNT(p.id) AS products_count
FROM categories c
LEFT JOIN products p ON p.category_id = c.id
GROUP BY c.name;
```

Результат: электроника 3, мебель 2, канцелярия 1, книги 0.

Здесь важна разница между `COUNT(*)` и `COUNT(p.id)`. `COUNT(*)` считает строки, поэтому у «книг» получилась бы 1 (строка с `NULL`). `COUNT(p.id)` пропускает `NULL` и честно даёт 0.

Правило: каждая колонка в `SELECT`, не обёрнутая в агрегат, должна быть в `GROUP BY`.

Сумма каждого заказа:

```sql
SELECT o.id, SUM(oi.quantity * oi.unit_price) AS total
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id
ORDER BY o.id;
```

Для заказа 1 получится 80000.00 (75000 плюс 2 мыши по 2500).

**HAVING** фильтрует уже готовые группы. `WHERE` работает до группировки и видит отдельные строки, `HAVING` работает после и видит агрегаты:

```sql
SELECT o.customer_id, SUM(oi.quantity * oi.unit_price) AS spent
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.customer_id
HAVING SUM(oi.quantity * oi.unit_price) > 20000;
```

Порядок выполнения: `FROM/JOIN`, затем `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`. Он объясняет, почему алиас из `SELECT` нельзя использовать в `WHERE` и `HAVING`.

**COALESCE** подставляет значение вместо `NULL`. Он нужен, когда LEFT JOIN даёт пустые суммы:

```sql
SELECT COALESCE(SUM(x), 0) FROM ...;   -- NULL превратится в 0
```

### 5. Подзапросы

Подзапрос — это `SELECT` внутри другого запроса.

**Скалярный** (возвращает одно значение):

```sql
-- Товары дороже средней цены
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

**С IN** (возвращает список):

```sql
-- Клиенты, у которых есть хотя бы один заказ
SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders);
```

**EXISTS / NOT EXISTS** проверяет, есть ли хотя бы одна строка. Это самый надёжный способ найти «тех, у кого чего-то нет»:

```sql
-- Клиенты без заказов
SELECT name FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```

Подзапрос здесь ссылается на `c.id` из внешнего запроса, такой подзапрос называется коррелированным. `SELECT 1` — привычная запись: содержимое не важно, важно только наличие строк.

Для `NOT IN` есть ловушка: если в подзапросе встретится хотя бы один `NULL`, условие не вернёт ничего. С `NOT EXISTS` такой проблемы нет, поэтому предпочитай его.

**CTE (`WITH`)** даёт подзапросу имя и делает длинные запросы читаемыми:

```sql
WITH order_totals AS (
    SELECT order_id, SUM(quantity * unit_price) AS total
    FROM order_items
    GROUP BY order_id
)
SELECT o.id, c.name, ot.total
FROM orders o
JOIN customers c      ON c.id = o.customer_id
JOIN order_totals ot  ON ot.order_id = o.id;
```

### 6. Индексы

Без индекса запрос `WHERE customer_id = 42` проверяет каждую строку таблицы (Seq Scan). Индекс — отдельная структура (по умолчанию B-дерево), которая позволяет найти нужные строки быстро, как оглавление в книге.

```sql
CREATE INDEX idx_orders_customer_id ON orders (customer_id);
```

Что нужно знать:

PostgreSQL автоматически создаёт индексы для `PRIMARY KEY` и `UNIQUE`, но **не** для внешних ключей. Колонки вроде `orders.customer_id` и `order_items.order_id` нужно индексировать самому: по ним постоянно идут JOIN и фильтры.

Индекс ускоряет чтение, но замедляет `INSERT`, `UPDATE` и `DELETE` и занимает место, потому что его нужно обновлять вместе с таблицей. Поэтому индексируют то, по чему реально ищут, а не всё подряд.

Увидеть план выполнения можно через `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE SELECT * FROM order_log WHERE customer_id = 42;
```

В выводе смотри на тип сканирования: `Seq Scan` (перебор всей таблицы) или `Index Scan` / `Bitmap Index Scan` (по индексу), и на время `Execution Time`. На маленьких таблицах планировщик всё равно выберет `Seq Scan`, потому что так быстрее, поэтому для эксперимента нужны данные побольше. Сгенерируем их:

```sql
CREATE TABLE order_log AS
SELECT
    g                                  AS id,
    1 + floor(random() * 1000)::int    AS customer_id,
    round((random() * 10000)::numeric, 2) AS amount
FROM generate_series(1, 200000) AS g;
```

Это 200 000 строк, созданных одним запросом.

## Практическое задание

Создай файл `lesson6.sql`. Сначала выполни `setup6.sql`, затем пиши запросы по порядку, каждый под своим комментарием `-- N`.

**Часть 1. JOIN**

1. Список товаров: название, цена, название категории. Сортировка по цене по возрастанию.
2. Все категории с количеством товаров в каждой, включая пустые категории.
3. Для каждого заказа: id заказа, имя клиента, статус и сумма заказа. Сортировка по id.
4. Все клиенты и сумма всех их заказов. Клиенты без заказов тоже должны быть в списке, с суммой 0. Сортировка по сумме по убыванию.

**Часть 2. Группировка и подзапросы**

5. Клиенты, потратившие в сумме больше 20000.
6. Товары дороже средней цены.
7. Клиенты, у которых нет ни одного заказа (через `NOT EXISTS`).
8. Самый продаваемый товар по общему количеству проданных штук: название и количество.

**Часть 3. Индексы**

9. Создай таблицу `order_log` из примера выше.
10. Выполни `EXPLAIN ANALYZE SELECT * FROM order_log WHERE customer_id = 42;` и запиши тип сканирования и время.
11. Создай индекс по `customer_id`, затем повтори тот же `EXPLAIN ANALYZE`. Сравни результат.

Эталон для сверки:

| Запрос | Что должно получиться |
|---|---|
| 2 | электроника 3, мебель 2, канцелярия 1, книги 0 |
| 4 | Анна 82500, Борис 50000, Вера 13500, Глеб 0 |
| 5 | Анна, Борис |
| 6 | Ноутбук, Кресло (средняя цена 23125) |
| 7 | Глеб |
| 8 | Блокнот, 10 шт. |

В пунктах 10 и 11 точное время у тебя будет своё. Главное, чтобы `Seq Scan` сменился на `Index Scan` или `Bitmap Index Scan`, а время упало в разы.

---

## Решение практического задания

Вот решение `lesson6.sql`. Предварительно выполни `setup6.sql`.

```sql
-- ===== Часть 1. JOIN =====

-- 1. Товары с категориями, по возрастанию цены
SELECT p.name, p.price, c.name AS category
FROM products p
JOIN categories c ON c.id = p.category_id
ORDER BY p.price;
-- Блокнот 250, Мышь 2500, Клавиатура 11000, Стол 18000, Кресло 32000, Ноутбук 75000

-- 2. Категории с количеством товаров (включая пустые)
SELECT c.name AS category, COUNT(p.id) AS products_count
FROM categories c
LEFT JOIN products p ON p.category_id = c.id
GROUP BY c.name
ORDER BY products_count DESC, c.name;
-- электроника 3, мебель 2, канцелярия 1, книги 0

-- 3. Заказы: клиент, статус, сумма
SELECT
    o.id AS order_id,
    cu.name AS customer,
    o.status,
    SUM(oi.quantity * oi.unit_price) AS total
FROM orders o
JOIN customers   cu ON cu.id = o.customer_id
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id, cu.name, o.status
ORDER BY o.id;
-- 1 Анна paid 80000 | 2 Анна paid 2500 | 3 Борис new 50000 | 4 Вера paid 13500

-- 4. Все клиенты и сумма их заказов (у Глеба 0)
SELECT
    cu.name AS customer,
    COALESCE(SUM(oi.quantity * oi.unit_price), 0) AS spent
FROM customers cu
LEFT JOIN orders      o  ON o.customer_id = cu.id
LEFT JOIN order_items oi ON oi.order_id = o.id
GROUP BY cu.id, cu.name
ORDER BY spent DESC;
-- Анна 82500, Борис 50000, Вера 13500, Глеб 0


-- ===== Часть 2. Группировка и подзапросы =====

-- 5. Потратили больше 20000
SELECT cu.name, SUM(oi.quantity * oi.unit_price) AS spent
FROM customers cu
JOIN orders      o  ON o.customer_id = cu.id
JOIN order_items oi ON oi.order_id = o.id
GROUP BY cu.id, cu.name
HAVING SUM(oi.quantity * oi.unit_price) > 20000
ORDER BY spent DESC;
-- Анна 82500, Борис 50000

-- 6. Товары дороже средней цены (средняя = 23125)
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products)
ORDER BY price DESC;
-- Ноутбук 75000, Кресло 32000

-- 7. Клиенты без заказов
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
-- Глеб

-- 8. Самый продаваемый товар по штукам
SELECT p.name, SUM(oi.quantity) AS sold
FROM products p
JOIN order_items oi ON oi.product_id = p.id
GROUP BY p.id, p.name
ORDER BY sold DESC
LIMIT 1;
-- Блокнот 10


-- ===== Часть 3. Индексы =====

-- 9. Тестовая таблица на 200 000 строк
DROP TABLE IF EXISTS order_log;

CREATE TABLE order_log AS
SELECT
    g                                     AS id,
    1 + floor(random() * 1000)::int       AS customer_id,
    round((random() * 10000)::numeric, 2) AS amount
FROM generate_series(1, 200000) AS g;

ANALYZE order_log;   -- обновить статистику, чтобы планировщик видел реальные данные

-- 10. До индекса
EXPLAIN ANALYZE SELECT * FROM order_log WHERE customer_id = 42;

-- 11. Создаём индекс и повторяем
CREATE INDEX idx_order_log_customer_id ON order_log (customer_id);
ANALYZE order_log;

EXPLAIN ANALYZE SELECT * FROM order_log WHERE customer_id = 42;
```

**Что должно получиться в пунктах 10 и 11.** Числа у тебя будут свои, но картина такая:

| | Тип сканирования | Время (порядок величины) |
|---|---|---|
| До индекса | `Seq Scan` или `Parallel Seq Scan` (в плане может быть `Gather`) | единицы или десятки миллисекунд |
| После индекса | `Bitmap Index Scan` + `Bitmap Heap Scan` (или `Index Scan`) | доли миллисекунды |

В плане до индекса есть строка `Rows Removed by Filter` с числом около 199 800. Это количество строк, которые база прочитала и выбросила, чтобы найти ~200 нужных. Индекс убирает эту лишнюю работу.

**Ключевые моменты решения:**

В запросе 3 все колонки из `SELECT`, не обёрнутые в агрегат (`o.id`, `cu.name`, `o.status`), перечислены в `GROUP BY`. Это то самое правило из урока. Без этого PostgreSQL выдаст ошибку.

В запросе 4 нужны **два** `LEFT JOIN`, а не один. Если после `LEFT JOIN orders` поставить обычный `JOIN order_items`, строка Глеба (у него нет заказов, значит, нет и позиций) отфильтруется, и он пропадёт из результата. `COALESCE` превращает `NULL` из пустой суммы в 0.

В запросе 5 условие стоит в `HAVING`, а не в `WHERE`, потому что фильтруется уже посчитанная сумма. Алиас `spent` в `HAVING` использовать нельзя, поэтому выражение пришлось повторить.

В запросе 8 `LIMIT 1` возьмёт одну строку даже при ничьей. Если бы у двух товаров было по 10 проданных штук, второй просто не показался бы. Для учебных данных это не важно, но в реальной отчётности стоит помнить.

В пункте 11 стоит повторный `ANALYZE`. Это команда, которая обновляет статистику таблицы, по которой планировщик решает, использовать ли индекс. В реальной работе её запускает автоматически autovacuum, но в эксперименте, сразу после создания таблицы, запускать вручную надёжнее.

Индекс сработал потому, что условие **селективное**: под `customer_id = 42` попадает примерно 0,1% строк. Если бы фильтр отбирал половину таблицы, планировщик всё равно выбрал бы `Seq Scan`, и это было бы правильное решение.

**Бонус.** В уроке я говорил, что внешние ключи PostgreSQL не индексирует сам. Вот индексы, которые стоило бы добавить в схему магазина:

```sql
CREATE INDEX idx_products_category_id   ON products (category_id);
CREATE INDEX idx_orders_customer_id     ON orders (customer_id);
CREATE INDEX idx_order_items_order_id   ON order_items (order_id);
CREATE INDEX idx_order_items_product_id ON order_items (product_id);
```

Запусти файл, сверь результаты с эталоном и переходим к Уроку 7: подключение PHP к PostgreSQL через PDO.
