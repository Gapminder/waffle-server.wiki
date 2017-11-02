## List of available tools inside docker images

- [Htop](http://hisham.hm/htop/) - interactive process viewer
- Net-tools - A collection of programs that form the base set of networking distribution for the Linux operating system. This package includes arp, hostname, ifconfig, ipmaddr, iptunnel, mii-tool, nameif, netstat, plipconfig, rarp, route and slattach.
- [Nano](https://www.nano-editor.org/)
- [Lsof](https://en.wikipedia.org/wiki/Lsof)
- Df, Du

#### Examples of usage

###### Htop 
```bash
$ htop
```

###### Net-tools (netstat)

To see what ports are open, run command
```bash
$ netstat -nal
```
and check on TCP and UDP ports in the listing. To see what processes are bound to what ports, run as root
```bash
$ netstat -nalp
```
Active Internet connections (w/o servers)
```bash
$ netstat -A inet –program
$ netstat -l -a
```
Active Internet connections (servers and established)
```bash
$ netstat -l -a
```

###### Nano 
```bash
$ nano
```

###### Lsof 
```bash
$ lsof -i
$ lsof -i :{PORT}
```