* Add turso to your ssh config and use a port for forwarding 
 The ssh config should look like this:
```
Host turso
  Hostname turso.cs.helsinki.fi
  ProxyCommand /usr/bin/nc --proxy-type socks5 --proxy 127.0.0.1:PORT %h %p
  User USERNAME
```
Pick a PORT number and use you USERNAME

* Log into hawk using ssh -R PORT hawkUser@hawk-loginXX.hww.hlrs.de


