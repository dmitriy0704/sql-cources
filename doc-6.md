# DDL(DATA DEFENITION LANGUAGE). Манипулирование данными


##  CREATE TABLE table_name

```sql
CREATE TABLE stubent
(
	student_id serial,
	first_name varchar,
	last_name varchar,
	birhtday date,
	phone varchar
);

CREATE TABLE cathedra
(
	cathedra_id serial,
	cathedra_name varchar,
	dean varchar
);
```

## ALTER TABLE table_name:	
```
-- ADD COLUMN column_name data_type
-- RENAME TO new_table_name
-- RENAME old_column_name TO new_column_name
-- ALTER COLUMN column_name SET DATA TYPE new_data_type

ALTER TABLE student
ADD COLUMN middle_name varchar;

ALTER TABLE student
ADD COLUMN rating float;

ALTER TABLE student
ADD COLUMN enrolled date;

ALTER TABLE student
DROP COLUMN middle_name;

ALTER TABLE cathedra
RENAME TO chair;

ALTER TABLE chair
RENAME cathedra_id TO chair_id;

ALTER TABLE chair
RENAME cathedra_name TO chair_name;

ALTER TABLE student
ALTER COLUMN first_name SET DATA TYPE varchar(64);

ALTER TABLE student
ALTER COLUMN last_name SET DATA TYPE varchar(64);

ALTER TABLE student
ALTER COLUMN phone SET DATA TYPE varchar(64);
```


## TRUNCATE, DROP

```sql
-- DROP TABLE - удаление таблицы
-- TRUNCATE TABLE - удаление данных из таблицы
-- DROP COLUMN - удаление колонки

CREATE TABLE faculty
(
	faculty_id serial,
	faculty_name varchar
);

INSERT INTO faculty (faculty_name)
VALUES 
('faculty 1'),
('faculty 2'),
('faculty 3');

SELECT * FROM faculty;
TRUNCATE TABLE faculty; -- после удаления данных, новые вставленые данные начнутся с последнего id
TRUNCATE TABLE faculty RESTART IDENTITY; -- обнуляет счетчик id 

DROP TABLE faculty;
```
