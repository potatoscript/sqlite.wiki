## 🧠 What are “Database Operations”?

Imagine your database like a big **toy box** 🧸.  
Inside are different **drawers** (tables), and you can:

| Action | What You Do | Emoji |
|--------|-------------|-------|
| Create | Add new toys | 🧸➕ |
| Read   | Look at toys | 👀📖 |
| Update | Change toys | 🔄🧸 |
| Delete | Throw away toys | 🗑️❌ |

These 4 steps are called **CRUD**:  
> **C**reate – **R**ead – **U**pdate – **D**elete

---

## 🛠️ 1. **CREATE – Add a New Record**

We want to add a new animal to our database 🐶

### SQL:

```sql
INSERT INTO animals (name, species)
VALUES ('Mochi', 'Rabbit');
```

### What it does:
| Column | Value |
|--------|-------|
| name   | Mochi |
| species | Rabbit |

📸 Your table becomes:

| id | name  | species |
|----|-------|---------|
| 1  | Fluffy | Cat     |
| 2  | Rex   | Dog     |
| 3  | Mochi | Rabbit  |

---

## 👀 2. **READ – View Your Data**

Let’s peek into the table! 📖✨

### SQL:

```sql
SELECT * FROM animals;
```

### Output:

```
1 | Fluffy | Cat
2 | Rex    | Dog
3 | Mochi  | Rabbit
```

👩‍🏫 `SELECT` helps you **see everything** or specific parts of your data.

Example:

```sql
SELECT name FROM animals;
```

Shows only names:

```
Fluffy
Rex
Mochi
```

---

## ✏️ 3. **UPDATE – Change a Record**

Oops! Mochi is actually a **Hamster** 🐹, not a rabbit!

### SQL:

```sql
UPDATE animals
SET species = 'Hamster'
WHERE name = 'Mochi';
```

💡 `WHERE` is important! It chooses which toy you change.

### Now your table:

| id | name  | species  |
|----|-------|----------|
| 1  | Fluffy | Cat      |
| 2  | Rex   | Dog      |
| 3  | Mochi | Hamster  |

---

## 🗑️ 4. **DELETE – Remove a Record**

Let’s say Fluffy went to a new home 😿

### SQL:

```sql
DELETE FROM animals
WHERE name = 'Fluffy';
```

✅ Your updated table:

| id | name  | species |
|----|-------|---------|
| 2  | Rex   | Dog     |
| 3  | Mochi | Hamster |

---

## 🧪 Practice Time!

Can you try these in your SQLite CLI or DB Browser?

1. Add `Choco`, a dog 🐕
2. Add `Luna`, a cat 🐱
3. Change Luna to be a **tiger** 🐯
4. Delete Rex

---

## 🎁 Pro Developer Tips

| Tip 💡 | What It Means |
|--------|---------------|
| Use `WHERE` with `UPDATE`/`DELETE` | So you don’t change/delete everything! ❗ |
| Add `LIMIT 1` for safety | Makes only 1 row change |
| Always check with `SELECT` before and after | To confirm your action |
| Backup before massive changes | Just in case 🧯 |

---

## 🧠 Summary Chart: CRUD

| Action | SQL Example |
|--------|-------------|
| Create | `INSERT INTO animals VALUES (...);` |
| Read   | `SELECT * FROM animals;` |
| Update | `UPDATE animals SET ... WHERE ...;` |
| Delete | `DELETE FROM animals WHERE ...;` |

---

