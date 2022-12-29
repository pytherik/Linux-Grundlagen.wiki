## Netzwerkeinstellungen

- rechts unten das Zahnrad anklicken
- IPv4 wählen
- Automatisch (DHCP) auf Manuell umstellen
  - Adresse 10.210.210.100
  - Netzmaske 255.255.255.0
  - Gateway 10.210.210.254 (debian-VM)
- DNS
  - Server 8.8.8.8
- Anwenden

## SSH 

**Schlüsselpaar erzeugen**
```
# ssh-keygen
Generating pulic/private rsa key pair
Enter file in which to save the key (/home/erik/.ssh/id_rsa): <enter>
ENter passphrase (empty for no passphrase): <enter>
Enter same passphrase again: <enter>
Your identification has been saved in /home/erik/.ssh/id_rsa
Your public key has been saved in /home/erik/.ssh/id_rsa.pub
The key's randomart image is:
.
.
.
.
```
**Public key an Remote Hosts verteilen**
```
# ssh-copy-id root@10.210.210.254           <--- public-key senden: an debian 
# ssh-copy-id root@10.210.210.1             <---                    an rocky
```
**SSH Aliase erstellen**
```
# vim /home/erik/.ssh/config

1 Host deb                                   <--- Alias des remote-hosts (frei wählbar)
2     HostName 10.210.210.254                <--- IP Adresse des remote-hosts
3     User root                              <--- als root anmelden
4     IdentityFile /home/erik/.ssh/id_rsa    <--- Speicherort für private-key auf local-host
5 Host roc
6     HostName 10.210.210.1
7     User root
8     IdentityFile /home/erik/.ssh/id_rsa


# ssh root@deb


``` 
