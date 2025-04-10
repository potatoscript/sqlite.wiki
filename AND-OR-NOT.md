## 🎯 What Are `AND`, `OR`, `NOT` Operators?

Think of these like logic gates in your brain 🔐:

| Operator | Real-life Example                            | SQL Meaning                                  |
|----------|----------------------------------------------|----------------------------------------------|
| `AND`    | "I want 🍓 **AND** 🍰"                         | Only true if **both conditions** are true    |
| `OR`     | "I want 🍓 **OR** 🍌"                          | True if **either** condition is true         |
| `NOT`    | "I want 🍓 but **NOT** 🍌"                     | True if condition is **not true**            |

---

## 🧁 We’ll Use This `fruits` Table

| id | name   | color   | price |
|----|--------|---------|-------|
| 1  | Apple  | Red     | 100   |
| 2  | Banana | Yellow  | 50    |
| 3  | Grape  | Purple  | 70    |
| 4  | Banana | Green   | 60    |

---

## 🟢 1. `AND` Operator

> Show me fruits that are bananas **AND** yellow

```sql
SELECT * FROM fruits
WHERE name = 'Banana' AND color = 'Yellow';
```

✅ **Result:**

| id | name   | color   | price |
|----|--------|---------|-------|
| 2  | Banana | Yellow  | 50    |

📌 You only get it if **both** conditions are true!

---

## 🟡 2. `OR` Operator

> Show me fruits that are apples **OR** grapes

```sql
SELECT * FROM fruits
WHERE name = 'Apple' OR name = 'Grape';
```

✅ **Result:**

| id | name  | color | price |
|----|-------|-------|-------|
| 1  | Apple | Red   | 100   |
| 3  | Grape | Purple| 70    |

📌 `OR` gives you results if **either** condition is true!

---

## 🔴 3. `NOT` Operator

> Show me fruits that are **NOT** bananas

```sql
SELECT * FROM fruits
WHERE NOT name = 'Banana';
```

✅ **Result:**

| id | name  | color | price |
|----|-------|-------|-------|
| 1  | Apple | Red   | 100   |
| 3  | Grape | Purple| 70    |

🧠 You can also write:
```sql
WHERE name != 'Banana'
```

---

## 🍓 You Can Combine Them!

### Example: Bananas that are NOT green

```sql
SELECT * FROM fruits
WHERE name = 'Banana' AND NOT color = 'Green';
```

✅ **Result:**

| id | name   | color  | price |
|----|--------|--------|-------|
| 2  | Banana | Yellow | 50    |

---

## 🎨 Visual Cheatsheet

```sql
-- AND = 🍓 AND 🍌 → both true
SELECT * FROM fruits WHERE name = 'Banana' AND color = 'Green';

-- OR = 🍓 OR 🍌 → either one
SELECT * FROM fruits WHERE name = 'Banana' OR name = 'Apple';

-- NOT = NOT 🍌 → exclude bananas
SELECT * FROM fruits WHERE NOT name = 'Banana';
```

