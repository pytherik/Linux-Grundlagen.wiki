# debian 11 CLI Installation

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

## Installation von der Kommandozeile

System updaten
```
# apt-get update && apt-get upgrade
```
Netzwerk-Software installieren
```
# apt-get install net-tools iptables openssh-server vim
```

## Konfigurationsdateien

in **/etc/network/interfaces** mit nano oder vim 
```
# This file describes the network interfaces available on your system
.
.
.
-> am Ende folgende Zeilen einfügen:
auto eth1
iface eth1 inet static
  address 10.210.210.254
  netmask 255.255.255.0
```
speichern (nano: ctl o - enter - ctl x - enter)

in **/etc/ssh/sshd_config**

```
unter der Zeile
#PermitRootLogin prohibit-password
PermitRootLogin yes                 <--- einfügen und speichern, dann:

# systemctl restart sshd
```
in **/etc/sysctl.conf**
```
#net.ipv4.ip_forward=1  <--- '#' wegmachen und speichern, dann:

# init 6 (oder reboot)
```

## Problembehandlung

- es wird versucht, von CD-Rom zu installieren:
  - in `/etc/apt/sources.list` die Zeile 
  - `deb cdrom: [Debian GNU/Linux ....` mit # auskommentieren
  
