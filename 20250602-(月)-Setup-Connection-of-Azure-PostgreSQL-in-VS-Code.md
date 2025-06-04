## ✅ Step-by-Step: Install & Use SQLTools in VS Code

### 🧩 1. **Install SQLTools Extension**

1. Open **Visual Studio Code**
2. Go to **Extensions** (📦 icon on the left sidebar)
3. Search for:

   ```
   SQLTools
   ```
4. Install this extension:

   > 🔹 **SQLTools** by Matheus Teixeira (`mtxr.sqltools`)
   > ✅ You’ll also see add-ons like:
   >
   > * **SQLTools PostgreSQL/Redshift Driver** ← Install this too if you're using PostgreSQL

5. After install:

   * Press `F1` → Run command: `SQLTools: Add New Connection`
   * Choose: `PostgreSQL`
   * Fill in:

     * **Server/host**: (e.g., `localhost` or Azure host)
     * **Port**: usually `5432`
     * **Database**
     * **User**
     * \*\*Password\`
     * **SSL**: Enabled

---


## ✅ How to View Table Data with SQLTools in VS Code

1. **Open the SQLTools explorer panel:**

   * On the left sidebar, click on the **SQLTools** icon (it looks like a database symbol).
   * You should see your Azure PostgreSQL connection listed there.

2. **Expand your connection:**

   * Click the little arrow next to your connection name (e.g., `FwCAD`) to expand it.
   * You’ll see **Schemas** (usually `public`), then **Tables**, **Views**, **Functions**, etc.

3. **Find your table:**

   * Expand **Tables** to see the list of tables in your database.

4. **Right-click on the table you want to view and select:**

   * **Show Table Data**
     OR
   * **Run Query** (which opens a new SQL editor tab with `SELECT * FROM your_table` pre-filled)

5. **View data in the result grid:**

   * The query runs, and results appear at the bottom in a tabular grid format.
   * You can scroll, filter, or export data from here.

---

### Alternative: Run SQL Query Manually

* Open a new SQL file or editor tab (`Ctrl+N` or `Cmd+N`)
* Make sure the connection at the bottom right of VS Code shows your Azure PostgreSQL connection.
* Type your SQL query:

```sql
SELECT * FROM your_table_name LIMIT 100;
```

* Run the query with:

  * `Ctrl+Enter` (Windows/Linux)
  * `Cmd+Enter` (Mac)

---


