# Подзапросы

## SELECT

```sql
SELECT company_name
FROM suppliers
WHERE country IN("Argentina", "Spain", "Switzerland");

SELECT DISTINCT country
FROM customers;

-- Итоговый запрос
SELECT company_name
FROM suppliers
WHERE country IN(SELECT DISTINCT country FROM customers);
```

## WHERE EXISTS

```sql
SELECT company_name, contact_name
FROM customers
WHERE EXISTS ( -- Возращает строку,
SELECT customer_id FROM orders -- если выполняется условие
				WHERE customer_id = customers.customer_id
				AND freight BETWEEN 50 AND 100);
```
 
## ANY, ALL

```sql
SELECT DISTINCT company_name
FROM customers
WHERE customer_id = ANY( -- соответсвует любой записи
	SELECT customer_id
	FROM orders
	JOIN order_details USING(order_id)
	WHERE quantity > 40
	);
	
	
SELECT product_name, quantity
FROM products
JOIN order_details USING(product_id)
WHERE quantity > ALL(SELECT AVG(quantity)
						FROM order_details
						GROUP BY product_id);	
```
