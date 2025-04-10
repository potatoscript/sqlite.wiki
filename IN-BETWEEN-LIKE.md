## 🧑‍🏫 1. **IN** Operator

The **IN** operator allows you to filter rows that match a list of values. It’s like saying, "Give me all the records where this value is **one of these options**." 🎯

---

### Example Scenario: Find students who scored in either **Math** or **Science**

Let’s say you have the following tables:

#### `students` table

| id  | name  |
|-----|-------|
| 1   | Alice |
| 2   | Bob   |
| 3   | Carol |

#### `scores` table

| student_id | subject | score |
|------------|---------|-------|
| 1          | Math    | 90    |
| 2          | Math    | 85    |
| 3          | Science | 92    |
| 1          | Science | 95    |
| 2          | History | 88    |
| 3          | Math    | 91    |

If you want to find all students who scored in **Math** or **Science**, you can use the **IN** operator!

### SQL Query:

```sql
SELECT name
FROM students
WHERE id IN (
  SELECT student_id
  FROM scores
  WHERE subject IN ('Math', 'Science')
);
```

#### 🔽 Result:

| name  |
|-------|
| Alice |
| Bob   |
| Carol |

- **Explanation**: The **subquery** selects the students who have **Math** or **Science** in their subjects. The main query then selects those students' names.

---

## 🧑‍🏫 2. **BETWEEN** Operator

The **BETWEEN** operator is used to filter results within a certain **range**. You can use it for numbers, dates, or text (like alphabetical ranges). It's like saying, "Show me everything between these two points!" ⏳📊

---

### Example Scenario: Find students who scored **between 85 and 90** in **Math**

We’ll use the same tables, but this time, we’ll focus on the **score** range.

### SQL Query:

```sql
SELECT name
FROM students
WHERE id IN (
  SELECT student_id
  FROM scores
  WHERE subject = 'Math'
  AND score BETWEEN 85 AND 90
);
```

#### 🔽 Result:

| name  |
|-------|
| Alice |
| Bob   |

- **Explanation**: The **BETWEEN** operator checks if the **score** is between 85 and 90 (inclusive). So, we get **Alice** and **Bob** because their Math scores fall within that range.

---

## 🧑‍🏫 3. **LIKE** Operator

The **LIKE** operator is used to search for a **pattern** in a column. It’s especially helpful when you want to find records that **partially match** the text you’re searching for. It’s like trying to find something based on a **part of a word**. 🧐✨

You can use **wildcards** with **LIKE**:
- **%**: Represents **zero or more characters** (like a "wildcard" for any text).
- **_**: Represents **one character** (like a placeholder for any single character).

---

### Example Scenario: Find students whose names start with **"A"**

We’ll again use the **students** table and search for students whose names start with the letter **"A"**.

### SQL Query:

```sql
SELECT name
FROM students
WHERE name LIKE 'A%';
```

#### 🔽 Result:

| name  |
|-------|
| Alice |

- **Explanation**: The **LIKE 'A%'** pattern means **"match any name starting with 'A'"**. The **%** matches any number of characters after **"A"**. So, only **Alice** is selected.

---

### More **LIKE** Examples:

1. **Find students whose names end with "e"**:
   ```sql
   SELECT name
   FROM students
   WHERE name LIKE '%e';
   ```

   Result:
   - Alice
   - Bob (because of the "e" at the end of the name)

2. **Find students whose names have "li" anywhere**:
   ```sql
   SELECT name
   FROM students
   WHERE name LIKE '%li%';
   ```

   Result:
   - Alice

3. **Find students whose names are **exactly** 5 letters long** (using the `_` wildcard):
   ```sql
   SELECT name
   FROM students
   WHERE name LIKE '_____';
   ```

   Result:
   - Alice

---

## 💡 Summary of IN, BETWEEN, and LIKE

| Operator   | Description                                          | Example Use Case                        |
|------------|------------------------------------------------------|-----------------------------------------|
| **IN**     | Filters rows to match any value from a list.         | Finding students who scored in **Math** or **Science**. |
| **BETWEEN**| Filters rows to match values within a range.         | Finding students who scored between **85 and 90**. |
| **LIKE**   | Filters rows that match a **pattern** (with wildcards). | Finding students whose names start with **"A"**. |

---


## 🧁 Recap

- **IN** helps you find values from a list.
- **BETWEEN** helps you find values in a specific range.
- **LIKE** helps you search for patterns in text fields.

