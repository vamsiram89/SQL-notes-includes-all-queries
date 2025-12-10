# SQL-notes-includes-all-queries

--1. what is sql?
--    structured query language is a programming language used to communicate with database.
-- 2.what are all function we can do in SQL?
--    CRUD operations
-- 3.what is RDBMS?
--    Relational database management system where we can store the data in organized format rows and columns
-- 4.what is Database?
--     The place where we can store our data is known as database
-- Data:- 
       Data is a collection of discrete or continous values 
-- when coommunicate with database we use many or different database languages

-- DDL:-
        -- Data defination language -- CREATE,ALTER, DROP, TRUNCATE
-- DML:-
        -- Data manipulation language -- INSERT, UPDATE, DELETE
-- DQL:-
        -- Data query langauge -- SELECT
-- DCL:-
        -- Data control language -- GRANT, REVOKE
-- TCL:-
        -- Transaction control language -- commit, savepoint and ROLLBACK

1.Database - level commands:

| Command                                     | One-line definition                      |
| ------------------------------------------- | ---------------------------------------- |
| `SHOW DATABASES;`                            --> Lists all databases in the MySQL server.  |
| `CREATE DATABASE dbname;`                    -->  Creates a new database.                  |
| `DROP DATABASE dbname;`                      -->  Deletes an entire database.              |
| `USE dbname;`                                -->  Selects a database to work with.         |
| `ALTER DATABASE dbname CHARACTER SET utf8;`  -->  Changes database settings like charset.  |

2. Table Creation & Structure Commands:
     
| Command                                               | One-line definition                           |
| ----------------------------------------------------- | --------------------------------------------- |
| `SHOW TABLES;`                                        --> Lists all tables in the current database.     |
| `CREATE TABLE table_name (...);`                      --> Creates a new table.                          |
| `DESCRIBE table_name;`                                --> Shows table structure (columns + data types). |
| `DROP TABLE table_name;`                              --> Deletes a table completely.                   |
| `TRUNCATE TABLE table_name;`                          --> Removes all data but keeps structure.         |
| `ALTER TABLE table_name ADD column_name datatype;`    --> Adds a new column.                            |
| `ALTER TABLE table_name DROP COLUMN column_name;`     --> Deletes a column.                             |
| `ALTER TABLE table_name MODIFY column_name datatype;` --> Changes column datatype.                      |
| `ALTER TABLE table_name RENAME TO new_name;`          --> Renames a table.                              |

3. Data Manipulation (CRUD) Commands:

   
🔹 INSERT:-

| Command                                        | Meaning                             |
| ---------------------------------------------- --> ----------------------------------- |
| `INSERT INTO table VALUES(...);`               --> Inserts a full row of data.         |
| `INSERT INTO table (col1, col2) VALUES (...);` --> Inserts data into selected columns. |


🔹 UPDATE:-

| Command                                       | Meaning                     |
| --------------------------------------------- | --------------------------- |
| `UPDATE table SET col=value WHERE condition;` --> Modifies existing row data. |

🔹 DELETE:-

| Command                              | Meaning                |
| ------------------------------------ | ---------------------- |
| `DELETE FROM table WHERE condition;` --> Deletes specific rows. |

SELECT (Read Data):-

| Command                              | Meaning                          |
| ------------------------------------ | -------------------------------- |
| `SELECT * FROM table;`               --> Retrieves all data from a table. |
| `SELECT col1, col2 FROM table;`      --> Retrieves selected columns.      |
| `SELECT DISTINCT column FROM table;` --> Removes duplicates from results. |


4. Filtering & Sorting Commands:-

| Command                     | Definition                         |
| --------------------------- | ---------------------------------- |
| `WHERE`                     --> Filters rows based on condition.   |
| `ORDER BY col ASC/ DESC;`   --> Sorts data (ascending/descending). |
| `LIMIT n;`                  --> Restricts number of rows returned. |
| `BETWEEN value1 AND value2` --> Filters within a range.            |
| `IN (v1, v2, v3)`           --> Filters using multiple values.     |
| `LIKE 'pattern'`            --> Pattern matching using wildcards.  |
| `%`                         --> Matches any characters.            |
| `_`                         --> Matches a single character.        |


5. Aggregate Functions (Used with GROUP BY)

