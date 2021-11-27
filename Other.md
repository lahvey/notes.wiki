### 敏感词库
* https://github.com/bobauto/ouch-words-cn
* https://github.com/observerss/textfilter
* http://notice.zuitu.com/static/filter/blackword.txt
* https://gist.github.com/feng92f/2849163
* http://www.67960.com/

### Java
* [Install on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get)

### m3u8
* `http_proxy=http://127.0.0.1:8080 ffmpeg -i https://www.example.com/list.m3u8 list.mp4`

### 局域网
* 网络间歇性中断的首要原因：**IP地址冲突**

### 端口
* 如果一定范围的端口都不能使用，查看：`netsh int ipv4 show excludedportrange protocol=tcp`，参考：[WSL2, Hyper-V & Reserved Ports](https://hungyi.net/posts/wsl2-reserved-ports/)，以管理员身份执行`net stop winnat`释放 