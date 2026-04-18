# Введение в SQL

## Категории запросов:

- DDL(Data defenition language): CREATE, ALTER, DROP
- DML(Data Manipulation Language): SELECT, INSERT, UPDATE, DELETE
- TCL(Transactional Control Language): COMMIT, ROLLBACK, SAVEPOINT
- DCL(Data Control Language): GRANT, REVOKE, DENY

## Типы данных

1. Целые:
  - smalint - 2 bytes (2^16)
  - integer - 4 bytes (2^32)
  - bigint - 8 bytes (2^64
  - serial - целое число с инкриментом
2. Вещественные:
  - decimal/numeric - variable
  - real/float4 - 4 (6 знаков после запятой)
  - double precision/float8 - 8 (15 знаков после запятой)
3. Текстовые
  - char
  - varchar
  - text
4. Логические: boolean
5. Типы даты и времени:
  - date
  - time
  - timestamp
  - interval
  - timestampz
