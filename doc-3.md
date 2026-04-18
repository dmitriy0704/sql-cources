# Запросы выборки

## Полная выборка:

```sql
SELECT * FROM table_name;
```

_BETWEEN_

```sql
SELECT *
FROM orders
WHERE freight >= 20 AND freight <= 40

SELECT *
FROM orders
WHERE freight BETWEEN 20 AND 40
```

_IN_
```sql
SELECT *
FROM customers
WHERE country = 'Mexico' OR country='Germany';

SELECT *
FROM customers
WHERE country IN('MExico', 'Germany');

SELECT *
FROM customers
WHERE country NOT IN('MExico', 'Germany');
```

_ORDER BY_

```sql
SELECT * 
FROM customers
ORDER BY country ASC

SELECT * 
FROM customers
ORDER BY country DESC
```

_MIN, MAX, AVG_

```sql

SELECT MIN(order_date)
FROM orders
WHERE ship_city = 'London';

SELECT MAX(order_date)
FROM orders
WHERE ship_city = 'London';

SELECT AVG(unit_price)
FROM products
WHERE discontinued <> 1;

SELECT SUM(units_in_stock)
FROM products
WHERE discontinued <> 1;
```

_LIKE_

```sql
-- % - 0,1 и более символов
-- _ - ровно один любой символ

SELECT last_name, first_name
FROM employees
WHERE first_name LIKE '%n';
```

_LIMIT_

```sql
SELECT product_name, unit_price
FROM products
LIMIT 10;
```

_NULL_

```sql
SELECT ship_city, ship_region, ship_country
FROM orders
WHERE ship_region IS NULL;
```

_GROUP BY_

```sql
SELECT ship_country, COUNT(*)
FROM orders
WHERE freight > 50
GROUP BY ship_country
ORDER BY COUNT(*) DESC;
```

_HAVING_

```sql
SELECT category_id as cid, SUM(unit_price * units_in_stock) as s
FROM products
WHERE discontinued <> 1
GROUP BY category_id
HAVING SUM(unit_price * units_in_stock) > 5000
ORDER BY SUM(unit_price * units_in_stock)
```


_UNION, INTERSECT, EXCEPT_

```sql
SELECT country
FROM customers
UNION -- объединяет результаты двух селектов и убирает дубликаты
SELECT country
FROM employees;

SELECT country
FROM customers
UNION  ALL -- объединяет результаты двух селектов с дубликатами
SELECT country
FROM employees;

SELECT country
FROM customers
INTERSECT -- пересечение - только те страны, из которых customers и suppliers(есть в обоих таблицах )
SELECT country
FROM suppliers;

SELECT country
FROM customers
EXCEPT -- исключение - только те страны из которых customers но не suppliers, 
		-- в таблице customers есть страны, которых нет в suppiers;
SELECT country
FROM suppliers;

SELECT country
FROM customers
ORDER BY country;

SELECT country
FROM suppliers ORDER BY country;
```
