# Hyper-V Installation der Betriebssysteme

- debian 11 CLI
- rockylinux 9 CLI
- Linux Mint Cinnamon


Aktionen: 
Neu -> Virtueller Computer...

```
Name OS         ebdeb                   ebroc                   Cinnamon
Generation      2                       2                       2
RAM             2048MB                  2048MB                  4096MB
Verbindung 1    V-Switch-External       V-Switch-External       V-Switch-External
           2    LinuxNetwork(s.u.)      -                       -
Festplatte      8GB                     8GB                     50GB
```

In 'Manager für virtuelle Switches' 
- neuen virtuellen Switch erstellen: 'Intern'
- Name: 'LinuxNetwork'

In Einstellungen (rechte Maustaste auf Virtuellen Computer)
```
Nur debian:
Hardware hinzufügen -> Netzwerkkarte -> Virtueller Switch: LinuxNetwork
```
```
alle:
Firmware -> Festplatte eins nach oben
Sicherheit -> Sicheren Start aktivieren: nein (Häkchen raus)
Prozessor -> Anzahl virt. Prozessoren: 2 (Cinnamon: 4)
Prüfpunkte -> Prüfpunkete aktivieren: nein
```
```
nur Cinnamon
Integrationsdienste -> Gastdienste: ja
```
### Nach der Installation

- LinuxMint und rockylinux 
  - in Einstellungen 'Netzwerkkarte' auf 'LinuxNetwork' ändern



