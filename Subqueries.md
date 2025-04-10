## 🧑‍🏫 What is a Subquery?

A **subquery** is a query that’s embedded inside another query. It's usually enclosed in parentheses and can return a single value, a set of values, or even a table of data.

Imagine you’re asking someone for the answer to a puzzle, but they need to ask someone else for a piece of the answer first. That's what a subquery does! 🎲

---

## 💡 Types of Subqueries

There are **three main types of subqueries**:

1. **Single-row subquery**
2. **Multiple-row subquery**
3. **Correlated subquery**

Let's break them down with examples. 💎

---

### 1. **Single-row Subquery** 🔑

A **single-row subquery** returns a **single value** and is used when you need to compare a value to a single piece of data from another query. It's like searching for a specific piece in a puzzle.

### Example Scenario: Find the highest subject score in a class

Let's say we have a table of **students** and **subjects**:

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
| 3          | Math    | 92    |
| 1          | Science | 95    |
| 2          | Science | 88    |
| 3          | Science | 91    |

If we want to find the students who scored **highest in Math**, we could use a subquery to find the highest score in the **Math** subject.

### SQL Query:

```sql
SELECT name
FROM students
WHERE id = (
  SELECT student_id
  FROM scores
  WHERE subject = 'Math'
  ORDER BY score DESC
  LIMIT 1
);
```

#### 🔽 Result:

| name  |
|-------|
| Carol |

- **Explanation**: The subquery `(SELECT student_id FROM scores WHERE subject = 'Math' ORDER BY score DESC LIMIT 1)` finds the student who scored the highest in Math. The main query then returns that student's name.

---

### 2. **Multiple-row Subquery** 🌟

A **multiple-row subquery** returns **multiple values** (like a list) and is used when you need to compare a column to a set of values.

### Example Scenario: Find students who scored higher than the average score in Math.

Let’s say you want to find students who scored higher than the average **Math** score.

### SQL Query:

```sql
SELECT name
FROM students
WHERE id IN (
  SELECT student_id
  FROM scores
  WHERE subject = 'Math'
  AND score > (
    SELECT AVG(score)
    FROM scores
    WHERE subject = 'Math'
  )
);
```

#### 🔽 Result:

| name  |
|-------|
| Alice |
| Carol |

- **Explanation**: 
   - The subquery `(SELECT AVG(score) FROM scores WHERE subject = 'Math')` calculates the average score in Math.
   - The **outer subquery** returns a list of students who scored higher than that average.
   - The **main query** returns the names of those students.

---

### 3. **Correlated Subquery** 🔗

A **correlated subquery** is **dependent on the outer query**. It can reference columns from the outer query, making it dynamic. It's like solving a puzzle where each piece depends on another piece!

### Example Scenario: Find students who scored higher than **each other's** score in Math.

Let’s say we want to find students who scored higher than each other in Math (compared to other students).

### SQL Query:

```sql
SELECT s1.name
FROM students s1
WHERE s1.id IN (
  SELECT s2.student_id
  FROM scores s2
  WHERE s2.subject = 'Math'
  AND s2.score > (
    SELECT s3.score
    FROM scores s3
    WHERE s3.student_id = s1.id AND s3.subject = 'Math'
  )
);
```

#### 🔽 Result:

| name  |
|-------|
| Alice |
| Carol |

- **Explanation**: 
   - The **correlated subquery** `(SELECT s3.score FROM scores s3 WHERE s3.student_id = s1.id AND s3.subject = 'Math')` dynamically compares each student's score to the others.
   - The main query checks for students who have higher scores in Math than others.

---

## 🧑‍🏫 Summary of Subqueries

| Subquery Type         | Description                                           | Example Use Case                                 |
|-----------------------|-------------------------------------------------------|--------------------------------------------------|
| **Single-row**         | Returns a single value. Used for comparing with one value. | Finding the highest score in a subject.         |
| **Multiple-row**       | Returns multiple values (list). Used for comparisons with a list. | Finding students who scored above average.      |
| **Correlated**         | Dependent on the outer query. References columns in the outer query. | Finding students who scored higher than others in the same subject. |

---

## 💡 When to Use Subqueries?

- **Single-row subqueries**: When you need to find a specific value (like the highest score).
- **Multiple-row subqueries**: When you need to compare against a list of values.
- **Correlated subqueries**: When you need a dynamic, row-by-row comparison.

---



## 🧁 Recap

- **Subqueries** are queries inside another query.
- You can use them to **get specific data** or make **complex comparisons**.
- There are **three types**: single-row, multiple-row, and correlated.
- They help you create **powerful queries** without having to write multiple steps separately.

---
