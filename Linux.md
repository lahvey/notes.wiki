### SSH
```
cat ~/.ssh/id_rsa.pub | ssh root@<host> "mkdir -p ~/.ssh;cat >> ~/.ssh/authorized_keys"
```
### 查看系统版本
```shell
cat /etc/issue
cat /proc/version
cat /proc/cpuinfo
uname －a
getconf LONG_BIT
lsb_release -a
```

### 查看启动登录日志
```
* uptime
* cat /proc/uptime
$ date -d "$(awk -F. '{print $1}' /proc/uptime) second ago" +"%Y-%m-%d %H:%M:%S"
$ cat /proc/uptime| awk -F. '{run_days=$1 / 86400;run_hour=($1 % 86400)/3600;run_minute=($1 % 3600)/60;run_second=$1 % 60;printf("系统已运行：%d天%d时%d分%d秒",run_days,run_hour,run_minute,run_second)}'
* last //显示用户的登录记录
* lastlog
```

### [打包解压](http://www.haojifang.cn/linux-tar-gzip.html)
### Command
* pgrep -l node
