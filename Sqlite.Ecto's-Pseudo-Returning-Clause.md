## Overview

Ecto relies on a returning clause for its insert, update, and delete statements.  A returning clause in PostgreSQL looks like the following:
```
INSERT INTO distributors (did, dname) VALUES (DEFAULT, 'XYZ Widgets') RETURNING did;
```

The returning clause returns one or more values from each row that was inserted, updated, or deleted with the statement.  SQLite lacks such a clause, but because Ecto uses it often, we must find a way to implement it in Sqlite.Ecto.

## Approach One:  Last Insert Rowid

During my experimentation with Ecto, I only noticed one use of the returning clause -- to return the ID for a row.  SQLite provides a function for returning the last ID that was created due to an insert statement (`last_insert_rowid()` in SQL and `sqlite3_last_insert_rowid()` in the C library).  However, there are a number of drawbacks to this method of returning values:

* The function only returns ID for inserts.  Updates and deletes would still require another implementation.
* The function requires another select statement to return the ID of the inserted row.  If another row is inserted before the select statement to return the last ID, then the value might be wrong.
* Ecto *may* only use the returning statement for getting IDs from rows **today**, but I don't want my Sqlite.Ecto adapter to rely on an undocumented "feature" of Ecto that may change in the future.

None of these reasons preclude me from utilizing the `last_insert_rowid()` function, but another method will need to be used as well.

## Approach Two:  Issue Secondary Select Statements

Since we know the rows we are updating and deleting (and we can get the rowid of new rows we are inserting), we can issue a select statement before or after statements.

Deletes might look something like this:
```
DELETE FROM table WHERE id = 3 RETURNING value;
```
which could be converted to:
```
SELECT value FROM table WHERE id = 3;
DELETE FROM table WHERE id = 3;
```

Updates:
```
UPDATE users SET password = 'CHANGE_ME' WHERE password = '' RETURNING id, username;
```
to:
```
SELECT id, username FROM users WHERE password = '';
UPDATE users SET password = 'CHANGE_ME' WHERE password = '';
```

Inserts:
```
INSERT INTO users (username, email, password) VALUES ('jazzyb', 'jazzyb@example.com', 'passw0rd') RETURNING id, column_with_default_value;
```
to:
```
INSERT INTO users (username, email, password) VALUES ('jazzyb', 'jazzyb@example.com', 'passw0rd');
SELECT id, column_with_default_value FROM users WHERE id IN (SELECT last_insert_rowid());
```

This might work, but it requires a good bit of thought on our part to determine the best way to select values for different kinds of queries.  Take the following update for example:
```
```