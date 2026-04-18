# UPDATE, DELETE, RETURNING

```sql
-- UPDATE, DELETE:

SELECT * FROM author;

-- Обновляет данные по условию:
UPDATE author
SET full_name = 'Elias', rating = 5
WHERE author_id = 1;

-- Удаляет данные по условию:
DELETE FROM author 
WHERE rating < 4.5;
 
-- Удаляет все данные:  
DELETE FROM author;

DROP TABLE books;

CREATE TABLE book
(
	book_id serial,
	title text NOT NULL,
	isbn varchar(32) NOT NULL,
	publisher_id integer NOT NULL,
	CONSTRAINT PK_book_book_id PRIMARY KEY(book_id)
);

-- Вставляет и возвращает данные
INSERT INTO book (title, isbn, publisher_id)
VALUES ('title', 'isbn', 3)
RETURNING book_id, title;
```
