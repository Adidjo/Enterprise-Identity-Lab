# Schritte

| Schritt | Inhalt |
|:-------:|--------|
| 1 | Linux-Server **AUTH01** mit Docker aufsetzen ← **jetzt** |
| 2 | Reverse Proxy mit Zertifikat von **SUBCA01** (HTTPS) |
| 3 | Authentik installieren |
| 4 | AD per LDAPS als Benutzerquelle anbinden, Benutzer und Gruppen synchronisieren |
| 5 | MFA mit TOTP erzwingen |
| 6 | Apps anbinden: Portainer und Grafana per OIDC, Nextcloud per SAML |
| 7 | Gruppenbasierte Zugriffsrichtlinien festlegen, Anmeldung testen |



# Schritt 1
> Linux-Server AUTH01 mit Docker aufsetzen

> Welche VMs laufen müssen: DC01 für DNS

Lade das ISO Ubuntu Server 26.04 LTS von ubuntu.com herunter.
VMware: File → New Virtual Machine… → Typical → I will install the operating system later
Guest OS: Linux / Ubuntu 64-bit → Name: AUTH01
Disk: 40 GB, Store virtual disk as a single file
Customize Hardware…
Memory: 5120 MB (Authentik, Datenbank, Reverse Proxy und drei Anwendungen laufen gleichzeitig)
Processors: 2
New CD/DVD: Use ISO image file → Ubuntu-ISO
Network Adapter: Custom: VMnet2
Add… → Network Adapter → Finish. Den neuen Network Adapter 2 auf NAT stellen.
Close → Finish

AUTH01 starten. Im Bootmenü Try or Install Ubuntu Server → Enter
Language: English → Enter
Fragt der Installer nach einem Installer-Update → Continue without updating
Keyboard configuration: Layout Switzerland), Variant Switzerland → Done
Choose the type of installation: (X) Ubuntu Server → Done
Network configuration: Hier stehen zwei Adapter, zum Beispiel ens33 und ens34.
Der NAT-Adapter hat automatisch eine Adresse wie 192.168.x.x bekommen. Lass ihn so.
Der VMnet2-Adapter zeigt «disabled» oder «autoconfiguration failed», weil der DHCP von DC01 nur Clients ab .100 bedient. (Bekommt er doch eine 10.10.10.1xx-Adresse, ist es trotzdem dieser.)
Wähle den VMnet2-Adapter → Enter → Edit IPv4
IPv4 Method: Manual
Subnet: 10.10.10.0/24
Address: 10.10.10.20
Gateway: leer lassen
Name servers: 10.10.10.10
Search domains: lab.local
→ Save
→ Done
Proxy configuration: leer → Done
Ubuntu archive mirror: warten, bis der Test durch ist → Done
Guided storage configuration:
(X) Use an entire disk
[ ] Set up this disk as an LVM group → Häkchen entfernen
→ Done → Done → Bestätigung Continue

Warum ohne LVM: Ubuntu nutzt mit LVM standardmässig nur einen Teil der Festplatte. Ohne LVM steht die ganze Disk zur Verfügung, und für einen Lab-Server reicht das völlig.

Profile configuration:
Your name: Lab Admin
Your server's name: auth01
Pick a username: labadmin
Passwort setzen → im Passwort-Manager speichern
→ Done
Upgrade to Ubuntu Pro: Skip for now → Continue
SSH configuration: [X] Install OpenSSH server → Done
Warum: Über SSH kannst du dich vom Laptop aus verbinden und Befehle bequem kopieren und einfügen. In der VMware-Konsole geht das nicht.
Featured server snaps: nichts anhaken, besonders nicht docker → Done
Warum: Das Docker-Paket aus dem Snap-Store ist eine angepasste Version mit Einschränkungen. Wir installieren die offizielle Version von Docker später
Die Installation läuft. Erscheint Reboot Now → auswählen → Enter
Erscheint «Please remove the installation medium, then press ENTER»: einfach Enter drücken.


Öffne auf deinem Laptop das Terminal (Windows-Taste → Terminal).

```cmd
ssh labadmin@10.10.10.20
````

Frage zum Fingerabdruck → yes → Passwort eingeben.
(Das klappt dank des Host-Adapters 10.10.10.1 aus der Grundinfrastruktur.)

Adressen anzeigen:
```shell
ip -br a
````
> Erwartet: ein Adapter mit 10.10.10.20/24, der andere mit 192.168.x.x.

Lab-Netz und DNS:
```shell
ping -c 3 dc01.lab.local
````
> Erwartet: Antworten von 10.10.10.10.

Internet über NAT:
```shell
ping -c 3 download.docker.com
````
> Erwartet: Antworten.

Zeitzone setzen:
```shell
sudo timedatectl set-timezone Europe/Zurich
timedatectl
````
> Erwartet: Time zone: Europe/Zurich und die richtige Uhrzeit.

Alle Updates einspielen:
```shell
sudo apt update && sudo apt full-upgrade -y
````

Neu starten:
```shell
sudo reboot
````













