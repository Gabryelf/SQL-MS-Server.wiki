# Мои примеры запросов в MS SQL Server: сортировка и группировка

Я потренировался с запросами в MS SQL Server Management Studio на учебной базе AdventureWorks2022. Ниже — мои примеры по сортировке (`ORDER BY`) и группировке (`GROUP BY`), которые я разобрал и выполнил сам.

---

## Часть 1. Сортировка (ORDER BY) — простые примеры

Для сортировки я использовал таблицу `Person.Person` — там есть имена, фамилии, даты.

### Пример 1. Сортировка по одной колонке (по возрастанию)

```sql
SELECT FirstName, LastName
FROM Person.Person
ORDER BY LastName;
```

Выводит всех людей, отсортированных по фамилии от А до Я.

---

### Пример 2. Сортировка по убыванию

```sql
SELECT FirstName, LastName
FROM Person.Person
ORDER BY LastName DESC;
```

Фамилии от Я до А.

---

### Пример 3. Сортировка по двум колонкам

```sql
SELECT FirstName, LastName
FROM Person.Person
ORDER BY LastName ASC, FirstName ASC;
```

Сначала сортирует по фамилии, а внутри одинаковых фамилий — по имени.

---

### Пример 4. Сортировка по числовой колонке

Взял таблицу `Production.Product` — там есть цены.

```sql
SELECT Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC;
```

Товары от самых дорогих к самым дешевым.

---

### Пример 5. Сортировка с TOP (самые дорогие товары)

```sql
SELECT TOP 10 Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC;
```

Показывает 10 самых дорогих товаров.

---

### Пример 6. Сортировка по дате

```sql
SELECT TOP 10 SalesOrderID, OrderDate, TotalDue
FROM Sales.SalesOrderHeader
ORDER BY OrderDate DESC;
```

10 последних заказов (свежие сверху).

---

### Пример 7. Сортировка по вычисляемому выражению

```sql
SELECT Name, ListPrice, ListPrice * 0.9 AS PriceWithDiscount
FROM Production.Product
ORDER BY PriceWithDiscount DESC;
```

Сортирует по вычисленной колонке со скидкой 10%.

---

### Пример 8. Сортировка с фильтром (WHERE + ORDER BY)

```sql
SELECT Name, ListPrice
FROM Production.Product
WHERE ListPrice > 0
ORDER BY ListPrice DESC;
```

Только товары с ценой больше 0, отсортированные по убыванию цены.

---

## Часть 2. Группировка (GROUP BY) — простые примеры

Для группировки я брал таблицы с категориями.

### Пример 9. Подсчет количества строк (COUNT)

```sql
SELECT COUNT(*) AS TotalPeople
FROM Person.Person;
```

Считает общее количество людей в таблице.

---

### Пример 10. Группировка по одному полю с подсчетом

```sql
SELECT EmailPromotion, COUNT(*) AS CountPeople
FROM Person.Person
GROUP BY EmailPromotion;
```

Показывает, сколько людей в каждой категории `EmailPromotion` (0, 1, 2).

---

### Пример 11. Группировка с сортировкой

```sql
SELECT EmailPromotion, COUNT(*) AS CountPeople
FROM Person.Person
GROUP BY EmailPromotion
ORDER BY CountPeople DESC;
```

То же самое, но самые многочисленные категории сверху.

---

### Пример 12. Группировка по категории товаров

```sql
SELECT ProductSubcategoryID, COUNT(*) AS ProductCount
FROM Production.Product
GROUP BY ProductSubcategoryID
ORDER BY ProductCount DESC;
```

Сколько товаров в каждой подкатегории. (У некоторых может быть NULL — товары без подкатегории.)

---

### Пример 13. Сумма (SUM) с группировкой

```sql
SELECT CustomerID, SUM(TotalDue) AS TotalSpent
FROM Sales.SalesOrderHeader
GROUP BY CustomerID
ORDER BY TotalSpent DESC;
```

Сколько денег потратил каждый покупатель.

---

### Пример 14. Среднее (AVG) с группировкой

```sql
SELECT ProductSubcategoryID, AVG(ListPrice) AS AvgPrice
FROM Production.Product
WHERE ListPrice > 0
GROUP BY ProductSubcategoryID
ORDER BY AvgPrice DESC;
```

Средняя цена товара в каждой подкатегории.

---

### Пример 15. Минимум и максимум (MIN, MAX)

```sql
SELECT ProductSubcategoryID, 
       MIN(ListPrice) AS MinPrice, 
       MAX(ListPrice) AS MaxPrice
FROM Production.Product
WHERE ListPrice > 0
GROUP BY ProductSubcategoryID
ORDER BY ProductSubcategoryID;
```

Самая дешевая и самая дорогая цена в каждой подкатегории.

---

### Пример 16. HAVING — фильтр для групп

```sql
SELECT ProductSubcategoryID, COUNT(*) AS ProductCount
FROM Production.Product
GROUP BY ProductSubcategoryID
HAVING COUNT(*) > 10
ORDER BY ProductCount DESC;
```

Только те подкатегории, где больше 10 товаров.

---

