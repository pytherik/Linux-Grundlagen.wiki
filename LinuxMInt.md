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
# ssh-copy-id root@10.210.210.254     <--- an debian 
# ssh-copy-id root@10.210.210.1       <--- an rocky
```
**SSH Aliase erstellen**
``` bash
# vim /home/erik/.ssh/config

1 Host deb
2     HostName 10.210.210.254
3     User root
4     IdentityFile /home/erik/.ssh/id_rsa
5 Host roc
6     HostName 10.210.210.1
7     User root
8     IdentityFile /home/erik/.ssh/id_rsa
:wq

# ssh root@deb


``` 
