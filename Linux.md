### GFW
* `ALL_PROXY=socks5://127.0.0.1:1080 <command>`
* `HTTP_PROXY=http://server:port <command>`
* `export http_proxy=http://your.proxy.server:port && <command>`

Forward local proxy to server:
- `ssh -R 7890:localhost:7890 user@server`

On server:
- `curl --socks5 127.0.0.1:7890 https://google.com`

### Ubuntu
* [Initial Server Setup with Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)
* [How To Install Nginx on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)
* [How To Install Linux, Apache, MySQL, PHP (LAMP) stack on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04)

### SSH
[Best Practice](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)
```
# Option 1
$ cat ~/.ssh/id_rsa.pub | ssh root@<host> "mkdir -p ~/.ssh;cat >> ~/.ssh/authorized_keys"

# Option 2
$ brew install ssh-copy-id # For Mac
$ ssh-copy-id demo@SERVER_IP_ADDRESS
```
```
$ chmod 700 ~/.ssh
$ chmod 600 ~/.ssh/authorized_keys
```

[SSH Tunnel](https://segmentfault.com/a/1190000002718360) 
[ssh-tunnel](http://superuser.com/questions/588591/how-to-make-ssh-tunnel-open-to-public) 
[Reverse Tunnelling](http://askubuntu.com/questions/50064/reverse-port-tunnelling) 
[SSH Tunneling](http://unix.stackexchange.com/questions/46235/how-does-reverse-ssh-tunneling-work) 
```
root@server:~$ vim /etc/ssh/sshd_config
GatewayPorts yes
root@server:~$ sudo reload ssh
name@client:~$ ssh -fCNR 2222:localhost:22 root@<server>
// root@server:~$ ssh -fCNL *:12222:localhost:2222 localhost
me@local:~$ ssh -p 2222 name@<server>
```

* Keep Alive on client (`~/.ssh/config`)
```
Host *
ServerAliveInterval 60
```
See: https://yq.aliyun.com/articles/86380

### [SSL](https://certbot.eff.org/#ubuntutrusty-nginx)
* `sudo certbot --nginx`
* `sudo certbot renew --dry-run`
* `sudo certbot --authenticator webroot --installer nginx` # Only for manually change webroot
* [Multiple SSL domains on the same IP](https://serverfault.com/questions/109800/multiple-ssl-domains-on-the-same-ip-address-and-same-port)
* `openssl s_client -connect <HOST>:443` - show SSL handshake
* Clear Chrome SSL Cache is not supported.
* Remove Nginx SSL Certs & Stop Nginx & Start Nginx Should Clear The Cache.
* [Server Name Indication(SNI)](http://nginx.org/en/docs/http/configuring_https_servers.html#sni) is used for server name resolve with SSL.
* [ssl_session_cache](http://nginx.org/en/docs/http/configuring_https_servers.html#optimization)

### Show System Version
* `cat /etc/redhat-release` #CentOS
* `cat /etc/issue`
* **`cat /proc/version`**
* `cat /proc/cpuinfo`
* `file /sbin/init` #32bit/64bit
* **`uname -a`** or **`uname -sr`**
* `getconf LONG_BIT`
* **`lsb_release -a`**

### System Upgrade
* `sudo apt-get update && sudo apt-get install linux-image-generic`
* ✔ `sudo apt-get update && sudo apt-get install linux-generic` [askubuntu.com](https://askubuntu.com/questions/860695/how-to-upgrade-just-the-kernel)
* [Update kernel](https://www.cyberciti.biz/faq/installing-latest-stable-mainline-linux-kernel-on-ubuntu-with-apt-get/)
* `sudo apt-get update && sudo apt-get upgrade`
* ✔ `sudo apt-get update && sudo apt-get dist-upgrade` [askubuntu.com](https://askubuntu.com/questions/222348/what-does-sudo-apt-get-update-do)

### Software Upgrade
* `sudo add-apt-repository ppa:jonathonf/aria2`
* `sudo apt-get update`
* `sudo apt-get install aria2`
* `sudo add-apt-repository --remove -y ppa:ondrej/php`
* `sudo apt update`

Fix security issues:
* `sudo apt-cache search ntp`
* `sudo apt-get install --reinstall ntp`

### Boot log
* `uptime`
* `cat /proc/uptime`
$ `date -d "$(awk -F. '{print $1}' /proc/uptime) second ago" +"%Y-%m-%d %H:%M:%S"`
$ `cat /proc/uptime| awk -F. '{run_days=$1 / 86400;run_hour=($1 % 86400)/3600;run_minute=($1 % 3600)/60;run_second=$1 % 60;printf("系统已运行：%d天%d时%d分%d秒",run_days,run_hour,run_minute,run_second)}'`
* `last` // show login logs
* `lastlog`
* `tune2fs -l /dev/sb1*  | grep 'Filesystem created:'` // system files created time

### linux logs
* `/var/log/message` 系统启动后的信息和错误日志，是Red Hat Linux中最常用的日志之一
* `/var/log/secure` 与安全相关的日志信息
* `/var/log/maillog` 与邮件相关的日志信息
* `/var/log/cron` 与定时任务相关的日志信息
* `/var/log/spooler` 与UUCP和news设备相关的日志信息
* `/var/log/boot.log` 守护进程启动和停止相关的日志消息
* `/var/log/wtmp` 该日志文件永久记录每个用户登录、注销及系统的启动、停机的事件

### Cron
* `grep CRON /var/log/syslog`
* `crontab -e`
```
# set path for command used in script
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/5 * * * * /home/lahvey/script.sh >> /home/lahvey/cron.log 2>&1
```

### [zip/unzip](http://www.haojifang.cn/linux-tar-gzip.html)
* zip - `tar -zcvf /tmp/etc.tar.gz /etc`
* unzip - `tar -zxvf /tmp/etc.tar.gz`

### Commands
* `openssl rand -hex 32` # random hex string
* `pgrep -l node`
* `ps auxf | grep nginx`
* `lsof -p <pid>` # list open files
* `rsync -a src/ dst/` & `rm -rf src/`
* `for i in {1..100}; do echo "Hello Linux Terminal"; done`
* `ss -nlt | grep 5432`
* `apt-get install ncdu` # list folder size

### Command Line Shortcuts
* `Ctrl+A` - `😄cmd opts`
* `Ctrl+E` - `cmd opts😄`
* `Move+F` - `cmd ▶opts▶` (Terminal->Preferences->Profiles->Keyboard->Use Option as Meta Key)
* `Move+B` - `cmd ◀opts◀` ([More](http://stackoverflow.com/questions/657130/fastest-ways-to-move-the-cursor-on-a-terminal-command-line))

### HTTP Request
* [wget](https://gist.github.com/lahvey/2a905183c117e67555bed55758339493)
* `curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz"}' http://localhost:3000/api/login`

### Test Remote Port
* `nc -w 10 <host> <port> && echo ok || echo no`
* `telnet <host> <port>`

### Nginx
* CentOS - yum install http://nginx.org/packages/mainline/centos/6/x86_64/RPMS/nginx-1.9.2-1.el6.ngx.x86_64.rpm
* index.html not work - check error log `/var/log/nginx/error.log` if there are [permission errors](http://stackoverflow.com/questions/25774999/nginx-stat-failed-13-permission-denied): `*1 stat() "/root/public/" failed (13: Permission denied)`
  * `chmod o+x /home`
  * `chmod o+x /home/user`
  * `chmod o+x /home/user/www/...`
* directory index of "/home/public/" is forbidden - [try_files](https://gist.github.com/lahvey/ffe269d7192e7a0061c4) works differently with Ubuntu, it tries $uri/ as listing directory instead of tring index files if no index files found. So should remove $uri/ if not needed.
* [Nginx WebSocket Proxy](https://github.com/nicokaiser/nginx-websocket-proxy)
* [Nginx Install on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)
* [Nginx Upgrade on Ubuntu](https://leftshift.io/upgrading-nginx-to-the-latest-version-on-ubuntu-servers)
* [Nginx configuration for Mac OS X with Homebrew, using sites-enabled directory.](https://gist.github.com/jimothyGator/5436538)
* If browser forces subdomain to use https, add `add_header Strict-Transport-Security: max-age=31536000` or remove `includeSubdomains` in the top level ssl config, see [HTTP Strict Transport Security Cheat Sheet](https://www.owasp.org/index.php/HTTP_Strict_Transport_Security_Cheat_Sheet), [Server side solution to stop redirect from http to https in Chrome](https://www.erol.name/server-side-solution-stop-redirect-http-https-chrome/). Go to `chrome://net-internals/#hsts` to remove HSTS cache

### VMware
- Expand Logical Volume disk storage: https://packetpushers.net/ubuntu-extend-your-default-lvm-space/
```sh
cfdisk -> Free space -> Resize -> Write
pvresize /dev/sda3
pvdisplay
vgdisplay
lvdisplay
lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
lvdisplay 
df -h
resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
```

### CentOS
* Java upgrade - [Java7](http://tecadmin.net/steps-to-install-java-on-centos-5-6-or-rhel-5-6/)
* Python Install - [Python 2.7](https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4)/[setuptools](https://pypi.python.org/pypi/setuptools)
* [How To Create a Sudo User on CentOS ](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-centos-quickstart)
* [How To Edit the Sudoers File on Ubuntu and CentOS](https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos)