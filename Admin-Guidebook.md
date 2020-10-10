```
apt install mc net-tools apt-transport-https aptitude wget ca-certificates curl git vlan htop ssh nano sudo dirmngr software-properties-common nfs-common cifs-utils samba-client
```

* mc - midnight commander | správce souborů
* net-tools - starší nástroj, který zahrnuje příkazy jako **ifconfig**
* apt-transport-https - 
* aptitude - poskytuje rozšířenější možnosti, než **apt**
* wget - stahování webu
* ca-certificates - slouží jako doplněk ke GITu, jinak neumožní stahovat, neboť nemá důvěru k ověřeným SSL
* curl - podobné jako **wget**
* git - stahování z GitHubu
* vlan - doplně pro zavedení VLAN
* htop - monitorovací nástroj
* ssh - OpenSSH pro "vzdálenou správu"
* nano - editor textu
* dirmngr a software-properties-common - přidávání PPA pro Ubuntu

## Automatické dokončování příkazů

```
apt install bash-completion && . /etc/bash_completion && echo . /etc/bash_completion >> .bashrc
```

## echo

```
echo #CoChcemeVlozit > soubor.txt
```

  - přepíše soubor a vloží pouze #

```
echo #CoChcemeVlozit >> soubor.txt
```

  - vloží # na konec souboru

## uzitecne prikazy

Zobraz uživatele

```
cat /etc/passwd
```

Zobraz pouze uživatele, bez dalších informací (jako UID apod.)

```
awk -F':' '{ print $1}' /etc/passwd
```