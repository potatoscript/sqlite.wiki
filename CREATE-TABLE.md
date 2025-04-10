# 🏗️ Creating Tables in SQLite  
> 🍭 Super beginner-friendly + cute icons + step-by-step + explained like you’re in 1st grade 🏫  
> 🎓 And still professional enough to teach your friends!

---

## 💬 What’s a Table?

Imagine a table like a **class list** in school 🏫:

| ID | Name     | Age | Grade |
|----|----------|-----|-------|
| 1  | Lucy     | 8   | 3     |
| 2  | Berry    | 9   | 4     |
| 3  | Choco    | 7   | 2     |

Each row = one student 👧  
Each column = a kind of info (Name, Age, etc.) 🏷️

---

## 🛠️ Let’s Create a Table

We’ll use **SQL (Structured Query Language)** to tell the computer:  
> “Please build me a table with these columns.”

### 📦 Example: Creating a `students` table

```sql
CREATE TABLE students (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER,
  grade INTEGER
);
```

### 🧃 What Each Line Means

| Code | Meaning | Emoji |
|------|---------|-------|
| `CREATE TABLE students` | Make a new table called `students` | 🏗️🧒 |
| `id INTEGER PRIMARY KEY` | Each student gets a special number | 🆔 |
| `name TEXT NOT NULL` | Name must be written (no blank!) | 📛 |
| `age INTEGER` | Age is a number | 🎂 |
| `grade INTEGER` | Grade is also a number | 🏅 |

---

## 🎨 You Made a Table!

You told the computer to **set up shelves** to put your data on!

Now it’s ready to use! 🎉

### 💾 Try inserting data:

```sql
INSERT INTO students (name, age, grade)
VALUES ('Lucy', 8, 3);
```

---

## 👩‍🔬 Want More Tables?

Let’s say we’re making a database for a zoo! 🦁🐧🐘

```sql
CREATE TABLE animals (
  animal_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  species TEXT,
  age INTEGER
);
```

You can now store animal friends!

| animal_id | name  | species | age |
|-----------|-------|---------|-----|
| 1         | Leo   | Lion    | 5   |
| 2         | Pingu | Penguin | 3   |

---

## ✅ Golden Rules When Creating Tables

| Rule | Meaning | Emoji |
|------|---------|-------|
| `PRIMARY KEY` | Makes sure each row is unique | 🆔 |
| `TEXT`, `INTEGER`, `REAL` | These are column **data types** | 🧩 |
| `NOT NULL` | You MUST fill in this column | 🚫⬜ |
| Semicolon `;` | Always end your SQL sentences! | ✍️ |

---

## 🎒 Practice Time!

1. Open your SQLite app (e.g., DB Browser for SQLite or SQLite CLI).
2. Try making your own table called `toys`.

```sql
CREATE TABLE toys (
  toy_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  type TEXT,
  price REAL
);
```

3. Add a toy:

```sql
INSERT INTO toys (name, type, price)
VALUES ('Snoopy Plush', 'Stuffed Animal', 9.99);
```

4. View it:

```sql
SELECT * FROM toys;
```

---

## 🧠 Pro Developer Tip

Keep your table names and column names:
- **All lowercase**
- Use **underscores** (`_`) instead of spaces
- Example: `student_grades`, `employee_list`, etc.

---

## 🧁 Summary: Table Building is Like Making a Bento Box

Each part has its own **section** 🍱  
Each section has a label 📛  
And you fill it with yummy data 🍓🍙🍗

---

