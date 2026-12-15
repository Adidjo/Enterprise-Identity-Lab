# Schritte

| Schritt | Inhalt |
|:-------:|--------|
| 1 | Linux-Server **AUTH01** mit Docker aufsetzen |
| 2 | Reverse Proxy mit Zertifikat von **SUBCA01** (HTTPS) |
| 3 | Authentik installieren |
| 4 | AD per LDAPS als Benutzerquelle anbinden, Benutzer und Gruppen synchronisieren |
| 5 | MFA mit TOTP erzwingen |
| 6 | Apps anbinden: Portainer und Grafana per OIDC, Nextcloud per SAML |
| 7 | Gruppenbasierte Zugriffsrichtlinien festlegen, Anmeldung testen |



# Schritt 1

> **Linux-Server AUTH01 mit Docker aufsetzen**

> **Welche VMs laufen müssen:** DC01 für DNS

1. Lade das ISO **Ubuntu Server 26.04 LTS** von ubuntu.com herunter.
2. **VMware:** **File → New Virtual Machine…** → **Typical** → **I will install the operating system later**
3. **Guest OS:** **Linux / Ubuntu 64-bit** → **Name:** `AUTH01`
4. **Disk:** `40 GB`, **Store virtual disk as a single file**
5. **Customize Hardware…**
   - **Memory:** `5120 MB` (Authentik, Datenbank, Reverse Proxy und drei Anwendungen laufen gleichzeitig)
   - **Processors:** `2`
   - **New CD/DVD:** **Use ISO image file** → Ubuntu-ISO
   - **Network Adapter:** **Custom: VMnet2**
   - **Add…** → **Network Adapter** → **Finish**. Den neuen **Network Adapter 2** auf **NAT** stellen.
6. **Close** → **Finish**
7. **AUTH01** starten. Im Bootmenü **Try or Install Ubuntu Server** → <kbd>Enter</kbd>
8. **Language:** **English** → <kbd>Enter</kbd>
9. Fragt der Installer nach einem Installer-Update → **Continue without updating**
10. **Keyboard configuration:** Layout **Switzerland)**, Variant **Switzerland** → **Done**
11. **Choose the type of installation:** `(X)` **Ubuntu Server** → **Done**
12. **Network configuration:** Hier stehen zwei Adapter, zum Beispiel `ens33` und `ens34`.
    - Der NAT-Adapter hat automatisch eine Adresse wie `192.168.x.x` bekommen. Lass ihn so.
    - Der VMnet2-Adapter zeigt «disabled» oder «autoconfiguration failed», weil der DHCP von DC01 nur Clients ab .100 bedient. (Bekommt er doch eine `10.10.10.1xx`-Adresse, ist es trotzdem dieser.)
13. Wähle den VMnet2-Adapter → <kbd>Enter</kbd> → **Edit IPv4**
    - **IPv4 Method:** **Manual**
    - **Subnet:** `10.10.10.0/24`
    - **Address:** `10.10.10.20`
    - **Gateway:** leer lassen
    - **Name servers:** `10.10.10.10`
    - **Search domains:** `lab.local`

    → **Save**
14. → **Done**
15. **Proxy configuration:** leer → **Done**
16. **Ubuntu archive mirror:** warten, bis der Test durch ist → **Done**
17. **Guided storage configuration:**
    - `(X)` **Use an entire disk**
    - `[ ]` **Set up this disk as an LVM group** → Häkchen entfernen

    → **Done** → **Done** → Bestätigung **Continue**

    > **Warum ohne LVM:** Ubuntu nutzt mit LVM standardmässig nur einen Teil der Festplatte. Ohne LVM steht die ganze Disk zur Verfügung, und für einen Lab-Server reicht das völlig.
18. **Profile configuration:**
    - **Your name:** `Lab Admin`
    - **Your server's name:** `auth01`
    - **Pick a username:** `labadmin`
    - Passwort setzen → im Passwort-Manager speichern

    → **Done**
19. **Upgrade to Ubuntu Pro:** **Skip for now** → **Continue**
20. **SSH configuration:** `[X]` **Install OpenSSH server** → **Done**
    > **Warum:** Über SSH kannst du dich vom Laptop aus verbinden und Befehle bequem kopieren und einfügen. In der VMware-Konsole geht das nicht.
21. **Featured server snaps:** nichts anhaken, besonders nicht **docker** → **Done**
    > **Warum:** Das Docker-Paket aus dem Snap-Store ist eine angepasste Version mit Einschränkungen. Wir installieren die offizielle Version von Docker später
22. Die Installation läuft. Erscheint **Reboot Now** → auswählen → <kbd>Enter</kbd>
23. Erscheint «Please remove the installation medium, then press ENTER»: einfach <kbd>Enter</kbd> drücken.
24. Öffne auf deinem Laptop das Terminal (<kbd>Windows-Taste</kbd> → **Terminal**).

    ```cmd
    ssh labadmin@10.10.10.20
    ```
