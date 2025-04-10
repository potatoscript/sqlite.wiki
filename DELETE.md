## 🧽 What is "DELETE" in SQLite?

> `"DELETE"` removes data from a table — like saying:  
> ❌ “I don’t need this anymore, goodbye!”

---

## 💡 Real-Life Example

Imagine you have a toy box 🧸

| id | name     | type     |
|----|----------|----------|
| 1  | Teddy    | Plushie  |
| 2  | Car      | Vehicle  |
| 3  | Banana   | Plushie  |

One day you decide to throw away the Banana plushie 🍌💔  
You use `DELETE` to remove it!

---

## 🍭 SQL DELETE Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

🧃 Let's break it down:

- `DELETE FROM` → says you want to remove from this table
- `WHERE` → tells which row to delete (super important!!)

---

## 🚨 Danger Zone! No WHERE = Delete EVERYTHING 😱

```sql
DELETE FROM toys;
```

This will delete **ALL** your toys 🧸🚗🍌  
💥 Be **very careful**!

---

## 🧁 Example Table: `students`

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 5     |
| 3  | Choco | 8   | 2     |

---

### 🍓 Example 1: Delete student named Choco

```sql
DELETE FROM students
WHERE name = 'Choco';
```

💫 Now your table becomes:

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 5     |

Bye bye, Choco 🧸💔

---

### 🍒 Example 2: Delete by ID

```sql
DELETE FROM students
WHERE id = 1;
```

This is safer because IDs are unique 🪪

---

## 🛑 What If You Forget WHERE?

```sql
DELETE FROM students;
```

😱 That will erase the entire class list!  
Your classroom will be *empty*! 🪑🪑🪑

---

## 🎮 Try It Yourself – Practice Time!

### Step 1: Open Your Database

```bash
sqlite3 school.db
```

### Step 2: Show the Table

```sql
SELECT * FROM students;
```

### Step 3: Delete Berry

```sql
DELETE FROM students WHERE name = 'Berry';
```

### Step 4: Check It

```sql
SELECT * FROM students;
```

✔️ Is Berry gone? You did it! 🍓✨

---

## 🎓 When Should You Use DELETE?

- A user deletes their account  
- You want to clean up old records  
- Someone drops out of your class 😢

---

## 🍬 Summary Table

| 🧸 Task                       | SQL Command                                             |
|-----------------------------|---------------------------------------------------------|
| Delete 1 row by name        | `DELETE FROM students WHERE name = 'Choco';`            |
| Delete 1 row by ID          | `DELETE FROM students WHERE id = 2;`                    |
| Delete everything 😱         | `DELETE FROM students;`                                 |

---

