# Definition
A form of electronic storage in which data is organized systematically

Structure Types
* Object Oriented
* Graph
* Document (e.g. JSON)

## Relational Database
* store structured data in tabular(表格) form

### Primary Key Field
Unique value to distinguish records in a database table

### Foreign Key Field
Field in one table that connects to the primary key field in the original table

## NoSQL Database
* Flexible structure for storing & scaling data

### NoSQL Types
* Document Database (JSON)
* Key-value Database
* Graph database

## Table
Table = `Entity` = `Object`

### Column = `Field` = `Attribute`

Every column have a data type

### Row = `Record`

### Primary Key
A table can use multiple key combine as a primary key
```SQL
CREATE TABLE userdata (
  userid INT,
  userdataid INT,
  info char(200),
  primary key (userid, userdataid)
);
```

### Integrity constraints 完整性约束
1. Key constraints

2. Domain constraints

3. Referential integrity constraints
