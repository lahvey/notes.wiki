
### 常用命令
* sudo lsof -i TCP:80 // [Who is listening on a given TCP port on Mac OS X?](http://stackoverflow.com/questions/4421633/who-is-listening-on-a-given-tcp-port-on-mac-os-x)
* scp local_file root@192.168.0.100:folder
* scp -r local_folder root@ip:folder
* mkdir path && cd $_
* 显示隐藏文件：defaults write com.apple.finder AppleShowAllFiles -bool true/false
* ALL_PROXY=socks5://127.0.0.1:1080 sudo brew update

### [快捷键](http://www.danrodney.com/mac/)
* Delete =删除光标前一个字符；
* Fn+Delete=删除光标后一个字符；
* Fn+L/R = Page Top/Bottom
* Fn+U/D = Page Up/Down
* Option+Delete=删除光标之前的一个单词（英文有效）；
* Command+Delete=删除光标之前整行内容；
* Command+Delete选中文件=删除掉该文件；
* Shift+Command+Delete = 清空回收站；
* Command+L/R = Home/End
* Command+M = 最小化当前窗口
* Command+Option+M = 最小化当前应用程序所有窗口
* Option+Click on green icon = 最大化当前窗口
* ⌥ + ⇧ + Click on green icon = 最大化Chrome窗口
* Command+H = 隐藏当前应用程序所有窗口
* Command+Option+H = 隐藏除当前应用程序之外所有程序窗口
* Command+Option+M+H = 隐藏所有应用程序窗口

### 常用目录位置
* Lib: /usr/local/lib
* Nginx: /usr/local/opt/nginx/bin/nginx
* Ngnix.config: /usr/local/etc/nginx/nginx.conf
* Nginx.logs: /usr/local/opt/nginx/logs/

### Terminal
* Profile->Advanced->Set locale environment variables on startup
```
选中时：ssh显示中文乱码
未选时：本地不能输入中文
注意：需要开启新Tab或窗口才能生效
```
* .bash_profile优先，忽略.bashrc和.profile，参考[bash](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/bash.1.html)
或者在.bash_profile中添加：
```shell
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi
if [ -f ~/.profile ]; then
    . ~/.profile
fi
```
* Get file path: Drag and drop the file to Terminal. (Mac is designed for consumer environment but for work)

### Push
```shell
$ curl -d '{"aps":{"alert":"Hi!","sound":"default"}}' --cert <your_cert.pem>:<password> -H "apns-priority:10" -H "apns-topic:<bundle_id>" --http2 https://api.development.push.apple.com/3/device/<device_token>
```
* [Using cURL with HTTP/2 on Mac OS X](https://simonecarletti.com/blog/2016/01/http2-curl-macosx/)