# rockylinux 9 CLI installation

- Auswahlmenu: Install Rockylinux 9.1
- Sprache: Deutsch
- Software -> Software-Auswahl: 
  - Basisumgebung: Minimale Installation
  - Zusützliche Software für die ausgewählte Umgebung: Systemwerkzeuge
  - Fertig
- Installationsziel
  - Fertig
- Root-Passwort: setzen
  - Root-Konto sperren: kein Haken
  - Root-SSH-Anmeldung mit Passwort zulassen: Haken
  - Fertig (bei zu kurzem Passwort zweimal klicken!)
- Benutzer erstellen
  - Name, Benutzername, Passwort: setzen
  - Diesen Anwender als Admiistrator festlegen: Haken
  - Fertig (bei zu kurzem Passwort zweimal klicken!)
- Installation starten

## Installation von der Kommandozeile

#### System aktualisieren:
```
# dnf update
```
#### Netzwerk-Software installieren:
```
# dnf install net-tools openssh-server vim
```

## Konfigurationsdateien

### Root-Login per SSH erlauben

in **/etc/ssh/sshd_config**

```
unter der Zeile

34 #PermitRootLogin prohibit-password
35 PermitRootLogin yes              <--- einfügen und speichern, dann:

# systemctl restart sshd
```
## Netzwerkeinstellungen

Networkmanager Terminal User Interface starten
```
# nmtui

Eine Verbindung bearbeiten
eth0         <Bearbeiten>
               <Manuell>
  Adressen 10.210.210.1/24
  Gateway 10.210.210.254
  
  DNS-Server 8.8.8.8
                    <OK>
            <Zurück>

Eine Verbindung aktivieren
*eth0<    <Deaktivieren>
           <Aktivieren>
            <Zurück>
   Beenden 
```
