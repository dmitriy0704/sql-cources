# Запросы создания

## Создание БД

```sql
CREATE DATABASE testdb;
```

## Создание таблицы:

```sql
CREATE TABLE publisher
(
	publisher_id integer PRIMARY KEY,
	org_name varchar(128) NOT NULL,
	address text NOT NULL
)
```

## Удаление таблицы:

```sql
DROP TABLE publisher;
```

## Модификация таблицы:

```sql
-- Добавление столбца в таблицу:

ALTER TABLE book
ADD COLUMN fk_publisher_id;

ALTER TABLE book
ADD CONSTRAINT fk_book_publisher
FOREIGN KEY(fk_publisher_id) REFERENCES publisher(publisher_id)
```

## Связи таблиц: один ко многим/один к одному:

```sql
-- Одно издательство может издавать много книг. В таблице Книги ссылка на Издательство

CREATE TABLE publisher
(
  ...
)

CREATE TABLE book
(
	book_id integer PRIMARY KEY,
	title text NOT NULL,
	isbn varchar(32) NOT NULL,
	fk_publisher_id integer REFERENCES publisher(publisher_id) NOT NULL
)
```

## Связи таблиц многие ко многим:

```sql
-- 

DROP TABLE IF EXISTS book;

CREATE TABLE book
(
	book_id int PRIMARY KEY,
	title text NOT NULL,
	isbn text NOT NULL
);

CREATE TABLE author
(
	author_id int PRIMARY KEY,
	full_name text NOT NULL,
	rating real
);

CREATE TABLE book_author
(
	book_id int REFERENCES book(book_id),
	author_id int REFERENCES author(author_id),
	CONSTRAINT book_author_pkey PRIMARY KEY (book_id, author_id)
);

INSERT INTO book 
VALUES
(1, 'Kotlin in actions', '01234'),
(2, 'Java from EPAM', '56789'),
(3, 'Spring Boot for Kotlin', '13579');

INSERT INTO author
VALUES 
(1, 'Alice', 4.5),
(2, 'Bob', 4.7),
(3, 'John', 4.9);

INSERT INTO book_author
VALUES
(1,3),
(2,2),
(3,1);
```
