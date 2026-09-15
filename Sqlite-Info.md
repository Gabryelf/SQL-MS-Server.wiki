# 📌 Полная таблица встроенных функций SQLite

---

## 🕐 Дата и время

| Задача | Функция | Пример | Результат |
|--------|---------|--------|-----------|
| Дата и время сейчас (UTC) | `datetime('now')` | `datetime('now')` | `2026-09-15 14:23:07` |
| Дата и время локально | `datetime('now','localtime')` | `datetime('now','localtime')` | `2026-09-15 17:23:07` |
| Только дата | `date('now')` | `date('now')` | `2026-09-15` |
| Только время | `time('now')` | `time('now')` | `14:23:07` |
| Unix-время (секунды) | `strftime('%s','now')` | `strftime('%s','now')` | `1789485787` |
| Год / месяц / день | `strftime('%Y','now')` | `strftime('%m', created_at)` | `09` |
| Формат «15.09.2026» | `strftime('%d.%m.%Y', ...)` | `strftime('%d.%m.%Y','now')` | `15.09.2026` |
| День недели | `strftime('%w','now')` | `strftime('%w','now')` | `2` (0=вс) |
| Юлианский день | `julianday('now')` | `julianday('now')` | `2461300.5` |
| Прибавить дни/часы | `datetime('now','+7 days')` | `datetime('now','+1 month')` | `2026-10-15 …` |
| Разница в днях | `julianday(a) - julianday(b)` | `julianday('now') - julianday(created_at)` | `12.0` |
| Начало месяца | `date('now','start of month')` | `date('now','start of month')` | `2026-09-01` |

**Пример для магазина:** срок годности товара.
```sql
SELECT name,
       date(created_at, '+6 months') AS expire_date,
       CAST(julianday(date(created_at,'+6 months')) - julianday('now') AS INT) AS days_left
FROM products;
```

---

## 🔢 Числовые функции

| Задача | Функция | Пример | Результат |
|--------|---------|--------|-----------|
| Модуль числа | `abs(x)` | `abs(-350)` | `350` |
| Округление | `round(x, n)` | `round(120.456, 2)` | `120.46` |
| Вниз / вверх | `floor()` / `ceil()` | `floor(120.9)` | `120` |
| Остаток от деления | `x % y` | `10 % 3` | `1` |
| Степень | `power(x,y)` | `power(2,10)` | `1024` |
| Квадратный корень | `sqrt(x)` | `sqrt(144)` | `12.0` |
| Случайное дробное [0,1) | `random()` не подходит | `(abs(random()) % 100) / 100.0` | `0.42` |
| Случайное целое 0..99 | `abs(random() % 100)` | `abs(random() % 100)` | `57` |
| Случайное в диапазоне | `abs(random() % (max-min+1)) + min` | `abs(random() % 901) + 100` | `453` (100..1000) |
| Минимум / максимум | `min()` / `max()` | `max(price, 100)` | `350` |
| Знак числа | `sign(x)` | `sign(-5)` | `-1` |

**Пример для магазина:** скидка 10% с округлением до копеек.
```sql
SELECT name, price,
       round(price * 0.9, 2) AS sale_price
FROM products;
```

---

## 🔤 Строковые функции

| Задача | Функция | Пример | Результат |
|--------|---------|--------|-----------|
| Длина строки | `length(s)` | `length('Кофе')` | `4` |
| Верхний регистр | `upper(s)` | `upper('кофе')` | `КОФЕ` |
| Нижний регистр | `lower(s)` | `lower('КОФЕ')` | `кофе` |
| Подстрока | `substr(s, start, len)` | `substr('Шоколад',1,4)` | `Шоко` |
| Замена | `replace(s, a, b)` | `replace('a-b-c','-','/')` | `a/b/c` |
| Обрезка пробелов | `trim(s)` | `trim('  кофе  ')` | `кофе` |
| Склейка строк | `s1 \|\| s2` | `'SKU-' \|\| id` | `SKU-1` |
| Склейка (функция) | `concat(a,b,…)` | `concat('SKU-', id)` | `SKU-1` |
| Позиция подстроки | `instr(s, sub)` | `instr('user@mail.ru','@')` | `5` |
| Замена NULL на значение | `ifnull(x, y)` | `ifnull(quantity, 0)` | `0` |
| Подстановка при NULL | `coalesce(a,b,c)` | `coalesce(discount, 0)` | `0` |
| Форматирование с нулями | `printf('%05d', x)` | `printf('%05d', 42)` | `00042` |
| Формат цены | `printf('%.2f', x)` | `printf('%.2f', 120.5)` | `120.50` |
| Формат «₽» | `printf('%s ₽', x)` | `printf('%.0f ₽', price)` | `350 ₽` |
| Первая буква заглавная | `upper(substr(s,1,1)) \|\| lower(substr(s,2))` | для `'кофе'` | `Кофе` |
| Повтор строки | `replace(hex(zeroblob(n)),'00',s)` | `replace(hex(zeroblob(3)),'00','*')` | `***` |

