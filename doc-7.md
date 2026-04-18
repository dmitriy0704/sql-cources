# Ограничения

## PRIMARY KEY

```sql

CREATE TABLE chair
(
	chair_id serial PRIMARY KEY,
	chair_name varchar,
	decan varchar
);

INSERT INTO  chair (chair_name, decan)
VALUES 
('name2', 'decan2');

SELECT * FROM chair;
DROP TABLE chair;

```

## UNIQUE

```sql

CREATE TABLE chair
(
	chair_id serial UNIQUE NOT NULL,
	chair_name varchar,
	decan varchar
);


```

## Управление ограничениями:

```sql

SELECT constraint_name
FROM information_schema.key_column_usage
WHERE table_name = 'chair' 
		AND table_schema = 'public'
		AND column_name = 'chair_id';

ALTER TABLE chair
DROP CONSTRAINT chair_chair_id_key;

ALTER TABLE chair
ADD PRIMARY KEY(chair_id);

```

## FOREIGN KEY

```sql

CREATE TABLE publisher
(
	publisher_id int,
	publisher_name varchar(128) NOT NULL,
	address text,
	CONSTRAINT PK_publisher_publisher_id PRIMARY KEY(publisher_id)
);

CREATE TABLE book
(
	book_id int,
	title text NOT NULL,
	isbn varchar(32) NOt NULL,
	publisher_id int,
	CONSTRAINT PK_book_book_id PRIMARY KEY(book_id),
	CONSTRAINT FK_book_publisher FOREIGN KEY(publisher_id) REFERENCES publisher(publisher_id)
);


ALTER TABLE book
DROP CONSTRAINT FK_book_publisher;

ALTER TABLE book
ADD CONSTRAINT FK_books_publisher FOREIGN KEY(publisher_id) REFERENCES publisher(publisher_id);

```

## Check

```sql

CREATE TABLE book
(
	book_id int,
	title text NOT NULL,
	isbn varchar(32) NOT NULL,
	publisher_id int,
	CONSTRAINT PK_book_book_id PRIMARY KEY(book_id ) 
);

ALTER TABLE book
ADD COLUMN price decimal CONSTRAINT CHK_book_price CHECK(price >= 0);

INSERT INTO book
VALUES
(1, 'title', 'isbn', 1, 1.5);

```

## DEFAULT

```sql

CREATE TABLE customer
(
	customer_id serial,
	full_name text,
	status char DEFAULT 'r',
	CONSTRAINT PK_customer_customer_id PRIMARY KEY(customer_id),
	CONSTRAINT CHK_customer_status CHECK(status = 'r' OR status = 'p')
);

INSERT INTO customer (full_name)
VALUES
('name');

SELECT * FROM customer;

-- Удалить ограничение:
ALTER TABLE customer
ALTER COLUMN status DROP DEFAULT;

-- Добавить ограничение:
ALTER TABLE customer
ALTER COLUMN status SET DEFAULT 'r'; 
```
