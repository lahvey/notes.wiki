1. DNS resolve becomes very slow after using Tunnelblick to set OpenVPN.

> scutil --dns

    DNS configuration

    resolver #1
      search domain[0] : openvpn
      nameserver[0] : 10.211.254.254
      nameserver[1] : 8.8.8.8
      flags    : Request A records
      reach    : Reachable

    DNS configuration (for scoped queries)

    resolver #1
      search domain[0] : openvpn
      nameserver[0] : 10.211.254.254
      nameserver[1] : 8.8.8.8
      if_index : 4 (en0)
      flags    : Scoped, Request A records
      reach    : Reachable

So DNS lookup first tries domain openvpn with 10.211.254.254 but it can't be reached.

Diagnostic with the following commands.
* scutil --dns | grep nameserver\[[0-9]*\]
* dig ns www.baidu.com
* dscacheutil -flushcache
* traceroute www.baidu.com
* cat /etc/resolv.conf

Solution: Set DNS server manually and renew DHCP lease.
For more reasons, see 
> /Applications/Tunnelblick.app/Contents/Resources/client.up.tunnelblick.sh 
> /Applications/Tunnelblick.app/Contents/Resources/client.down.tunnelblick.sh