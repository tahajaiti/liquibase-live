

---
## **1. Update Database**

Applies all pending changesets to your database.

```bash
mvn liquibase:update
```

---

## **2. Rollback Changes**

Undo applied changesets.

- Rollback the last N changesets:


```bash
mvn liquibase:rollback -Dliquibase.rollbackCount=1
```

- Rollback to a specific tag:


```bash
mvn liquibase:rollback -Dliquibase.rollbackTag=v1.0
```

- Rollback to a specific date/time:


```bash
mvn liquibase:rollbackToDate -Dliquibase.rollbackDate=2025-11-05T10:00:00
```

---

## **3. Check Pending Changes**

Shows which changesets **haven’t been applied yet**.

```bash
mvn liquibase:status
```

---

## **4. View Database History**

Shows all changesets that have been applied to the database.

```bash
mvn liquibase:history
```

---

## **5. Clear Checksums**

Recalculates checksums for all changesets.  
Useful if you edited a previously applied changeset.

```bash
mvn liquibase:clearCheckSums
```

---

## **6. Generate Changelog**

Create a new changelog from an existing database schema.

```bash
mvn liquibase:generateChangeLog
```

---

## **7. Compare Databases (Diff)**

Compare two databases or your DB vs reference schema.

```bash
mvn liquibase:diff
```

Generate a changelog to sync differences:

```bash
mvn liquibase:diffChangeLog
```

---

## **8. Generate SQL Without Applying**

- Generate SQL for pending updates:


```bash
mvn liquibase:updateSQL
```

- Generate SQL for rolling back changes:


```bash
mvn liquibase:rollbackSQL -Dliquibase.rollbackCount=1
```

---

## **9. Validate Changelogs**

Checks all changelogs for syntax errors, duplicate IDs, or missing rollbacks.

```bash
mvn liquibase:validate
```