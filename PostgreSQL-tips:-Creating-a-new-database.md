```bash
$ psql postgres
```
logs you into PostgreSQL as `postgres` user.

```sql
CREATE DATABASE foo;
```
since we already have a user, we can skip the user creation business and just grant the privileges:
```sql
GRANT ALL PRIVILEGES ON DATABASE foo TO django;
\q
```