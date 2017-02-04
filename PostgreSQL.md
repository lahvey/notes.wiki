# PostgreSQL
## Install
* CentOS 6/PostgreSQL 9.4
* http://www.postgresql.org/download/
```shell
$ yum install postgresql94-server postgresql94-contrib
$ service postgresql-9.4 initdb
$ chkconfig postgresql-9.4 on
```
## Configuration
```shell
$ sudo -u postgres psql postgres
# \password
$ sudo -u postgres psql
# \password postgres
$ su - postgres
# psql
# ALTER USER postgres WITH PASSWORD 'postgres';
# show all;
# show listen_addresses;
# show config_file;
# show hba_file;
# select * from pg_shadow;
```
* http://suite.opengeo.org/docs/latest/dataadmin/pgGettingStarted/firstconnect.html

### CentOS
```
# /var/lib/pgsql/9.4/data/postgresql.conf
listen_addresses = '*'
log_directory = 'pg_log'
log_filename = 'postgresql-%a.log'
```
### Ubuntu
* config - `/etc/postgresql/9.4/main/postgresql.conf`
* data - `/var/lib/postgresql/9.4/main`
* locale - `en_US.UTF-8`
* port - `5432`
```shell
data_directory = '/var/lib/postgresql/9.4/main'
listen_addresses = '*'
logging_collector = on
log_directory = 'pg_log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
```
* [pg_hba.conf](http://www.postgresql.org/docs/9.4/interactive/auth-pg-hba-conf.html)
* [CIDR/Netmask](https://www.ultratools.com/tools/netMask)
```shell
# /etc/postgresql/9.4/main/pg_hba.conf
host    all             all             127.0.0.1/32            md5
host    all             all             all                     md5
```

## Operation
```shell
$ service postgresql-9.4 start
$ service postgresql start (Ubuntu)
```

## Mac
* `/Library/PostgreSQL/9.4/data/pg_hba.conf`
```sql
select name, setting from pg_settings where name = 'data_directory'
```
```shell
$ cd /Library/PostgreSQL/9.4/bin/
$ sudo -u postgres /Library/PostgreSQL/9.4/bin/pg_ctl start -D "/Library/PostgreSQL/9.4/data"
```

## Query
### Select ARRAY of JSONB 
`{field:[{value: 30}]}`
```sql
select * from table as t, jsonb_array_elements(t.field) as f where f->>'value' <= '10';
```
see [StackOverflow](http://stackoverflow.com/questions/22736742/query-for-array-elements-inside-json-type)

### Batch change owner
```sql
REASSIGN OWNED BY old_role [, ...] TO new_role`;
```
```bash
$ export PGPASSWORD=<postgres password>
$ for tbl in `psql -U postgres -qAt -c "select tablename from pg_tables where schemaname = 'public';" DB_NAME` ; do psql -U postgres -c "alter table \"$tbl\" owner to NEW_OWNER" DB_NAME ; done
```
see [StackOverflow](http://stackoverflow.com/questions/1348126/modify-owner-on-all-tables-simultaneously-in-postgresql)

### Copy DB
```
CREATE DATABASE <NEW_DB> WITH TEMPLATE "<OLD_DB>" OWNER <OWNER>;
```
see [StackOverflow](http://stackoverflow.com/questions/876522/creating-a-copy-of-a-database-in-postgresql)

Mac DB Dump & Restore: `xzcat data.xz | /Library/PostgreSQL/9.4/bin/psql -U USER -d DB_NAME`

```bash
$ pg_restore -Fc -d DB_NAME -h 127.0.0.1 -U USER -O /tmp/db.backup # use -O to ignore role mismatch
```

Backup & Restore: http://postgresguide.com/utilities/backup-restore.html

### Select from json
```sql
SELECT * FROM public."TABLE_NAME" WHERE (json->>'attr') is null LIMIT 1;
```

## Issue
* `psql: FATAL:  no pg_hba.conf entry for host "[local]", user "root", database "DB_NAME", SSL off`, Most of the time the db user should be specified, such as `psql -U postgres`, otherwise add `local all all trust` to pg_hba.conf and restart.