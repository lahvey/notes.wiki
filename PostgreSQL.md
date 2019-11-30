# PostgreSQL

## CentOS 6/PostgreSQL 9.4
* http://www.postgresql.org/download/
```shell
$ yum install postgresql94-server postgresql94-contrib
$ service postgresql-9.4 initdb
$ chkconfig postgresql-9.4 on
```

- `/var/lib/pgsql/9.4/data/postgresql.conf`
```ini
listen_addresses = '*'
log_directory = 'pg_log'
log_filename = 'postgresql-%a.log'
```

## CentOS 7/PostgreSQL 9.6
- [Install](https://www.linode.com/docs/databases/postgresql/how-to-install-postgresql-relational-databases-on-centos-7/)
- Secure Local Access: `sudo vim /var/lib/pgsql/9.6/data/pg_hba.conf`
```
host    all             all             127.0.0.1/32            md5
host    all             all             all                     md5
```
- `sudo systemctl restart postgresql-9.6`
- `sudo su - postgres`
- `psql -U postgres`
- postgres=# `\conninfo`
- postgres=# `\du` # List of roles
- postgres=# `CREATE ROLE <user> WITH SUPERUSER CREATEDB CREATEROLE LOGIN ENCRYPTED PASSWORD 'pass';`
- postgres=# `CREATE ROLE <user> WITH CREATEDB LOGIN ENCRYPTED PASSWORD 'pass';`

## Configuration
- [How To Use Roles and Manage Grant Permissions in PostgreSQL on a VPS](https://www.digitalocean.com/community/tutorials/how-to-use-roles-and-manage-grant-permissions-in-postgresql-on-a-vps--2)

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

## Ubuntu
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
* [EnterpriseDb OSX PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload) for upgrade & extension install
* `/Library/PostgreSQL/9.4/data/pg_hba.conf`
```sql
select name, setting from pg_settings where name = 'data_directory'
```
```shell
$ cd /Library/PostgreSQL/9.4/bin/
$ sudo -u postgres /Library/PostgreSQL/9.4/bin/pg_ctl start -D "/Library/PostgreSQL/9.4/data"
```

## [Snippet](https://gist.github.com/lahvey/a510e777b9ec92b6463bc9f2faa61a7b)

### Backup & Restore

Mac DB Dump & Restore: `xzcat data.xz | /Library/PostgreSQL/9.4/bin/psql -U USER -d DB_NAME`

```bash
$ pg_restore -Fc -d DB_NAME -h 127.0.0.1 -U USER -O /tmp/db.backup # use -O to ignore role mismatch
```
Recommend `pg_dumpall`

See: 
* http://postgresguide.com/utilities/backup-restore.html
* https://www.opsdash.com/blog/postgresql-backup-restore.html

## Issue
* `psql: FATAL:  no pg_hba.conf entry for host "[local]", user "root", database "DB_NAME", SSL off`, Most of the time the db user should be specified, such as `psql -U postgres`, otherwise add `local all all trust` to pg_hba.conf and restart.