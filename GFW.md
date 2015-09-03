## PAC Script
* [gfwlist](https://github.com/gfwlist/gfwlist)
* [genpac](https://github.com/JinnLynn/genpac)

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
* [Supervisor Config](https://medium.com/@thangman22/how-to-control-your-deamon-with-supervisord-on-centos-4ec4658205bf)
```shell
$ echo_supervisord_conf > supervisord.conf
$ vim supervisord.conf
$ mv supervisord.conf /etc/
```

* supervisord.conf
```conf
:
[include]
files = /etc/supervisord.d/*.conf
:
```

```shell
$ mkdir /etc/supervisord.d/
$ vim /etc/supervisord.d/shadowsocks.conf
```

* /etc/supervisord.d/shadowsocks.conf
```conf
[program:shadowsocks] 

command=sslocal -c /etc/shadowsocks/config.json
autorestart=true
user=nobody
```

```shell
$ supervisorctl reread
$ supervisorctl add shadowsocks
```

After change /etc/shadowsocks/config.json
```shell
$ supervisorctl reload
```