**Пример для магазина:** артикул и «красивое» имя.
```sql
SELECT
    printf('SKU-%05d', id)                                  AS article,
    upper(substr(name,1,1)) || lower(substr(name,2))        AS pretty_name,
    printf('%.2f ₽', price)                                 AS price_str
FROM products;
```

---

## 💡 Условная логика

| Задача | Синтаксис | Пример | Результат |
|--------|-----------|--------|-----------|
| Если-иначе | `CASE WHEN … THEN … ELSE … END` | `CASE WHEN quantity=0 THEN 'нет' ELSE 'есть' END` | `есть` |
| Простой CASE | `CASE x WHEN v THEN … END` | `CASE status WHEN 1 THEN 'новый' ELSE 'старый' END` | `новый` |
| Короткое «если NULL» | `ifnull(x,y)` | `ifnull(discount, 0)` | `0` |
| Цепочка NULL | `coalesce(a,b,c)` | `coalesce(sale, discount, price)` | `price` |
| Булево → текст | `CASE WHEN x THEN 'да' ELSE 'нет' END` | `CASE WHEN price>100 THEN 'дорого' ELSE 'дёшево' END` | `дорого` |
| NULL-проверка | `x IS NULL` / `IS NOT NULL` | `WHERE discount IS NOT NULL` | — |
| Сравнение с NULL | `x IS y` | `NULL IS NULL` | `1` |

**Пример для магазина:** статус наличия.
```sql
SELECT name, quantity,
       CASE
           WHEN quantity = 0  THEN '❌ нет на складе'
           WHEN quantity < 5  THEN '⚠️ мало'
           ELSE '✅ в наличии'
       END AS stock_status
FROM products;
```

---

## 📊 Агрегатные функции (работают с группами)

| Задача | Функция | Пример | Результат |
|--------|---------|--------|-----------|
| Количество строк | `count(*)` | `count(*)` | `4` |
| Количество не-NULL | `count(col)` | `count(discount)` | `2` |
| Сумма | `sum(x)` | `sum(price * quantity)` | `13320` |
| Среднее | `avg(x)` | `avg(price)` | `187.625` |
| Минимум / максимум | `min(x)` / `max(x)` | `max(price)` | `350` |
| Склейка строк в группе | `group_concat(x, ', ')` | `group_concat(name, ', ')` | `Кофе, Чай, …` |
| Сумма с условием | `sum(CASE WHEN … THEN 1 ELSE 0 END)` | `sum(CASE WHEN quantity=0 THEN 1 ELSE 0 END)` | `1` |
| Общее кол-во уникальных | `count(DISTINCT col)` | `count(DISTINCT category)` | `3` |

**Пример для магазина:** итоги по категориям.
```sql
SELECT category,
       count(*)                        AS items,
       sum(price * quantity)           AS stock_value,
       round(avg(price), 2)            AS avg_price,
       group_concat(name, ', ')        AS names
FROM products
GROUP BY category;
```

---

## 📖 Оконные функции (SQLite 3.25+)

| Задача | Функция | Пример |
|--------|---------|--------|
| Порядковый номер | `row_number()` | `row_number() OVER (ORDER BY price DESC)` |
| Ранг (с пропусками) | `rank()` | `rank() OVER (ORDER BY price DESC)` |
| Плотный ранг | `dense_rank()` | `dense_rank() OVER (ORDER BY category)` |
| Предыдущая строка | `lag(x, 1)` | `lag(price) OVER (ORDER BY id)` |
| Следующая строка | `lead(x, 1)` | `lead(price) OVER (ORDER BY id)` |
| Накопительная сумма | `sum() OVER (…)` | `sum(price*qty) OVER (ORDER BY id)` |
| Разбить на N групп | `ntile(N)` | `ntile(4) OVER (ORDER BY price)` |
| Доля от общего | `x * 1.0 / sum(x) OVER ()` | `price*1.0/sum(price) OVER ()` |

**Пример для магазина:** топ-3 товара по стоимости склада.
```sql
SELECT name,
       price * quantity AS stock_value,
       rank() OVER (ORDER BY price * quantity DESC) AS rnk
FROM products
ORDER BY rnk
LIMIT 3;
```

---

## 📜 JSON-функции (SQLite 3.38+)

