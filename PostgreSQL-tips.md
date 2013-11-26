To enlarge an existing column:

```sql
ALTER TABLE epd_incident ALTER COLUMN ofc TYPE varchar(125);
```
 ... where the `ofc` column had been a `varchar(35)`, now it's 125.