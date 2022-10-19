# Comandos básicos em sql
## Create Database
Syntax:

`CREATE DATABASE databasename;`

Exemplo:

`CREATE DATABASE testDB;`

## Create table

Syntax:

`CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype,
   ....
);`

Exemplo:

`CREATE TABLE Persons (
    PersonID int,
    LastName varchar(255),
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);`

## Drop Database
Syntax:

`DROP DATABASE databasename;`

Exemplo:

`DROP DATABASE testDB;`

## Drop Table
Syntax:

`DROP TABLE table_name;`

Exemplo:

`DROP TABLE Shippers;`

## Select
Syntax:

`SELECT column1, column2, ...
FROM table_name;`

Exemplo:

`SELECT * FROM table_name;`

## Select Order By
Syntax:

`SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;`

Exemplo:

`SELECT * FROM Customers
ORDER BY Country;`

## Insert
Syntax:

`INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);`

Exemplo:

`INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');`