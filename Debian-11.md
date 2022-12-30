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

#### System aktualisieren
```
# apt-get update && apt-get upgrade
```
#### Netzwerk-Software installieren
```
# apt-get install net-tools iptables openssh-server vim
```

## Konfigurationsdateien 
> Zeilennummern können abweichen!

### Gateway IP für internes Netz

in **/etc/network/interfaces** mit nano oder vim 
```
1# This file describes the network interfaces available on your system
.
.
.
15
16 auto eth1                   <--- am Dateiende einfügen
17 iface eth1 inet static                .
18     address 10.210.210.254            .
19     netmask 255.255.255.0             .
--> speichern (nano: ctl o - enter - ctl x - enter)

# ifup eth1                    <--- Interface hochfahren ohne Neustart
```


### Enable forwarding
 
in **/etc/sysctl.conf**
```
28 #net.ipv4.ip_forward=1      <--- '#' wegmachen und speichern, dann:

# sysctl net.ipv4.ip_forward=1 <--- aktiviert forwarding
# init 6 (oder reboot)         <--- oder 
```
### IP Adressen Maskieren
**Datei /etc/rc.local erstellen**
```
1 #! /bin/bash
2 iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```
```
# chmod +x /etc/rc.local       <--- Datei ausführbar machen
# init 6                       <--- Neustart
# iptables -t nat -L -v        <--- zum Anzeigen
```
### Root-Login per SSH erlauben

in **/etc/ssh/sshd_config**

```
unter der Zeile

34 #PermitRootLogin prohibit-password
35 PermitRootLogin yes         <--- einfügen und speichern, dann:

# systemctl restart sshd
```

## Problembehandlung

- es wird versucht, von CD-Rom zu installieren:
  - in `/etc/apt/sources.list` die Zeile 
  - `deb cdrom: [Debian GNU/Linux ....` mit # auskommentieren
  
