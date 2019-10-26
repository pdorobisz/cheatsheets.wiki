## Scanning open ports

```
nc -z -v 192.168.1.254 1-65535  2>&1|grep succeeded
```