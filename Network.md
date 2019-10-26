## Scanning network and ports

```
# find open ports on 192.168.1.1
nc -z -v 192.168.1.1 1-65535  2>&1|grep succeeded

# find hosts in network
sudo nmap -sn 192.168.1.0/24

# more detailed host scanning
sudo nmap -Pn 192.168.1.0/24
```