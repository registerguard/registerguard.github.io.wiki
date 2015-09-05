```bash
$ psql postgres
```
logs you into PostgreSQL as `postgres` user.

```sql
CREATE DATABASE foo;
```
since we already have a user, we can skip the [user creation business](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-django-application-on-ubuntu-14-04) and just grant the privileges:
```sql
GRANT ALL PRIVILEGES ON DATABASE foo TO django;
\q
```