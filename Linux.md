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
### [打包解压](http://www.haojifang.cn/linux-tar-gzip.html)
### Command
* pgrep -l node