## 🔑 What is a **Primary Key**?

- A **Primary Key** is a column (or a combination of columns) in a table that **uniquely identifies each row** in that table.
- It must contain **unique values** (no duplicates).
- It **cannot contain NULL values** (every row must have a value in the primary key column).
- In SQLite, a table can only have **one primary key**.

---

## 🧑‍🏫 Why is the **Primary Key** Important?

- **Uniqueness**: It ensures that no two rows are the same. For example, in a **students** table, the **student ID** might be a primary key because each student should have a unique ID.
  
- **Data Integrity**: It prevents **duplicate** rows and keeps the data consistent.
  
- **Faster Searches**: Since the primary key is **indexed** by default, searches using the primary key are faster.

---

## 🏫 How to Create a **Primary Key** in SQLite?

When creating a table, you can define one of the columns as the primary key. 

### 1. **Creating a Primary Key on a Single Column**

Let’s say you want to create a **students** table where the **id** column is the **Primary Key**:

### SQL Query:

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT,
    age INTEGER
);
```

- In this example, the `id` column is the **Primary Key**.
- The **INTEGER** type for the `id` column is important because in SQLite, when you define an `INTEGER PRIMARY KEY`, SQLite will automatically generate a unique value for it if you don’t provide one (auto-increment behavior).

### 2. **Creating a Primary Key on Multiple Columns (Composite Key)**

Sometimes, a single column is not enough to uniquely identify rows. In this case, you can use multiple columns together to create a **composite primary key**.

For example, in a table tracking student enrollment in courses, you might use **student_id** and **course_id** together to create a unique identifier for each row.

### SQL Query:

```sql
CREATE TABLE enrollment (
    student_id INTEGER,
    course_id INTEGER,
    PRIMARY KEY (student_id, course_id)
);
```

- Here, the combination of `student_id` and `course_id` uniquely identifies each row in the **enrollment** table.

---

## 🧑‍🏫 How Does the **Primary Key** Work in SQLite?

- **Automatic Indexing**: SQLite automatically creates an index for the **Primary Key** column. This index speeds up searches and lookups based on the **Primary Key**.
  
- **Auto-Increment**: If you define the primary key as an **INTEGER** (like `id INTEGER PRIMARY KEY`), SQLite will automatically generate a unique number for each row when you insert data, starting from 1 and increasing by 1 each time.
  
- **Uniqueness**: The primary key ensures that no two rows have the same value for that column (or combination of columns). You can’t have two students with the same **id** in the **students** table.

---

## 🏫 Example of Inserting Data with **Primary Key**

Let’s insert some data into the **students** table. Since the `id` column is a **Primary Key**, we don’t need to specify it when inserting data. SQLite will automatically assign a unique value to it.

### SQL Query:

```sql
-- Inserting data into the students table
INSERT INTO students (name, age) VALUES ('Alice', 12);
INSERT INTO students (name, age) VALUES ('Bob', 13);
INSERT INTO students (name, age) VALUES ('Carol', 12);
```

### What Happens:
- The **id** values are automatically assigned by SQLite and will be **1**, **2**, **3**, etc., for each new row.

---

## 🚀 How to Retrieve Data Using the **Primary Key**

You can easily retrieve data by specifying the **Primary Key** in a **SELECT** query.

### SQL Query:

```sql
-- Retrieve the student with id = 2
SELECT * FROM students WHERE id = 2;
```

### Output:

| id  | name  | age |
|-----|-------|-----|
| 2   | Bob   | 13  |

- Here, we are looking up the student whose **id** is **2**.

---

## 🧑‍🏫 **Primary Key Constraints**

When you define a primary key, SQLite ensures that:
1. **Uniqueness**: No two rows can have the same primary key value.
2. **Not Null**: The primary key column cannot have `NULL` values. Every row must have a valid primary key.

### Example of Invalid Insert:

If you try to insert two rows with the same **id**, SQLite will **reject** the second insert.

```sql
-- First insert
INSERT INTO students (name, age) VALUES ('Alice', 12);

-- Second insert with the same id, will cause an error
INSERT INTO students (id, name, age) VALUES (1, 'Bob', 13);
```

This will result in an error like:
```
UNIQUE constraint failed: students.id
```

---

## 🧑‍🏫 **Modifying Primary Keys**

Once a primary key is set in SQLite, you **cannot** change it. If you want to change the primary key, you’ll need to:

1. Create a new table with the desired primary key.
2. Copy the data from the old table to the new table.
3. Drop the old table and rename the new table.

---


## 💡 Key Takeaways

- A **Primary Key** uniquely identifies each row in a table.
- It **cannot** have duplicate values or `NULL` values.
- SQLite **automatically indexes** the primary key, making searches faster.
- You can have a **composite primary key** using more than one column.
- **Auto-increment** is a convenient feature for **INTEGER PRIMARY KEY** columns.
