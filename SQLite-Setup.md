## 🖥️ Step-by-Step: SQLite Setup on Windows / Mac / Linux

---

### 🥇 1. Create Your Project Folder 📁

Let’s make a special place for your database!

| OS | How to Create |
|----|---------------|
| 🪟 Windows | Right-click on Desktop → “New” → “Folder” → Name it `MySQLiteProject` |
| 🍎 Mac | Right-click on Desktop → “New Folder” → Name it `MySQLiteProject` |
| 🐧 Linux | In terminal: `mkdir ~/MySQLiteProject` |

You’ll store all your `.db` database files here. Think of it like your kitchen for cooking database recipes 🥘.

---

### 🥈 2. Open Terminal / Command Prompt 💻

- **Windows**: Press `Windows + R`, type `cmd`, press Enter  
- **Mac**: Open **Terminal** from Applications > Utilities  
- **Linux**: Open Terminal from app menu or `Ctrl + Alt + T`

---

### 🥉 3. Navigate to Your Project Folder

Type the following to go into your folder:

#### 📦 Windows
```bash
cd Desktop\MySQLiteProject
```

#### 🍎 Mac / 🐧 Linux
```bash
cd ~/Desktop/MySQLiteProject
```

Now you're inside your database lab 🔬.

---

### 🏗️ 4. Create a SQLite Database File

Run this command:

```bash
sqlite3 my_first_database.db
```

🎉 What happens now:

- It opens the SQLite terminal (like a tiny brain for your data)
- It creates a file called `my_first_database.db` in your folder
- You’re ready to talk to your database!

---

### 🧠 5. Try Your First Command

Inside the SQLite prompt, type this:

```sql
CREATE TABLE animals (
  id INTEGER PRIMARY KEY,
  name TEXT,
  type TEXT
);
```

Then add some animals:

```sql
INSERT INTO animals (name, type) VALUES ('Fluffy', 'Cat');
INSERT INTO animals (name, type) VALUES ('Rex', 'Dog');
```

Now see your data:

```sql
SELECT * FROM animals;
```

You’ll see something like:

```
1|Fluffy|Cat
2|Rex|Dog
```

✨ Success! You created your first table and added data!

---

### 🔚 6. Exit SQLite

To leave the SQLite prompt, type:

```sql
.quit
```

You’re back to your regular command line now.

---

## 📂 Where’s My Data Stored?

Look inside your project folder:  
🗃️ You’ll see:  
```
my_first_database.db
```

That’s your **real database file**! You can send it to someone, back it up, or open it again with:

```bash
sqlite3 my_first_database.db
```

---

## 🖱️ OPTIONAL: Set Up DB Browser for SQLite (GUI Tool)

Want to use buttons and menus instead of typing commands?

1. Go to: [https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)
2. Download and install
3. Open the app and click:
   - **Open Database**
   - Select your `.db` file
   - Click **Browse Data** to see tables
   - Click **Execute SQL** to type queries

It looks like this:

```
🖱️ [Open Database]
📄 [my_first_database.db]
📋 Table: animals
👀 [Fluffy, Cat], [Rex, Dog]
```

---

## 🧼 Good Habits for Setup

| ✅ Tip | 📘 Why? |
|-------|---------|
| Name your database clearly | e.g., `school.db`, `todo.db` |
| Keep DB files in one folder | Easy to organize |
| Use `.quit` to exit SQLite | Prevents corruption |
| Backup your DB file | Always save important data |
| Use GUI if you don’t like terminal | Makes it easier for visual learners |

---

