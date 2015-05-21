## Overview

Ecto relies on a returning clause for its insert, update, and delete statements.  A returning clause in PostgreSQL looks like the following:
```
INSERT INTO distributors (did, dname) VALUES (DEFAULT, 'XYZ Widgets') RETURNING did;
```

The returning clause returns one or more values from each row that was inserted, updated, or deleted with the statement.  SQLite lacks such a clause, but because Ecto uses it often, we must find a way to implement it in Sqlite.Ecto.

## Approach One:  Last Insert Rowid

During my experimentation with Ecto, I only noticed one use of the returning clause -- to return the ID for a row.  SQLite provides a function for returning the last ID that was created due to an insert statement (`last_insert_rowid()` in SQL and `sqlite3_last_insert_rowid()` in the C library).  However, there are a number of drawbacks to this method of returning values:

* The function only returns ID for inserts.  Updates and deletes would still require a different method.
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

And inserts:
```
INSERT INTO users (username, email, password) VALUES ('jazzyb', 'jazzyb@example.com', 'passw0rd') RETURNING id, column_with_default_value;
```
to:
```
INSERT INTO users (username, email, password) VALUES ('jazzyb', 'jazzyb@example.com', 'passw0rd');
SELECT id, column_with_default_value FROM users WHERE id IN (SELECT last_insert_rowid());
```

Furthermore, we could encapsulate the above statements in transactions/savepoints to prevent changes from happening before we could return the correct values from the selects.  This might work, but it requires a good bit of thought on our part to determine the best way to select values for different kinds of queries.  Take the following update for example:
```
UPDATE table SET a = 1, b = 2 WHERE b = 3 RETURNING a, b, c;
```

What is the best way to rewrite it as we have done previously?  Well, even though the where clause tells us which rows will be changed, we have to be mindful of which columns are being updated by the call.  We can't execute the select statement after the call because there may have been other rows where `b = 2` before the update that don't apply to our returning clause.  If we execute the select statement before the update, then we have to anticipate what the new values in the returning clause will be.  It becomes:
```
SELECT 1, 2, c FROM table WHERE b = 3;
UPDATE table SET a = 1, b = 2 WHERE b = 3;
```

It seems possible to implement the returning clause this way, but working out the logic might not worth our time.  Fortunately, there is a better way.

## Approach Three (and Solution):  Triggers