## Remove
```bash
sudo apt-get remove --purge mysql*
sudo apt-get purge mysql*
sudo apt-get autoremove
sudo apt-get autoclean
sudo apt-get install mysql-server
sudo rm -rf /var/log/mysql
sudo rm -rf /etc/mysql
# sudo rm -rf /var/lib/mysql
```

## Install
- https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04

## Change Data Directory
- https://www.digitalocean.com/community/tutorials/how-to-move-a-mysql-data-directory-to-a-new-location-on-ubuntu-16-04
- `sudo vim /etc/mysql/my.cnf`
```conf
!includedir /etc/mysql/conf.d/
!includedir /etc/mysql/mysql.conf.d/

[mysqld]
datadir         = /data/mysql
```
- `sudo vim /etc/apparmor.d/tunables/alias`
```conf
alias /var/lib/mysql/ -> /data/mysql/,
```
- `sudo service apparmor restart`