## 🎯 What is the `WHERE` Clause?

🗣️ Imagine you have a list of fruits 🍎🍌🍇, and you only want to find the **bananas**.

You say:

> "Give me only the fruits that are 🍌 bananas."

In SQL, we use `WHERE` to say **exactly which data** we want!

---

## 💻 The Structure

```sql
SELECT * FROM table_name WHERE condition;
```

> ✅ `WHERE` = only pick the rows that match a rule.

---

## 🍓 Example: Let's Play with a Fruits Table!

| id | name    | color   |
|----|---------|---------|
| 1  | Apple   | Red     |
| 2  | Banana  | Yellow  |
| 3  | Grape   | Purple  |
| 4  | Banana  | Green   |

Let’s say we want to find only **Bananas** 🍌:

```sql
SELECT * FROM fruits WHERE name = 'Banana';
```

🧾 Output:

| id | name   | color   |
|----|--------|---------|
| 2  | Banana | Yellow  |
| 4  | Banana | Green   |

---

## 🎮 WHERE in Action: Other Cool Examples

### 1️⃣ Only red fruits

```sql
SELECT * FROM fruits WHERE color = 'Red';
```

🍎 You'll get Apple!

---

### 2️⃣ Fruits that are not bananas

```sql
SELECT * FROM fruits WHERE name != 'Banana';
```

🎯 You’ll get Apple and Grape!

---

### 3️⃣ Find by ID

```sql
SELECT * FROM fruits WHERE id = 3;
```

🎯 You’ll get Grape!

---

## 🧪 You Can Use `WHERE` with Any Operation!

| Operation   | Example                                      |
|-------------|----------------------------------------------|
| `SELECT`    | `SELECT * FROM fruits WHERE color = 'Red';`  |
| `UPDATE`    | `UPDATE fruits SET color = 'Green' WHERE id = 1;` |
| `DELETE`    | `DELETE FROM fruits WHERE name = 'Grape';`   |

---

## 🧠 Some Fun Operators in `WHERE`

| Symbol | Meaning           | Example                            |
|--------|-------------------|------------------------------------|
| `=`    | Equal to          | `WHERE color = 'Red'`              |
| `!=`   | Not equal         | `WHERE name != 'Banana'`           |
| `>`    | Greater than      | `WHERE id > 2`                     |
| `<`    | Less than         | `WHERE id < 3`                     |
| `>=`   | Greater or Equal  | `WHERE id >= 1`                    |
| `<=`   | Less or Equal     | `WHERE id <= 4`                    |
| `AND`  | Both conditions   | `WHERE name='Banana' AND color='Yellow'` |
| `OR`   | Either condition  | `WHERE name='Apple' OR color='Green'` |

---


