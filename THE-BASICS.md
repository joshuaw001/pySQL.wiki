# pysql tutorial:

This tutorial covers:
* commands
* data types
* keywords
* an example of this tutorial

*** 

## commands

There are quite a few commands in pysql. 

But let’s look at the basic ones :)

* SELECT     : selects data from chosen database.

* CHANGE     : changes data from an INSERT statement.

* CREATE     : makes a database, table, or procedure.

* INSERT     : imports data, tables, databases, or even other \*.pysql files.

* BEGIN FILE : initiates the current file.

* END FILE   : terminates the current file.

* KILL       : deletes data, tables, databases, and other files besides the current file.
<jkl>
***

## data types

The data types are:

* MATRIX= An ENUM for INT, DEC, FLOAT, BIN, OCT, and HEX only
* ENUM  = A custom data type with a set of values †
* INT   = An integer
* TEXT  = A set of CHAR values
* CHAR  = A single ascii character
* CODE  = A piece of pysql code
* FLOAT = A decimal number
* MULTI = A multiline TEXT value
* BIN   = A piece of binary code
* OCT   = A piece of octal code
* HEX   = A piece of hexidecimal code
* DEC   = A normal number, same as INT or FLOAT

† an ENUM type can have up to 64 values, those values can be anything except another ENUM.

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