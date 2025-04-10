## 🧺 What Does “Insert” Mean?

Imagine you have an **empty bento box** 🍱 (your table), and now you want to **add food** (data) into it!

For example, we have a table called `students`:

| id | name  | age | grade |
|----|-------|-----|-------|
|    |       |     |       | ← this is empty!

Let’s fill it with real student data!

---

## 🧩 The Basic INSERT Structure

Here’s how you talk to the computer (using SQL):

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

---

## 🍎 Example 1: Add a Student

We already created a `students` table earlier. Now we add Lucy:

```sql
INSERT INTO students (name, age, grade)
VALUES ('Lucy', 8, 3);
```

| 🔤 | `name` = `'Lucy'` (text, wrapped in quotes) |
| 🔢 | `age` = `8` (number) |
| 🏅 | `grade` = `3` (number) |

Now our table looks like:

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |

(🎉 The `id` gets added *automatically*! It's a **Primary Key**.)

---

## 🍒 Example 2: Add More Students!

```sql
INSERT INTO students (name, age, grade)
VALUES 
('Berry', 9, 4),
('Choco', 7, 2);
```

Now it looks like:

| id | name  | age | grade |
|----|-------|-----|-------|
| 1  | Lucy  | 8   | 3     |
| 2  | Berry | 9   | 4     |
| 3  | Choco | 7   | 2     |

---

## ⚠️ Tips for Clean Inserting

| 💡 Tip                        | 📝 Meaning                                 | 🧸 Emoji |
|------------------------------|--------------------------------------------|---------|
| Order matters                | Columns and values must match in order     | 🧩      |
| Text = in quotes `'Lucy'`    | Numbers = no quotes `8`, `3`               | ✍️      |
| Use commas between rows      | For multiple inserts                       | 🍇🍌🍓    |
| Don’t include `id` if auto   | It fills itself if it's PRIMARY KEY        | 🔑      |
| End with `;`                 | Tells the SQL to run                       | ✅      |

---

## 🎀 Practice: Insert into a Toy Table

Let’s say you made a table:

```sql
CREATE TABLE toys (
  toy_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  type TEXT,
  price REAL
);
```

Add your favorite toy:

```sql
INSERT INTO toys (name, type, price)
VALUES ('Snoopy Plush', 'Stuffed Animal', 9.99);
```

Add more:

```sql
INSERT INTO toys (name, type, price)
VALUES
('LEGO Set', 'Blocks', 25.50),
('Yo-Yo', 'Spinning Toy', 3.75);
```

---

## 📣 What Happens If You Forget Something?

```sql
INSERT INTO students (name, age)
VALUES ('Tommy', 6);
```

If `grade` is not required (`NULL` is allowed), it will be empty.

But if you forget a `NOT NULL` field → ❌ error!

---

## 📊 Check What You Inserted

```sql
SELECT * FROM students;
```

👀 This will **show all rows** in your table like a class roll call! 📋

---

## 🧁 Summary

| 🍰 Step              | Example                                  |
|---------------------|------------------------------------------|
| Choose a table      | `students`                               |
| Decide columns      | `(name, age, grade)`                     |
| Give the values     | `('Lucy', 8, 3)`                         |
| Run the command     | With semicolon `;` at the end            |
| View it later       | With `SELECT * FROM students;`           |

---


🍀 Ready when you are!