| Задача | Функция | Пример |
|--------|---------|--------|
| Создать JSON-объект | `json_object(k,v,…)` | `json_object('id', id, 'name', name)` |
| Создать JSON-массив | `json_array(a,b,…)` | `json_array(1,2,3)` |
| Извлечь значение | `json_extract(j, '$.key')` | `json_extract(tags, '$.color')` |
| Проверить валидность | `json_valid(j)` | `json_valid('{"a":1}')` → `1` |
| Тип значения | `json_type(j, '$.key')` | `'text'` / `'integer'` |
| Массив → строки | `json_each(j)` | `SELECT value FROM json_each('[1,2,3]')` |

**Пример для магазина:** хранить характеристики товара в JSON.
```sql
CREATE TABLE products_json (
    id    INTEGER PRIMARY KEY,
    name  TEXT,
    attrs TEXT DEFAULT '{}'
);

INSERT INTO products_json (name, attrs) VALUES
    ('Кофе', json_object('color','коричневый','weight',250));

SELECT name,
       json_extract(attrs, '$.weight') AS weight_g
FROM products_json;
```

---

## 🔐 Прочие полезные функции

| Задача | Функция | Пример | Результат |
|--------|---------|--------|-----------|
| Тип значения | `typeof(x)` | `typeof(350)` | `integer` |
| Приведение типа | `CAST(x AS type)` | `CAST('120.5' AS REAL)` | `120.5` |
| Целое из строки | `CAST(x AS INTEGER)` | `CAST('42abc' AS INTEGER)` | `42` |
| Хеш MD5 (не встроен) | — | — | — |
| HEX-представление | `hex(x)` | `hex('A')` | `41` |
| Экранирование строки | `quote(x)` | `quote('O''Brien')` | `'O''Brien'` |
| Уникальный идентификатор | `lower(hex(randomblob(8)))` | — | `a3f2c9b1d4e8…` |
| Размер БД | `page_count * page_size` | `SELECT page_count*page_size FROM pragma_page_count(), pragma_page_size()` | байты |
| Версия SQLite | `sqlite_version()` | `sqlite_version()` | `3.45.1` |
| Последний вставленный ID | `last_insert_rowid()` | `SELECT last_insert_rowid()` | `5` |
| Изменено строк | `changes()` | `SELECT changes()` | `1` |

**Пример для магазина:** уникальный публичный код заказа.
```sql
INSERT INTO orders (product_id, qty, public_code)
VALUES (1, 2, lower(hex(randomblob(6))));
-- public_code = 'a3f2c9b1d4e8'
```

---

## 🎁 Шпаргалка: «Топ-20», которые нужны каждый день

| № | Задача | Готовая строка |
|---|--------|----------------|
| 1 | Авто-дата создания | `created_at TEXT DEFAULT (datetime('now'))` |
| 2 | Авто-дата изменения | триггер + `datetime('now')` |
| 3 | Артикул | `printf('SKU-%05d', id)` |
| 4 | Формат цены | `printf('%.2f ₽', price)` |
| 5 | Итого по строке | `price * quantity` |
| 6 | Скидка 10% | `round(price * 0.9, 2)` |
| 7 | Наличие | `CASE WHEN quantity>0 THEN 'да' ELSE 'нет' END` |
| 8 | Безопасное NULL | `coalesce(discount, 0)` |
| 9 | Капитализация | `upper(substr(name,1,1)) \|\| lower(substr(name,2))` |
| 10 | Домен из email | `substr(email, instr(email,'@')+1)` |
| 11 | Возраст записи в днях | `julianday('now') - julianday(created_at)` |
| 12 | Срок годности | `date(created_at, '+6 months')` |
| 13 | Уникальный код | `lower(hex(randomblob(8)))` |
| 14 | Случайная скидка 5–15% | `abs(random() % 11) + 5` |
| 15 | Топ-N | `ORDER BY price*quantity DESC LIMIT 5` |
| 16 | Сумма по категории | `sum(price*quantity) … GROUP BY category` |
| 17 | Доля товара в складе | `price*quantity*1.0 / sum(price*quantity) OVER ()` |
| 18 | Ранг | `rank() OVER (ORDER BY price DESC)` |
| 19 | Обрезка пробелов | `trim(name)` |
| 20 | Проверка типа | `typeof(price)` |

---

## ⚠️ Важные нюансы SQLite

1. **`datetime('now')` → UTC.** Для локального времени добавляйте `'localtime'`.
2. **`concat()` появился в SQLite 3.44** (2023). В старых песочницах используйте `||`.
3. **`floor()` и `ceil()`** — встроены с 3.35. Раньше эмулировали через `CAST(x AS INT)`.
4. **`random()` возвращает 64-битное число**, может быть отрицательным → `abs()` обязателен.
5. **`printf`** = `format()` (синонимы с 3.38).
6. **`round()` в SQLite** округляет «банковским» способом только в некоторых сборках — на практике обычное округление.
7. **Оконные функции** требуют свежей версии — проверьте `SELECT sqlite_version();`.

---

