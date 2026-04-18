# INSERT

## INSERT
```sql
INSERT INTO author
VALUES(10, 'John', 4.9);

-- Сначала создает таблицу затем вставляет в нее данные из другой таблицы
SELECT * 
INTO best_authors
FROM author
WHERE rating >= 4.5;


-- Вставляет данные в уже созданную таблицу из другой
INSERT INTO best_authors
SELECT * FROM author
WHERE rating < 4.5;
```
