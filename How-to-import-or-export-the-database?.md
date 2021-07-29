First of all, to perform an import, it is necessary to create the database:
```sql
CREATE DATABASE gamemode;
```
Then **import** the test database with this command:
```bash
mysql -h localhost -u username -p gamemode < gamemode.sql
```
If you want to delete the content of the tables, use this:
```sql
DELETE FROM vips;
DELETE FROM admins;
DELETE FROM players;
```
To **export** the database use this command to get a backup:
```bash
mysqldump -h localhost -u username -p --routines gamemode > gamemode.sql
```