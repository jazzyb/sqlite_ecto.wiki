## Introduction

SQLite isn't the best choice of a database for a production application.  However, SQLite can make a great stub database for unit testing.  This short article will explain how to setup the Blog application from the [Basic Sqlite.Ecto Tutorial](https://github.com/jazzyb/sqlite_ecto/wiki/Basic-Sqlite.Ecto-Tutorial) with a test SQLite database and production PostgreSQL database.

**NOTE:**  Although it is not required to read the basic tutorial first, this article will assume some familiarity with the general layout of that source code.