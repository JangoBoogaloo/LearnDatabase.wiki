## `SELECT`

```SQL
SELECT column_name1, column_name2 FROM table_name
```

```SQL
SELECT * FROM table_name
```

## `INSERT INTO SELECT`
Query certain column from a source table and paste result to a column in a target table

```SQL
INSERT INTO target_table_name (target_column_name)
SELECT source_column_name
FROM source_table_name;
```