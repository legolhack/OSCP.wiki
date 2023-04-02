# Enumeration 

## # nmap
nmap -sC -sT -A <>
nmap -sS <>
nmap -p <> --script=<nom du script>
nmap -Pn <> forcer le scan meme si la cible ne réponds pas au Ping.

## Enum4linux



# Shell
## # Shell with Python
python3 -c "import pty; pty.spawn('/bin/bash')"