25. Frage zum Fingerabdruck → `yes` → Passwort eingeben.
    > Kann Layout Problem war es bei mir das Passwort Passwort123! wurde zu Passwort123}
26. Adressen anzeigen:

    ```bash
    ip -br a
    ```

    > **Erwartet:** ein Adapter mit `10.10.10.20/24`, der andere mit `192.168.x.x`.
27. Lab-Netz und DNS:

    ```bash
    ping -c 3 dc01.lab.local
    ```

    > **Erwartet:** Antworten von `10.10.10.10`.
28. Internet über NAT:

    ```bash
    ping -c 3 download.docker.com
    ```

    > **Erwartet:** Antworten.
29. Zeitzone setzen:

    ```bash
    sudo timedatectl set-timezone Europe/Zurich
    timedatectl
    ```

    > **Erwartet:** `Time zone: Europe/Zurich` und die richtige Uhrzeit.
30. Alle Updates einspielen:

    ```bash
    sudo apt update && sudo apt full-upgrade -y
    ```
31. Neu starten:

    ```bash
    sudo reboot
    ```
32. Verbinde dich wieder vom Laptop aus:

    ```cmd
    ssh labadmin@10.10.10.20
    ```

##### A) Docker-Paketquelle einrichten

33. Hilfsprogramme installieren:

    ```bash
    sudo apt update
    sudo apt install -y ca-certificates curl
    ```
34. Den Signaturschlüssel von Docker herunterladen:

    ```bash
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc
    ```

    > **Warum:** Mit diesem Schlüssel prüft Ubuntu bei jeder Installation, ob die Pakete wirklich von Docker stammen und unterwegs nicht verändert wurden.
35. Die Paketquelle eintragen. Kopier den ganzen Block auf einmal:

    ```bash
    sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://download.docker.com/linux/ubuntu
    Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
    Components: stable
    Architectures: $(dpkg --print-architecture)
    Signed-By: /etc/apt/keyrings/docker.asc
    EOF
    ```

    > **Was das macht:** Es erstellt die Datei `docker.sources`, die Ubuntu sagt, wo es die Docker-Pakete findet. Die Teile mit `$(…)` setzen automatisch den Namen deiner Ubuntu-Version (`resolute`) und die Prozessorarchitektur (`amd64`) ein.

##### B) Docker installieren

36. Paketliste neu laden und Docker installieren:

    ```bash
    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

##### C) Docker ohne sudo nutzen

37. Deinen Benutzer in die Gruppe `docker` aufnehmen:

    ```bash
    sudo usermod -aG docker labadmin
    ```
38. Abmelden und neu verbinden, damit die Gruppenmitgliedschaft gilt:

    ```bash
    exit
    ```

    ```cmd
    ssh labadmin@10.10.10.20
    ```

    > **Warum:** Sonst müsstest du vor jeden Docker-Befehl `sudo` schreiben. Die Gruppe `docker` darf Docker steuern. Das ist so mächtig wie Administratorrechte, darum gehört nur der Administrator `labadmin` hinein.

**So prüfst du, ob es geklappt hat 💻**

###### Prüfung 1 – Docker läuft

39. Prüf den Dienst:

    ```bash
    systemctl is-active docker
    systemctl is-enabled docker
    ```

    **Erwartet:** `active` und `enabled`. (Docker läuft und startet bei jedem Neustart von selbst.)

###### Prüfung 2 – Der erste Container

40. ```bash
    docker run hello-world
    ```

    **Erwartet:** Docker lädt ein kleines Test-Image herunter und zeigt unter anderem:

    ```text
    Hello from Docker!
    This message shows that your installation appears to be working correctly.
    ```

    > Damit ist bewiesen: Docker läuft, kann Images aus dem Internet laden, und dein Benutzer darf Docker ohne sudo bedienen.

###### Prüfung 3 – Docker Compose

41. ```bash
    docker compose version
    ```

    **Erwartet:** `Docker Compose version v2.x.x` (oder höher).
42. **Aufräumen:** Den Test-Container und das Test-Image löschen:

    ```bash
    docker rm $(docker ps -aq --filter ancestor=hello-world)
    docker rmi hello-world
    ```

##### Snapshot

43. Nun Snapshot von **AUTH01**: `AUTH01-01-Installation`


# Schritt 2
> Alle Anwendungen auf AUTH01 (Authentik, Portainer, Grafana, Nextcloud) sollen über HTTPS mit einem Zertifikat aus deiner eigenen PKI erreichbar sein, und zwar ohne Browserwarnung. Das ist ein Abnahmekriterium von Projekt 2.









