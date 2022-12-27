# Hyper-V Installation der Betriebssysteme

- debian 11 CLI
- rockylinux 9 CLI
- Linux Mint Cinnamon


Aktionen: 
Neu -> Virtueller Computer...

```
Name        ebdeb, ebroc         Cinnamon
Generation  2                    2
RAM         2048MB               4096MB
Verbindung  V-Switch-External    V-Switch-External
Festplatte  8GB                  50GB
```

In 'Manager für virtuelle Switches' 
- neuen virtuellen Switch erstellen: 'Intern'
- Name: 'LinuxNetwork'

In Einstellungen (rechte Maustaste auf Virtuellen Computer)
```
Nur debian:
Hardware hinzufügen -> Netzwerkkarte -> Virtueller Switch: LunxNetwork
```
```
alle:
Firmware -> Festplatte eins nach oben
Sicherheit -> Sicheren Start aktivieren: nein (Häkchen raus)
Prozessor -> Anzahl virt. Prozessoren: 2
Prüfpunkte -> Prüfpunkete aktivieren: nein
```
```
nur Cinnamon
Integrationsdienste -> Gastdienste: ja
```


# rockylinux Installation


