## One to One

## One to Many

Customer - One
* `customer_id`

Order - Many
* foreign key `customer_id`


## Many to Many

## Foreign Key

Table 1 foreign key -> Table 2 primary key

Table 1 child table, Table parent table

Customer - One - Parent
* `customer_id`

Order - Many - Child
* foreign key `customer_id`

* When parent exist, child may not exist
* When child exist, parent must exist

## Example
![image](https://github.com/user-attachments/assets/34b7db78-1446-480c-a03d-0ec8188e8eaf)

## Entities - Object with related attributes
