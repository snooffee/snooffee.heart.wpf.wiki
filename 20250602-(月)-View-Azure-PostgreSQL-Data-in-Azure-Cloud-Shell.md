### Step-by-Step Tutorial: View Azure PostgreSQL Data in Azure Cloud Shell

1. **Check if `psql` is installed**
   Run the following command to check your PostgreSQL client version:

   ```bash
   psql --version
   ```

   If installed, it will show something like `psql (PostgreSQL) 12.9`.

2. **Install PostgreSQL client if not installed**
   If `psql` is not found, install it with these commands:

   ```bash
   sudo apt-get update
   sudo apt-get install postgresql-client -y
   ```

3. **Connect to your Azure PostgreSQL server**
   Use the connection string (replace with your actual values):

   ```bash
   psql "host=fwcad-dev-pg.postgres.database.azure.com port=5432 dbname=fw_cad user=fwcad sslmode=require"
   ```

   This opens the PostgreSQL interactive terminal.

4. **Check the current schema search path**
   In the `psql` prompt, run:

   ```sql
   SHOW search_path;
   ```

   This shows which schemas are searched by default.

5. **Set the schema if needed**
   If your tables are inside a specific schema like `fw_cad`, set it as the search path:

   ```sql
   SET search_path TO fw_cad;
   ```

6. **List all tables in the current search path**
   To see tables, run:

   ```sql
   \dt
   ```

   This lists all tables visible under your current schema path.

7. **View data from a specific table**
   To query and view data from a table (replace `table_name` with your table):

   ```sql
   SELECT * FROM fw_cad."table_name";
   ```

   This will show all rows from that table.

---

To exit the PostgreSQL interactive terminal (`psql`) in Azure Cloud Shell, simply type:

```sql
\q
```