# pysql tutorial:

This tutorial covers:
* commands
* data types
* keywords

*** 

## commands

There are quite a few commands in pysql. 

But let’s look at the basic ones :)

⚙️  SELECT     : selects data from chosen database.

* CHANGE     : changes data from an INSERT statement.

* CREATE     : makes a database, table, or procedure.

* INSERT     : imports data, tables, databases, or even other \*.pysql files.

* BEGIN FILE : initiates the current file.

* END FILE   : terminates the current file.


***

## data types

The data types are:

* ENUM = A custom data type with a set of values
* INT  = Integers
* TEXT = A set of CHAR values
* CHAR = A ascii character
* CODE
* FLOAT
* MULTI
* BIN
* OCT
* HEX
* DEC

***

An example file (that contains all of the above):
**example.pysql**
```
BEGIN FILE `example.pysql` AS `ex`;

CREATE ENUM `GENDER` (
MALE,
FEMALE,
OTHER
);

CREATE TABLE `census` INDEXES (id INT, first TEXT, last TEXT, gender GENDERS);

INSERT FROM `census` WITH INDEXES BEING (1, `Mary`, `johann`,FEMALE);

CHANGE NAME `census` TO `population`;

END FILE `ex`;
```

***