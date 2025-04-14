check open ports (in the format for nmap grafana)

```bash
nmap -p- -Pn -T4 -sV --min-rate=1111 --max-retries 1 --max-scan-delay 20 --defeat-rst-ratelimit --open --script=http-title,ssl-cert -iL IP_alive.txt -oN tcp_all_open.log -oX tcp_all_open.xml
```