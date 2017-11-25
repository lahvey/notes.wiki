## SSH Tunnel as Socks Proxy
* [Setup](https://www.linode.com/docs/networking/ssh/setting-up-an-ssh-tunnel-with-your-linode-for-safe-browsing)
* `ssh -D 1080 user@host.domain` - run the SOCKS server on local port 1080

## Squid Proxy
* [Setup](https://www.linode.com/docs/networking/squid/squid-http-proxy-ubuntu-12-04)
* "Connection Refused" - comment `http_access deny all`
* "DNS Error" - [Config DNS Server](http://www.alidns.com/setup/#linux)

### HaProxy
* not start on Ubuntu: set `ENABLED=1` in `/etc/default/haproxy`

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

### Ubuntu
```shell
apt-get install python-pip
pip install shadowsocks
vim /etc/shadowsocks.json
```
```js
{
    "server":"my_server_ip",
    "server_port":8388,
    "local_address": "127.0.0.1",
    "local_port":1080,
    "password":"mypassword",
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false
}
```
```shell
sslocal -c /etc/shadowsocks.json -d start
apt-get install polipo
vim /etc/polipo/config
```
```
proxyAddress = "0.0.0.0"
proxyPort = 8123

socksParentProxy = "127.0.0.1:1080"
socksProxyType = socks5

chunkHighMark = 50331648
objectHighMark = 16384

serverMaxSlots = 64
serverSlots = 16
serverSlots1 = 32
```
```shell
service polipo restart
apt-get install supervisor
vim /etc/supervisor/conf.d/shadowsocks.conf
```
```
[program:shadowsocks]
command=sslocal -c /etc/shadowsocks.json
autorestart=true
user=nobody
```
```shell
service supervisor start
supervisorctl reload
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