### Пример 17. Группировка по двум полям

```sql
SELECT YEAR(OrderDate) AS OrderYear, 
       MONTH(OrderDate) AS OrderMonth,
       COUNT(*) AS OrderCount
FROM Sales.SalesOrderHeader
GROUP BY YEAR(OrderDate), MONTH(OrderDate)
ORDER BY OrderYear, OrderMonth;
```

Количество заказов по годам и месяцам.

---

### Пример 18. Группировка с JOIN (самый полезный пример)

```sql
SELECT 
    p.FirstName,
    p.LastName,
    COUNT(soh.SalesOrderID) AS OrderCount,
    SUM(soh.TotalDue) AS TotalSpent
FROM Sales.SalesOrderHeader soh
INNER JOIN Sales.Customer c ON soh.CustomerID = c.CustomerID
INNER JOIN Person.Person p ON c.PersonID = p.BusinessEntityID
GROUP BY p.FirstName, p.LastName
ORDER BY TotalSpent DESC;
```

Топ покупателей по сумме покупок с их именами.

---

## Часть 3. Комбинированные примеры (WHERE + GROUP BY + HAVING + ORDER BY)

### Пример 19. Продажи только за 2025 год

```sql
SELECT 
    CustomerID,
    COUNT(*) AS OrderCount,
    SUM(TotalDue) AS TotalSpent
FROM Sales.SalesOrderHeader
WHERE OrderDate >= '2025-01-01' 
  AND OrderDate < '2026-01-01'
GROUP BY CustomerID
HAVING SUM(TotalDue) > 1000
ORDER BY TotalSpent DESC;
```

Покупатели, потратившие больше 1000 в 2025 году.

---

### Пример 20. Средний чек по покупателям

```sql
SELECT 
    CustomerID,
    COUNT(*) AS OrderCount,
    AVG(TotalDue) AS AvgCheck,
    SUM(TotalDue) AS TotalSpent
FROM Sales.SalesOrderHeader
GROUP BY CustomerID
HAVING COUNT(*) >= 5
ORDER BY AvgCheck DESC;
```

Покупатели с 5+ заказами, отсортированные по среднему чеку.

---

## Часть 4. Задания, которые я решил сам

### Задание A
Вывести `FirstName`, `LastName` из `Person.Person`, отсортированные по `FirstName` в обратном порядке.

```sql
SELECT FirstName, LastName
FROM Person.Person
ORDER BY FirstName DESC;
```

---

### Задание B
Вывести 5 самых дешевых товаров из `Production.Product` (только там, где `ListPrice > 0`).

```sql
SELECT TOP 5 Name, ListPrice
FROM Production.Product
WHERE ListPrice > 0
ORDER BY ListPrice ASC;
```

---

### Задание C
Посчитать, сколько товаров в каждой подкатегории (`ProductSubcategoryID`) из `Production.Product`.

```sql
SELECT ProductSubcategoryID, COUNT(*) AS ProductCount
FROM Production.Product
GROUP BY ProductSubcategoryID;
```

---

### Задание D
Посчитать общую сумму продаж (`TotalDue`) для каждого покупателя (`CustomerID`) из `Sales.SalesOrderHeader`, отсортировав по убыванию суммы.

```sql
SELECT CustomerID, SUM(TotalDue) AS TotalSpent
FROM Sales.SalesOrderHeader
GROUP BY CustomerID
ORDER BY TotalSpent DESC;
```

---

### Задание E
Найти подкатегории товаров, где средняя цена (`ListPrice`) больше 1000.

```sql
SELECT ProductSubcategoryID, AVG(ListPrice) AS AvgPrice
FROM Production.Product
WHERE ListPrice > 0
GROUP BY ProductSubcategoryID
HAVING AVG(ListPrice) > 1000;
```

---

### Задание F
Посчитать количество заказов по каждому году из `Sales.SalesOrderHeader`.

```sql
SELECT YEAR(OrderDate) AS OrderYear, COUNT(*) AS OrderCount
FROM Sales.SalesOrderHeader
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

---

## Часть 5. Моя мини-шпаргалка

| Что нужно | Синтаксис |
|-----------|-----------|
| Отсортировать по возрастанию | `ORDER BY Column ASC` |
| Отсортировать по убыванию | `ORDER BY Column DESC` |
| Отсортировать по двум полям | `ORDER BY Col1 ASC, Col2 DESC` |
| Взять N записей | `SELECT TOP N ... ORDER BY ...` |
| Посчитать строки | `COUNT(*)` |
| Сумма | `SUM(Column)` |
| Среднее | `AVG(Column)` |
| Минимум/максимум | `MIN(Column)`, `MAX(Column)` |
| Сгруппировать | `GROUP BY Column` |
| Фильтр для групп | `HAVING условие` |

---

## Порядок выполнения запроса (запомнил!)

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → TOP
```

Из этого следует:
- В `WHERE` нельзя использовать агрегатные функции (`COUNT`, `SUM`).
- В `HAVING` можно.
- `ORDER BY` работает с алиасами из `SELECT`.

---

*в процессе изучения MS SQL Server на базе AdventureWorks2022.*