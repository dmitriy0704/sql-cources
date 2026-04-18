# Запросы объединения


/* Дано: две таблицы. В левой перечислены просто данные, в правой fk на primary 
key id из левой. 
*/

## INNER JOIN: 
В выборку попадут только записи соответствующие этим id 

```sql
SELECT product_name, suppliers.company_name,  units_in_stock
FROM products
INNER JOIN suppliers ON products.supplier_id = suppliers.supplier_id
ORDER BY units_in_stock DESC
```

##  LEFT JOIN, RIGHT JOIN: 

При LEFT JOIN в выборку пападут все строки из левой таблицы в соответствие им данные из правой,
но тем данным из левой таблицы, которым нет данных из правой - противопоставится null.
Слева ставится таблица, из которой нужно вывести все данные.
L R
L R
L null

При RIGHT JOIN выводятся строки, которым есть соответсвия в левой таблице. Как если бы 
переставить таблицы местами и выполнить LEFT JOIN.

```sql


```

## FULL JOIN: 

выводятся строки из левой таблицы и из правой. 
LEFT JOIN + RIGHT JOIN. Если нет соответствия - тсавится null.

```sql


```

## CROSS JOIN: 

каждой записи в левой таблице сопоставляется запись из правой таблицы

/* SELF JOIN: */

```sql


```

## USING:

```sql
SELECT contact_name, company_name, first_name, last_name, phone, title,
order_date, product_name, ship_country, products.unit_price, quantity, discount
FROM orders
JOIN order_details USING(order_id) -- ON orders.order_id = order_details.order_id
JOIN products USING(product_id) -- ON order_details.product_id = products.product_id
JOIN customers USING(customer_id) -- ON orders.customer_id = customers.customer_id
JOIN employees USING(employee_id) -- ON orders.employee_id = employees.employee_id
WHERE ship_country = 'USA';
```

## NATURAL:

```sql
SELECT order_id, first_name, last_name, title
FROM orders
NATURAL JOIN employees
```
