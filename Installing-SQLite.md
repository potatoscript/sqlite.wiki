## 🧁 What Do We Need?

SQLite is **very lightweight**, so all we need is:

- 🛠️ **SQLite Tools** (to run commands)
- 🧠 Optional: **DB Browser for SQLite** (a GUI app that lets you click buttons instead of typing)

---

## 💻 Step-by-Step for Windows Users

---

### 🥇 **STEP 1: Download SQLite**

1. 🔗 Go to the official SQLite website:  
👉 [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html)

2. Scroll to **"Precompiled Binaries for Windows"**.

3. Download this ZIP file:  
📦 **sqlite-tools-win32-x86-xxxxxxx.zip**  
> (📌 The "xxxxxx" is the version number.)

---

### 🥈 **STEP 2: Extract the ZIP File**

1. 📁 Right-click the downloaded ZIP file  
2. Choose “**Extract All...**”  
3. Save it somewhere easy, like:
   ```
   C:\sqlite
   ```

Inside it, you’ll see:
- `sqlite3.exe` (this is the magic program)
- `sqldiff.exe` (optional)
- `sqlite3_analyzer.exe` (optional)

---

### 🥉 **STEP 3: Add SQLite to Your System PATH** (so you can use it from any folder)

1. 🔍 Search “Environment Variables” in the Start Menu  
2. Click on “**Edit the system environment variables**”  
3. In the window, click **Environment Variables...**  
4. Under “System Variables”, find `Path` ➡️ Click **Edit**  
5. Click **New** ➡️ Add this path:  
   ```
   C:\sqlite
   ```

6. ✅ Press OK → OK → OK again to close everything.

---

### 🏁 **STEP 4: Test if It Works**

1. 🧑‍💻 Open **Command Prompt** (type `cmd` in the Start Menu)
2. Type:
   ```bash
   sqlite3
   ```
3. You should see:
   ```
   SQLite version 3.x.x 2025-xx-xx
   Enter ".help" for usage hints.
   ```
🎉 **Success!** Now you’re ready to use SQLite from the terminal like a pro.

---

## 🖥️ Step-by-Step for Mac Users 🍎

### 🥇 Use Homebrew (easiest way)

1. First, install **Homebrew** (if you haven’t already):  
   Open Terminal and paste:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Then install SQLite:
   ```bash
   brew install sqlite
   ```

3. Check it:
   ```bash
   sqlite3
   ```

---

## 🐧 Step-by-Step for Linux Users (Ubuntu/Debian)

### 🥇 Use apt

Open your terminal and run:

```bash
sudo apt update
sudo apt install sqlite3
```

Check version:
```bash
sqlite3 --version
```

Done! 🎉

---

## 🎨 Optional: Use DB Browser for SQLite (GUI)

If you want a **cute, button-click app** for SQLite instead of typing:

### 🔽 Download:
👉 [https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)

### ✅ Install:
Just open the installer and click:
```
Next > Next > Install > Finish
```

You’ll get a friendly app where you can:
- 👆 Create tables
- 📋 Add records
- 🔍 Browse data
- 🔤 Run SQL

---

## 📦 Summary Table

| Tool | What it does | Needed for? |
|------|---------------|-------------|
| `sqlite3.exe` | Main SQLite program (command-line) | Creating and reading SQLite files |
| DB Browser | GUI to see and edit SQLite data | Easy interface for beginners |
| `PATH setup` | Makes `sqlite3` work from any folder | Needed for terminal usage |

---

## 🧠 Mini Practice

Open terminal or cmd and try this:

```bash
sqlite3 hello.db
```

Then type:

```sql
CREATE TABLE greeting (message TEXT);
INSERT INTO greeting (message) VALUES ('Hello, world!');
SELECT * FROM greeting;
```

You should see:

```
Hello, world!
```

➡️ You just created your first database file!

---