| Function        | One-line definition      |
| --------------- | ------------------------ |
| `COUNT(column)` --> Counts number of rows.   |
| `SUM(column)`   --> Adds all numeric values. |
| `AVG(column)`   --> Returns average.         |
| `MAX(column)`   --> Returns highest value.   |
| `MIN(column)`   --> Returns lowest value.    |

6. Grouping Commands:-

| Command             | Meaning                                |
| ------------------- | -------------------------------------- |
| `GROUP BY column;`  --> Groups rows with same values.          |
| `HAVING condition;` --> Filters groups (works after GROUP BY). |

7. Joins:-

| Join Type    | One-line definition                                                     |
| ------------ | ----------------------------------------------------------------------- |
| `INNER JOIN` --> Returns matching records from both tables.                              |
| `LEFT JOIN`  --> Returns all from left table + matched from right.                       |
| `RIGHT JOIN` --> Returns all from right table + matched from left.                       |
| `FULL JOIN`* --> Returns all matching + non-matching (not directly in MySQL, use UNION). |
| `CROSS JOIN` --> Cartesian product (every row of A × every row of B).                    |

8. Constraints:-

| Constraint          | One-line definition                        |
| ------------------- | ------------------------------------------ |
| `PRIMARY KEY`       --> Unique + not null identifier for each row. |
| `FOREIGN KEY`       --> Links one table to another.                |
| `UNIQUE`            --> Column must contain unique values.         |
| `NOT NULL`          --> Column cannot have NULL.                   |
| `DEFAULT value`     --> Sets a default value.                      |
| `CHECK (condition)` --> Validates data based on a rule.            |

9. String Functions:-

| Function                        | Purpose                        |
| ------------------------------- | ------------------------------ |
| `CONCAT(a, b)`                  --> Joins strings.                 |
| `LENGTH(str)`                   --> Returns number of characters.  |
| `LOWER(str)`                    --> Converts to lowercase.         |
| `UPPER(str)`                    --> Converts to uppercase.         |
| `SUBSTRING(str, start, length)` --> Extracts part of a string.     |
| `REPLACE(str, from, to)`        --> Replaces text inside a string. |

10. Date & Time Functions:-

| Function                     | Meaning                 |
| ---------------------------- | ----------------------- |
| `NOW()`                      --> Current date and time.  |
| `CURDATE()`                  --> Today's date.           |
| `CURTIME()`                  --> Current time.           |
| `DATEDIFF(date1, date2)`     --> Difference in days.     |
| `DATE_ADD(date, INTERVAL x)` --> Adds days/months/years. |
| `DATE_FORMAT(date, format)`  --> Formats a date.         |

11. Index Commands:-

| Command                           | Meaning                          |
| --------------------------------- | -------------------------------- |
| `CREATE INDEX idx ON table(col);` --> Creates index for faster search. |
| `DROP INDEX idx ON table;`        --> Removes an index.                |

12. Views:-
    
| Command                             | Meaning                               |
| ----------------------------------- | ------------------------------------- |
| `CREATE VIEW viewname AS SELECT...` --> Creates a virtual table using SELECT. |
| `DROP VIEW viewname;`               --> Deletes the view.                     |

13. User & Privilege Commands:-

| Command                                    | Meaning                     |
| ------------------------------------------ | --------------------------- |
| `CREATE USER 'name' IDENTIFIED BY 'pass';` --> Creates a new MySQL user.   |
| `GRANT SELECT ON db.table TO 'user';`      --> Gives permission to a user. |
| `REVOKE SELECT ON db.table FROM 'user';`   --> Removes permission.         |
| `SHOW GRANTS FOR 'user';`                  --> Shows user privileges.      |

14. Transaction Commands:-

| Command              | Meaning                   |
| -------------------- | ------------------------- |
| `START TRANSACTION;` --> Begins a transaction.     |
| `COMMIT;`            --> Saves all changes.        |
| `ROLLBACK;`          --> Undo uncommitted changes. |

15. Backup & Restore:-
    
| Command                                    | Meaning          |
| ------------------------------------------ | ---------------- |
| `mysqldump -u user -p dbname > backup.sql` --> Creates backup.  |
| `mysql -u user -p dbname < backup.sql`     --> Restores backup. |




















