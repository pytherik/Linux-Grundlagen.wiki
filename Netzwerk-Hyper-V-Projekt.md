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

# debian Installation

- Auswahlmenü 'Install' (nicht 'Graphical Install')
- Sprache: German
- Land oder Gebiet: Deutschland
- Tastatur: Deutsch
- Rechnername: ebdeb70
- Domain-Name: freilassen
- Root-Passwort: setzen
- Vollständigen Namen eingeben
- Benutzername editierbar
- Benutzer-Passwort: setzen (kann Root-Passwort sein)
- Partitionierungsmethode: Geführt - vollständige Festplatte verwenden
- Festplatte wählen: enter
- Partitionierungsschema: Alle Dateien auf eine Partition
- Prtitionierung beenden und Änderungen übernehmen: enter
- Änderungen auf die Festplatte schreiben: ja
- Weiteres Installationsmedium einlesen: nein
- Einen Netzwerkspiegel verwenden: ja -> Deutschland -> deb.debian.org
- HTTP-Proxy-Daten: leerlassen
- An der Paketverwendungserfassung teilnehmen: nö
- Welche Software soll installiert werden?
  - die Sternchen aus 'Debian desktop environment' und '... GNOME' entfernen
  - !! nicht 'enter' drücken, nur Pfeil, Tab und Leertasten verwenden !!
  - Sternchen bei 'SSH server' setzen
  - Sternchen bei 'Standard-Systemwerkzeuge' drinlassen
  - jetzt 'enter'

# rockylinux Installation


