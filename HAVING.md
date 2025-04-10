## 🧁 What is `HAVING`?

You already know:
- `WHERE` ➡️ Filters individual **rows**
- `GROUP BY` ➡️ Groups similar rows together (like grouping apples 🍎, bananas 🍌)

But what if you want to **filter those groups**?

✨ That’s what `HAVING` does!

> ✅ `HAVING` filters the groups created by `GROUP BY`.

---

## 🎯 Real-Life Analogy

Let’s say you and your friends each collect stickers:
- You want to **group friends** by their name
- And **only show friends** who have **more than 3 stickers**

That's exactly what `HAVING` does in SQL!

---

## 🍎 Sample Table: `stickers`

| id | name    | sticker_color | count |
|----|---------|----------------|-------|
| 1  | Alice   | Red            | 2     |
| 2  | Bob     | Blue           | 4     |
| 3  | Alice   | Green          | 3     |
| 4  | Bob     | Yellow         | 2     |
| 5  | Cindy   | Red            | 5     |

---

## 👩‍🏫 Step-by-Step: Show friends with more than 4 stickers

```sql
SELECT name, SUM(count) AS total_stickers
FROM stickers
GROUP BY name
HAVING SUM(count) > 4;
```

### ✅ Result:

| name  | total_stickers |
|-------|----------------|
| Bob   | 6              |
| Cindy | 5              |

> Alice is not shown because she only has 2 + 3 = 5 stickers, but she doesn’t pass the filter in some cases if we raise the limit!

---

## 🎨 Visual Explanation

Let’s group the data first:

```
Alice → [2, 3] → SUM = 5
Bob → [4, 2] → SUM = 6
Cindy → [5] → SUM = 5
```

Then apply the `HAVING` clause (filter):
```
Only show if SUM > 4 → ✅ Bob & Cindy
```

---

## 💡 Difference Between WHERE and HAVING

| Clause  | Works On         | Example Usage                     |
|---------|------------------|-----------------------------------|
| WHERE   | Before grouping  | `WHERE sticker_color = 'Red'`    |
| HAVING  | After grouping   | `HAVING SUM(count) > 4`          |

So, if you try to use `SUM()` inside `WHERE`, it will not work ❌. You need to use `HAVING`.

---

## 🍭 More Cute Practice Examples

### 1. ✅ Show colors that appear more than once
```sql
SELECT sticker_color, COUNT(*) AS color_count
FROM stickers
GROUP BY sticker_color
HAVING COUNT(*) > 1;
```

### 2. ✅ Show names where total stickers = exactly 5
```sql
SELECT name, SUM(count) AS total
FROM stickers
GROUP BY name
HAVING total = 5;
```

---

## 🧁 Summary: `HAVING` in a Nutshell

| SQL Piece         | What it Does                         |
|-------------------|--------------------------------------|
| `GROUP BY`        | Groups rows by one column            |
| `SUM()`, `COUNT()`| Functions that work on the group     |
| `HAVING`          | Filters those groups                 |

---

