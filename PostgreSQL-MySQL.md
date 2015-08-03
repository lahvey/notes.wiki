# PostgreSQL
## Install
* http://www.postgresql.org/download/
```shell
$ yum install postgresql94-server postgresql94-contrib
$ service postgresql-9.4 initdb
$ chkconfig postgresql-9.4 on
```
## Configuration
```shell
$ sudo -u postgres psql
$ su -u postgres
# psql
# show all;
# show listen_addresses;
# show config_file;
# show hba_file;
```
```
# /var/lib/pgsql/9.4/data/postgresql.conf
listen_addresses = '*'
log_directory = 'pg_log'
log_filename = 'postgresql-%a.log'
```
```
# /var/lib/pgsql/9.4/data/pg_hba.conf
host    all             all             127.0.0.1/32            md5
host    all             all             all                     md5
```
## Operation
```shell
$ service postgresql-9.4 start
```
