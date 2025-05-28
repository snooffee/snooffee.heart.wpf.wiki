#### 🔸Command:

```bash
psql -U your_username -d your_database -c "
DO \$\$ DECLARE
    r RECORD;
BEGIN
    FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = 'public') LOOP
        EXECUTE 'DROP TABLE IF EXISTS public.' || quote_ident(r.tablename) || ' CASCADE';
    END LOOP;
END \$\$;
"
```

---

### 📝 Explanation:

* `pg_tables`: system catalog view of all tables.
* `schemaname = 'public'`: target the `public` schema (change if needed).
* `DROP TABLE ... CASCADE`: also drops dependent objects like foreign keys.

---

### ✅ Option 2: Run from `psql` interactive shell

```sql
DO $$
DECLARE
    r RECORD;
BEGIN
    FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = 'public') LOOP
        EXECUTE 'DROP TABLE IF EXISTS public.' || quote_ident(r.tablename) || ' CASCADE';
    END LOOP;
END $$;
```

---

### ⚠️ Important Notes:

* This permanently deletes all tables in the schema.
* Make sure you're targeting the correct database and schema.
* Always backup your data before running destructive operations.

---
