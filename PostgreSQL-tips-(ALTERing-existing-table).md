To **enlarge an existing column**:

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

To **add columns to an existing table** (this avoids having to do the `dumpdata`, make change(s), `loaddata` routine):

```sql
BEGIN;
ALTER TABLE turin_image 
    ADD "cms_picture_id" int,
    ADD "priority_id" int,
    ADD "fileheader_id" int;
COMMIT;
```

The above creates what adding

```python
    cms_picture_id = models.IntegerField(null=True, blank=True)
    priority_id = models.IntegerField(null=True, blank=True)
    fileheader_id = models.IntegerField(null=True, blank=True)
```

to the `model.py` would do (and you have to add the above to the `model.py` to keep the ORM happy).

Also, to add a column and make it `NOT NULL`, you have to do it in two steps; add the column, then modify it:

```sql
projects=> BEGIN;
BEGIN
projects=> ALTER TABLE django_obit_desk2_obituary ADD "print_date_format" boolean;
ALTER TABLE
projects=> ALTER TABLE django_obit_desk2_obituary ALTER COLUMN obituary_in_system SET NOT NULL;
ALTER TABLE
projects=> COMMIT;
COMMIT
projects=> 
```