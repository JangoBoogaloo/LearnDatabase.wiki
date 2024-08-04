# `ORDERED BY`
```SQL
SELECT column_name1, column_name2
FROM table_name
ORDER BY column_name ASC (or DESC);
```

# `WHERE`
```SQL
SELECT column_name1, column_name2
FROM table_name
WHERE column_name = value;
```

## `BETWEEN`
```SQL
SELECT column_name1, column_name2
FROM table_name
WHERE date BETWEEN '2010-01-01' AND '2010-12-31';
```

## `LIKE`
Find Science faculty (Sc....)
```SQL
SELECT column_name1, column_name2
FROM table_name
WHERE faculty LIKE 'Sc%';
```

## `IN`
```SQL
SELECT column_name1, column_name2
FROM table_name
WHERE country IN ('USA', 'CHINA', 'UK');
```

# `SELECT DISTINCT`
Showing student's countries without duplicate country value
```SQL
SELECT DISTINCT Country
FROM student_tbl;
```

## Distinct Combination
![image](https://github.com/user-attachments/assets/a039f641-29eb-4a8f-a60c-2ceb49566e35)
