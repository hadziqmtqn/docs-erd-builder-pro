---
sidebar_position: 3
slug: /core-features/import-sql
---
# Import SQL

**Import SQL** creates tables in the ERD from `CREATE TABLE` statements (*reverse engineering*). It is useful for visualizing an existing database.

## How to Import

1. Open an ERD diagram, then click **Import SQL** in the canvas toolbar.
2. In the **Import SQL (Reverse Engineering)** dialog, paste the SQL into **SQL Schema Editor**, or click **Upload .sql File**.
3. Click **Import SQL**. The button shows **Parsing...** while the SQL is processed.

The supported syntax is **PostgreSQL** and **MySQL**. End each statement with a semicolon (`;`).

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  title VARCHAR(200)
);
```

## What Is Read from the SQL

| SQL | Result in the ERD |
| :--- | :--- |
| `PRIMARY KEY`, `NOT NULL`, `DEFAULT`, and `UNIQUE` on one column | Column properties |
| `CREATE INDEX`, `CREATE UNIQUE INDEX`, `UNIQUE` on several columns, and `KEY` and `UNIQUE KEY` in MySQL | Table indexes |
| `CHECK` | Table constraints, visible in DBML and in the SQL export |
| `COMMENT ON` in PostgreSQL and `COMMENT` in MySQL | Table and column comments |
| `FOREIGN KEY` and `REFERENCES` | Relationships with their name, `ON DELETE`, and `ON UPDATE` |

`ALTER TABLE` is also read for tables created in the same SQL, so the output of `pg_dump`, `mysqldump`, and phpMyAdmin can be imported as it is. The data rows in it are skipped.

## How Results Are Merged

Import SQL **adds and updates**; it never deletes existing tables or columns.

- **Tables with the same name and different content**: a review step appears that shows every change to columns, defaults, `UNIQUE`, indexes, `CHECK`, comments, and foreign keys, along with **New Tables**. Click **Apply Changes** to apply them or **Cancel** to cancel.
- **Columns listed in the SQL** follow the SQL, including the `UNIQUE` mark. Columns, indexes, and `CHECK` constraints that exist only in the ERD stay as they are.
- **No differences**: the tables are added directly. If a table name is already taken, the new table is named `<name>_imported_N`. Importing the same SQL twice duplicates the tables.
- **Foreign keys** become relationships on the canvas.

When it finishes, the message *Success! N table(s) updated, M table(s) added.* appears. The import can be undone with **Undo**.

## Limits and Error Messages

These parts of the SQL are not imported:

- `FULLTEXT` and `SPATIAL` indexes, and indexes on an expression such as `lower(email)`.
- The `WHERE` condition, the prefix length, and index types other than `BTREE` and `HASH`. The index itself is imported without them, and a unique index with `WHERE` becomes a normal index.
- The name of a foreign key that uses several columns. Each column becomes one relationship.
- The precision of a time such as `DATETIME(3)`, and `ON UPDATE CURRENT_TIMESTAMP`.
- The time zone of `timestamp with time zone`, which is how `pg_dump` writes `timestamptz`. The column is read as `TIMESTAMP`.
- The `DEFAULT` of an array column such as `integer[]`, and `DEFAULT nextval(…)` of a `serial` column. The column itself is imported.

`DEFAULT` and `CHECK` are kept as written. When you export a PostgreSQL schema to MySQL or the other way round, first change values that only one database knows, such as `gen_random_uuid()`.

| Message | Meaning |
| :--- | :--- |
| *Invalid file format. Please upload a .sql file.* | Only `.sql` files are accepted. |
| *No valid CREATE TABLE statements found.* | The SQL contains no `CREATE TABLE`. SQL that contains only `ALTER TABLE` cannot be imported. |
| *Failed to parse SQL. Check your syntax.* | The syntax cannot be parsed. Check the dialect and semicolons, or import it in parts. |

The **Import SQL** button is not shown to users with read-only access.

## Alternatives

- To write a schema as text, use the [DBML Editor](./dbml-editor.md). SQL pasted into the DBML editor is not converted.
- In Desktop and CLI, [DB Client](./db-client.md) can read the schema directly from a database and import it into an ERD.
- In Desktop and CLI, the [Git Repository](./git-repository.md) panel reads the schema from Laravel migrations, `.dbml` files, or `.sql` files in the repository.
