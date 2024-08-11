
![image](https://github.com/user-attachments/assets/bbc56660-0010-43af-a059-b34cab42e1c8)

## Insert Anomaly <=> 2NF?
Insertion of one record leads to the insertion of several more required data sets

### Example
* Create a new course enrollment with a new student.
* This require create a new student record in student table

## Update Anomaly <=> 1NF, 3NF
Update of one record column leads to further update of other columns

## Deletion Anomaly <=> 2NF
remove one record cause deletion of other data

## Normalization Example - Split to tables
![image](https://github.com/user-attachments/assets/81021fef-f091-48ec-91f5-0a9639f1b936)

# Normalization

![image](https://github.com/user-attachments/assets/12398fdc-dee0-46e6-8c82-c437e9d4a802)


## First Normal Form (1NF) - `Duplicate`
`You can only have one single instance value of the column attribute in any table cell`

### Result
![image](https://github.com/user-attachments/assets/18557692-8f11-48c4-b215-24408dcd2063)
![image](https://github.com/user-attachments/assets/cde69f41-e821-4216-ada7-e94bce0786db)

## Second Normal Form (2NF) - `Composite Key - Partial Dependency`
`Avoid partial dependency relationships between data`
* Partial dependency refers to tables with a composite primary key. 
* Namely, a key that consists of a combination of two or more columns, where a non-key attribute value depends only on one part of the composite key. 
![image](https://github.com/user-attachments/assets/f0676ca2-80b4-48db-97c2-9cddb6d5e6e3)
### Result
![image](https://github.com/user-attachments/assets/b70a0792-1569-43fc-ac2f-4712cd9a1431)
![image](https://github.com/user-attachments/assets/1b6af2f1-a7d1-4979-80b1-8ccfdcd77044)

## Third Normal Form (3NF)
`No Transitive Dependency`
* Any non-key attribute in the table may not be functionally dependent on another non-key attribute in the same table
![image](https://github.com/user-attachments/assets/9a698f27-ac43-4e3d-9973-8116a69e05eb)
**`Council` relates to `Postcode`**

### Result
![image](https://github.com/user-attachments/assets/2aa14ad3-6a52-4ddf-a48b-501a1aff0ba5)
![image](https://github.com/user-attachments/assets/78afe5c7-c286-4801-96ce-e6f954552488)
