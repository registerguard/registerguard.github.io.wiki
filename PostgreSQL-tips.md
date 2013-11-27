To enlarge an existing column:

```sql
ALTER TABLE epd_incident ALTER COLUMN ofc TYPE varchar(200);
```
 ... where the `ofc` column had been a `varchar(35)`, now it's 200.

Also:

```sql
ALTER TABLE epd_incident ALTER COLUMN priority DROP NOT NULL;
```

Also:

```sql
ALTER TABLE epd_incident ALTER COLUMN pd_id TYPE bigint;
```