# 🍓 Updating Data in SQLite  
> 🎯 “UPDATE” is used to **change** information in a table.  
It’s like saying:  
> “Hey SQLite! I wanna fix something!”

---

## 💡 Think of it like...

🎒 You have a student list. One student, Berry, changed her grade from 4️⃣ to 5️⃣.

You need to update that in the database!

---

## 🧠 The `UPDATE` Command

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

- `UPDATE` → tells SQLite which table to change.
- `SET` → tells what to change.
- `WHERE` → tells **which row** to change.

🚨 **Important:**  
Always use `WHERE` or you might update every row by accident! 😱

---

## 🍰 Example Table: `students`

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 4     |
| 3  | Choco | 7   | 2     |

---

## 🍓 Example 1: Update Berry’s grade

```sql
UPDATE students
SET grade = 5
WHERE name = 'Berry';
```

🎉 After that, the table becomes:

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 5     |
| 3  | Choco | 7   | 2     |

---

## 🧁 Example 2: Change Choco’s age to 8

```sql
UPDATE students
SET age = 8
WHERE name = 'Choco';
```

💫 Updated Table:

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 5     |
| 3  | Choco | 8   | 2     |

---

## 🧃 Update Multiple Things at Once

```sql
UPDATE students
SET age = 10, grade = 6
WHERE name = 'Berry';
```

This changes **Berry’s age and grade** all at once 🎯

---

## 🚨 No WHERE? Uh-oh!

```sql
UPDATE students
SET grade = 1;
```

💥 This will change **every student’s grade** to 1. So be careful!

---

## 🍒 Example: Update by ID

```sql
UPDATE students
SET name = 'Lulu'
WHERE id = 1;
```

🪄 Always better to use `id` because names can repeat!

---

## 🎮 Try it Yourself – Practice Time!

### Step 1: Open Your DB

```bash
sqlite3 school.db
```

### Step 2: View the Data

```sql
SELECT * FROM students;
```

### Step 3: Update Lucy’s grade

```sql
UPDATE students SET grade = 4 WHERE name = 'Lucy';
```

### Step 4: Check it Worked

```sql
SELECT * FROM students;
```

🍭 Did Lucy’s grade change to 4? You did it! 💪

---

## 💡 Mini Quiz (Just for Fun)

**Q:** What happens if you forget the `WHERE` in an `UPDATE` statement?  
**A:** All rows will be updated 🫢

---

## 🐣 Summary Table

| 🍭 Task                       | SQL Command                                               |
|-----------------------------|-----------------------------------------------------------|
| Change one value            | `UPDATE students SET grade = 5 WHERE name = 'Berry';`     |
| Change multiple values      | `UPDATE students SET age = 10, grade = 6 WHERE id = 2;`   |
| Oops! Update everything 😱   | `UPDATE students SET grade = 1;`                          |

---

