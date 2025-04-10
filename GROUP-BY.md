## 🎯 What is `GROUP BY`?

`GROUP BY` means:

> "Put things into groups based on something they have in common!"

🧺 Imagine a basket full of fruits. You want to **group them by their color** or by their **name**.

---

## 🍎 Example Table: `fruits`

| id | name   | color   | price |
|----|--------|---------|-------|
| 1  | Apple  | Red     | 100   |
| 2  | Banana | Yellow  | 50    |
| 3  | Grape  | Purple  | 70    |
| 4  | Banana | Yellow  | 60    |
| 5  | Apple  | Red     | 90    |
| 6  | Grape  | Purple  | 80    |

---

## 🟢 Step-by-Step: Grouping by Name

> “Show the **average price** for each fruit”

### 🧠 SQL:
```sql
SELECT name, AVG(price) AS avg_price
FROM fruits
GROUP BY name;
```

### ✅ Result:

| name   | avg_price |
|--------|-----------|
| Apple  | 95        |
| Banana | 55        |
| Grape  | 75        |

📌 What happened? We **grouped** the rows by `name` and calculated `AVG(price)` for each group!

---

## 🟡 You Can Use Other Functions Too

SQLite supports **group functions** like:

| Function    | What it Does                  | Example Result     |
|-------------|-------------------------------|--------------------|
| `COUNT(*)`  | How many items in a group     | Apple → 2          |
| `SUM(price)`| Total price in a group        | Banana → 110       |
| `MAX(price)`| Highest price in group        | Grape → 80         |
| `MIN(price)`| Lowest price in group         | Apple → 90         |

---

### 🎈 Example: Count how many fruits of each color

```sql
SELECT color, COUNT(*) AS fruit_count
FROM fruits
GROUP BY color;
```

✅ Result:

| color  | fruit_count |
|--------|-------------|
| Red    | 2           |
| Yellow | 2           |
| Purple | 2           |

---

## 🔴 `GROUP BY` with `HAVING` — Like a Filter for Groups

You use `WHERE` to filter **rows**, but `HAVING` is for **groups**!

### 🎯 Example: Show fruits where the **average price > 60**

```sql
SELECT name, AVG(price) AS avg_price
FROM fruits
GROUP BY name
HAVING AVG(price) > 60;
```

✅ Result:

| name  | avg_price |
|-------|-----------|
| Apple | 95        |
| Grape | 75        |

❌ Banana is gone! Its average price (55) is less than 60.

---

## 🧺 Visualizing `GROUP BY`

Let’s say you have:

```
🍎 100
🍎 90
🍌 50
🍌 60
🍇 70
🍇 80
```

Grouped by fruit:

```
🍎 → [100, 90] → AVG = 95
🍌 → [50, 60] → AVG = 55
🍇 → [70, 80] → AVG = 75
```

---

## 🍬 Practice Time!

1. ✅ Total price for each fruit:
```sql
SELECT name, SUM(price) FROM fruits GROUP BY name;
```

2. ✅ Count how many types of fruit in each color:
```sql
SELECT color, COUNT(*) FROM fruits GROUP BY color;
```

3. ✅ Get the highest price per fruit:
```sql
SELECT name, MAX(price) FROM fruits GROUP BY name;
```

---

## ✅ Summary: `GROUP BY`

| Part       | Description                                      |
|------------|--------------------------------------------------|
| `GROUP BY` | Groups rows that have the same value             |
| `COUNT()`  | How many in the group                            |
| `AVG()`    | Average value in the group                       |
| `SUM()`    | Total of values in the group                     |
| `HAVING`   | Filter for group conditions                      |

---
