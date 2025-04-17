### ✅ Step 1: Install SQLite CLI (if you haven't)

- Download from: https://www.sqlite.org/download.html  
  For Windows, download the *precompiled binaries for Windows* (`sqlite-tools-win32-x86-*.zip`).
- Extract the zip file, and you'll get `sqlite3.exe`.

### ✅ Step 2: Open Command Prompt (cmd)

Navigate to the folder where you want your `sqlite.db` to live (or where your `sqlite.db` already exists):

```cmd
cd C:\Your\Project\Folder
```

Launch the SQLite CLI:

```cmd
sqlite3 sqlite.db
```

This opens the SQLite shell and creates `sqlite.db` if it doesn’t already exist.

---

### ✅ Step 3: Run the Table Creation SQL

Now you're inside the SQLite shell, and you'll see a prompt like:

```sqlite
sqlite>
```

Type or paste the following SQL (press `Enter` after each line):

```sql
CREATE TABLE EnvSettings (
    Id INTEGER PRIMARY KEY,
    Name TEXT NOT NULL,
    Value TEXT NOT NULL
);
```

To verify, you can run:

```sql
.tables
```

You should see:

```
EnvSettings
```

Then exit the SQLite shell:

```sql
.exit
```

Now the `sqlite.db` file in that folder contains your `EnvSettings` table.

---

## ✅ Recap

| Step | What to Do                             | Command                         |
|------|----------------------------------------|---------------------------------|
| 1    | Open terminal                          | `cmd` or `PowerShell`           |
| 2    | Start SQLite shell                     | `sqlite3 sqlite.db`             |
| 3    | Create table                           | Paste the SQL `CREATE TABLE...` |
| 4    | Exit SQLite                            | `.exit`                         |

---
