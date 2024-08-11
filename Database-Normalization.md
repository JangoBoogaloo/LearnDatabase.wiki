
![image](https://github.com/user-attachments/assets/bbc56660-0010-43af-a059-b34cab42e1c8)

## Insert Anomaly
Insertion of one record leads to the insertion of several more required data sets

### Example
* Create a new course enrollment with a new student.
* This require create a new student record in student table

## Update Anomaly
Update of one record column leads to further update of other columns

## Deletion Anomaly
remove one record cause deletion of other data

## Normalization Example - Split to tables
![image](https://github.com/user-attachments/assets/81021fef-f091-48ec-91f5-0a9639f1b936)

# Normalization

![image](https://github.com/user-attachments/assets/12398fdc-dee0-46e6-8c82-c437e9d4a802)


## First Normal Form (1NF)
`You can only have one single instance value of the column attribute in any table cell`

## Second Normal Form (2NF)
* `Avoid partial dependency relationships between data`
* Partial dependency refers to tables with a composite primary key. 
* Namely, a key that consists of a combination of two or more columns, where a non-key attribute value depends only on one part of the composite key. 

## Second Normal Form (2NF)

