## Shadowsocks
* Mac version does not support config.json, use `Scan QR Code` instead.

## [Privoxy](http://www.privoxy.org/)
### Mac
* Socks5 Proxy -> HTTP Proxy
* `sudo /Applications/Privoxy/startPrivoxy.sh`
* Set Browser Proxy `(default)HTTP:127.0.0.1:8118`
* View [config page](http://config.privoxy.org/show-status)
* Set config `sudo vim /usr/local/etc/privoxy/config`
```conf
#listen-address  127.0.0.1:8118
listen-address  :8118
forward-socks5 / 127.0.0.1:1080 .
# enable-edit-actions 1
```

### CentOS 
```shell
$ pip install shadowsocks
$ easy_install supervisor
$ yum install -y privoxy 
# /etc/privoxy/config
```