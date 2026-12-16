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

> Alle Anwendungen auf **AUTH01** (Authentik, Portainer, Grafana, Nextcloud) sollen über HTTPS mit einem Zertifikat aus deiner eigenen PKI erreichbar sein, und zwar ohne Browserwarnung.

> **VMs:** DC01, AUTH01, SUBCA01 & CLIENT01

> **Nun auf DC01 gehen**

1. **Server-Manager → Tools → DNS → DC01 → Forward-Lookupzonen → lab.local**
2. Rechtsklick **lab.local** → **Neuer Host (A oder AAAA)…**
   - **Name:** `auth01`
   - **IP-Adresse:** `10.10.10.20`
   - ✅ **Zugehörigen Zeigereintrag (PTR) erstellen**

   → **Host hinzufügen** → **OK** → **Fertig**
3. Rechtsklick **lab.local** → **Neuer Alias (CNAME)…**
   - **Aliasname:** `auth`
   - **Zielhost:** `auth01.lab.local`

   → **OK**
4. Wiederhole Schritt 3 für `portainer`, `grafana`, `nextcloud` und `npm`.
5. Nun auf Auth01:

   ```bash
   ping -c 2 grafana.lab.local
   ```

   > **Erwartet:** Antwort von `auth01.lab.local` (`10.10.10.20`).
6. Gemeinsames Docker-Netz anlegen:

   ```bash
   docker network create proxy
   ```
7. Ordner für NPM anlegen und hineinwechseln:

   ```bash
   mkdir -p ~/docker/npm && cd ~/docker/npm
   ```

   > Ab jetzt bekommt jede Anwendung ihren eigenen Ordner unter `~/docker/`. So bleibt es übersichtlich.
8. Compose-Datei mit dem Texteditor `nano` erstellen:

   ```bash
   nano docker-compose.yml
   ```
9. Füge diesen Inhalt ein (Rechtsklick ins Terminal fügt ein):

   ```yaml
   services:
     npm:
       image: jc21/nginx-proxy-manager:2.17.1
       container_name: npm
       restart: unless-stopped
       ports:
         - "80:80"
         - "443:443"
         - "81:81"
       volumes:
         - ./data:/data
         - ./letsencrypt:/etc/letsencrypt
       networks:
         - proxy

   networks:
     proxy:
       external: true
   ```
10. **Speichern:** <kbd>Strg</kbd>+<kbd>O</kbd> → <kbd>Enter</kbd>. **Beenden:** <kbd>Strg</kbd>+<kbd>X</kbd>.
11. Starten:

    ```bash
    docker compose up -d
    ```

    > `up` startet alles aus der Compose-Datei. `-d` bedeutet «im Hintergrund». Beim ersten Mal wird das Image heruntergeladen.
12. Den Start beobachten:

    ```bash
    docker compose logs -f
    ```

    > Beim ersten Start richtet NPM sich ein. Laut Anleitung werden dabei JWT-Schlüssel erzeugt, die Datenbank angelegt und ein Standard-Administrator erstellt. Warte, bis keine neuen Zeilen mehr erscheinen, dann <kbd>Strg</kbd>+<kbd>C</kbd>. (<kbd>Strg</kbd>+<kbd>C</kbd> beendet nur die Anzeige, der Container läuft weiter.)
13. Öffne `http://10.10.10.20:81`.
    > **Warum die IP:** Dein Laptop nutzt nicht den DNS von DC01 und kennt darum keine Namen wie `npm.lab.local`. Die Namen testen wir später auf CLIENT01.
14. Je nachdem, was erscheint:
    - **Ein Formular zum Einrichten des ersten Benutzers:** Name `Lab Admin`, E-Mail `admin@lab.local`, ein starkes Passwort → speichern.
    - **Eine Anmeldemaske:** Melde dich mit `admin@example.com` und dem Passwort `changeme` an. NPM verlangt danach eine echte E-Mail-Adresse und ein starkes Passwort → E-Mail `admin@lab.local`, starkes Passwort. dev

<img width="562" height="749" alt="image" src="https://github.com/user-attachments/assets/f75289cf-bd4d-4e39-98b2-a0d506b84c4d" />

> Das Passwort kommt in den Passwort-Manager.

##### Auf AUTH01 verbinden

15. Ordner für die Zertifikate anlegen:

    ```bash
    mkdir -p ~/certs && cd ~/certs
    ```
16. Schlüssel und Anforderung erzeugen (den ganzen Block auf einmal kopieren):

    ```bash
    openssl req -new -newkey rsa:2048 -nodes \
      -keyout auth01.key -out auth01.csr \
      -subj "/CN=auth.lab.local/O=LAB" \
      -addext "subjectAltName=DNS:auth01.lab.local,DNS:auth.lab.local,DNS:portainer.lab.local,DNS:grafana.lab.local,DNS:nextcloud.lab.local,DNS:npm.lab.local"
    ```
17. Den Schlüssel schützen, sodass nur `labadmin` ihn lesen darf:

    ```bash
    chmod 600 auth01.key
    ```
18. Die Anforderung anzeigen:

    ```bash
    cat auth01.csr
    ```
19. Markier den ganzen Text von `-----BEGIN CERTIFICATE REQUEST-----` bis `-----END CERTIFICATE REQUEST-----` mit der Maus und kopier ihn mit <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>.

##### Nun auf SUBCA01 als LAB\Administrator

20. Leg im Explorer den Ordner `C:\Zertifikate` an.
21. Öffne den Editor und füg den kopierten Text ein (<kbd>Strg</kbd>+<kbd>V</kbd>).
    > (Das Kopieren vom Laptop in die VM klappt dank der VMware Tools.)
22. **Datei → Speichern unter…**
    - **Ordner:** `C:\Zertifikate`
    - **Dateiname:** `auth01.csr`
    - **Dateityp:** `Alle Dateien (*.*)`
    - **Codierung:** `ANSI`

    → **Speichern**

##### Nun auf SUBCA01 Zertifikat ausstellen

> **Warum ein Befehl:** Eine Unternehmens-CA ohne Webregistrierung hat keine Oberfläche, um eine fertige Anforderungsdatei mit einer Vorlage einzureichen. Der Befehl `certreq` erledigt genau das.

23. **Start** → `cmd` → Eingabeaufforderung öffnen (normal, nicht als Administrator)
24. Eingeben:

    ```cmd
    certreq -submit -attrib "CertificateTemplate:LAB-Webserver" C:\Zertifikate\auth01.csr C:\Zertifikate\auth01.cer
    ```
25. Ein Fenster **Zertifizierungsstelle auswählen** erscheint → **LAB Issuing CA 01** → **OK**
26. Erwartete Ausgabe:

    ```text
    RequestId: …
    Certificate retrieved(Issued) Issued
    ```

    > («Issued» heisst: Die CA hat das Zertifikat sofort ausgestellt, weil die Vorlage keine Genehmigung verlangt.)

##### Nun auf SUBCA01 Zertifikat prüfen

27. Doppelklick auf `C:\Zertifikate\auth01.cer`

    | Registerkarte | Feld | Muss stehen |
    |---------------|------|-------------|
    | Allgemein | Ausgestellt für | `auth.lab.local` |
    | Allgemein | Ausgestellt von | **LAB Issuing CA 01** |
    | Details | Alternativer Antragstellername | alle sechs DNS-Namen (auth01, auth, portainer, grafana, nextcloud, npm) |
    | Details | Erweiterte Schlüsselverwendung | Serverauthentifizierung |
    | Zertifizierungspfad | | LAB Root CA → LAB Issuing CA 01 → auth.lab.local, «Dieses Zertifikat ist gültig» |

**Im selben Fenster**

28. Registerkarte **Zertifizierungspfad** → **LAB Issuing CA 01** markieren → **Zertifikat anzeigen**
29. **Details** → **In Datei kopieren…** → **Weiter**
30. ● **Base-64-codiert X.509 (.CER)** → **Weiter**
31. **Dateiname:** `C:\Zertifikate\issuing.cer` → **Weiter** → **Fertig stellen** → **OK**
32. Dasselbe für **LAB Root CA** → `C:\Zertifikate\root.cer`
33. Schliess alle Zertifikatfenster.
34. Erstelle im Editor eine neue Datei:
    - Öffne `issuing.cer` mit dem Editor (Rechtsklick → **Öffnen mit → Editor**), alles markieren (<kbd>Strg</kbd>+<kbd>A</kbd>), kopieren und in die neue Datei einfügen.
    - Darunter den Inhalt von `root.cer` einfügen.
    - Speichern als `C:\Zertifikate\chain.pem` (Dateityp **Alle Dateien**, Codierung **ANSI**).

    Die Datei sieht dann so aus:

    ```text
    -----BEGIN CERTIFICATE-----
    … (LAB Issuing CA 01) …
    -----END CERTIFICATE-----
    -----BEGIN CERTIFICATE-----
    … (LAB Root CA) …
    -----END CERTIFICATE-----
    ```

    > **Reihenfolge:** zuerst die Issuing-CA, dann die Root. So baut der Browser die Kette von unten nach oben.

    > `certreq` speichert `auth01.cer` bereits im Textformat (Base64). Darum musst du es nicht extra exportieren.
35. Leg auf dem Laptop den Ordner `C:\Lab\certs` an.
36. `auth01.cer` und `chain.pem`: Öffne beide auf **SUBCA01** im Editor, kopiere den Inhalt und speichere ihn auf dem Laptop im Editor unter demselben Namen in `C:\Lab\certs`.
37. Den Schlüssel von **AUTH01** holen: Öffne auf dem Laptop ein neues Terminal (nicht die SSH-Sitzung):

    ```powershell
    scp labadmin@10.10.10.20:~/certs/auth01.key C:\Lab\certs\
    ```

    > `scp` kopiert Dateien über SSH, also verschlüsselt.

> **So prüfst du, ob es geklappt hat**
> - In `C:\Lab\certs` auf dem Laptop liegen drei Dateien: `auth01.key`, `auth01.cer` und `chain.pem`.
> - `auth01.key` beginnt mit `-----BEGIN PRIVATE KEY-----`.
> - `auth01.cer` beginnt mit `-----BEGIN CERTIFICATE-----`.
> - `chain.pem` enthält zwei Blöcke `BEGIN CERTIFICATE`.

##### Nun Zertifikat in NPM hochladen und HTTPS testen

38. Browser auf dem Laptop: `http://10.10.10.20:81`
39. Klicke oben im Menü auf **Certificates**.
40. Klicke rechts oben auf **Add Certificate** und wähle **Custom Certificate**.
41. Ausfüllen:
    - **Name:** `LAB Webserver AUTH01`
    - **Certificate Key:** `C:\Lab\certs\auth01.key`
    - **Certificate:** `C:\Lab\certs\auth01.cer`
    - **Intermediate Certificate:** `C:\Lab\certs\chain.pem`

    → **Save**
42. In der Liste unter **Certificates** erscheint **LAB Webserver AUTH01** mit dem Ablaufdatum in etwa einem Jahr.

<img width="854" height="402" alt="image" src="https://github.com/user-attachments/assets/5db99eac-fd4e-4c27-8e3b-501b8a469f7a" />

##### Nun Proxy-Host für npm.lab.local anlegen

43. Klicke oben auf **Hosts → Proxy Hosts**.
    > (Oder klicke auf dem Dashboard auf die grüne Kachel **0 Proxy Hosts**.)
44. Klicke rechts oben auf **Add Proxy Host**.
45. Registerkarte **Details:**
    - **Domain Names:** `npm.lab.local` → <kbd>Enter</kbd>
    - **Scheme:** `http`
    - **Forward Hostname / IP:** `127.0.0.1`
    - **Forward Port:** `81`
    - ✅ **Block Common Exploits**
    - ✅ **Websockets Support**

    > **Warum http und 127.0.0.1:81:** Hinter dem Proxy bleibt die Verbindung intern im Container, dort braucht es keine Verschlüsselung. `127.0.0.1` bedeutet «ich selbst», also die Oberfläche von NPM im selben Container.
46. Registerkarte **SSL:**
    - **SSL Certificate:** **LAB Webserver AUTH01**
    - ✅ **Force SSL**
    - ✅ **HTTP/2 Support**
    - **HSTS:** aus lassen

    → **Save**

    > **Warum Force SSL:** Wer `http://npm.lab.local` eingibt, wird automatisch auf `https://` umgeleitet. So läuft nie etwas unverschlüsselt.
    >
    > **Warum HSTS aus:** HSTS zwingt den Browser auf Dauer zu HTTPS. Bei einem Fehler im Lab kommst du dann nicht mehr auf die Seite, bis du den Browserspeicher löschst.
47. In der Liste unter **Proxy Hosts** steht **npm.lab.local** mit dem Status **Online**. Auf dem Dashboard steht jetzt **1 Proxy Hosts**.

<img width="830" height="197" alt="image" src="https://github.com/user-attachments/assets/aae76fc9-b7a2-4c40-908a-e3bdca4689c1" />


##### Nun prüfen ob es funktioniert:

48. Melde dich an **CLIENT01** als `LAB\max.muster` an.
49. Öffne **Microsoft Edge** → `https://npm.lab.local`

###### Prüfung 1 – Keine Warnung

50. Die Anmeldeseite von NPM erscheint direkt, ohne die Meldung «Ihre Verbindung ist nicht privat».
51. Links in der Adresszeile ist das Schloss-Symbol.

###### Prüfung 2 – Das richtige Zertifikat

52. Klicke auf das Schloss → **Verbindung ist sicher** → Zertifikat-Symbol (**Zertifikat anzeigen**)
53. Registerkarte **Allgemein:**
    - **Ausgestellt für:** `auth.lab.local`
    - **Ausgestellt von:** **LAB Issuing CA 01**

<img width="545" height="328" alt="image" src="https://github.com/user-attachments/assets/2d5099fa-bfe9-40d3-9e0b-25de29175fd9" />


54. Registerkarte Details → Zertifikathierarchie:

<img width="552" height="252" alt="image" src="https://github.com/user-attachments/assets/f4aab3f1-e287-44a8-b8a7-ccdf2106c756" />

###### Prüfung 3 – Umleitung auf HTTPS

55. Gib `http://npm.lab.local` ein (mit http). Edge springt automatisch auf `https://npm.lab.local`.

##### Nun aufräumen

56. Lösch auf dem Laptop die Datei `C:\Lab\certs\auth01.key`.
    > Der Schlüssel liegt jetzt sicher in NPM und auf AUTH01. Eine Kopie auf dem Laptop ist nur ein unnötiges Risiko.
57. Nun Snapshot auf **AUTH01**: `AUTH01-04-HTTPS`


# Schritt 3

> Wir installieren Authentik, die zentrale Anmeldestelle (Identity Provider) des Labs. Danach machen wir es über den Reverse Proxy unter `https://auth.lab.local` erreichbar und richten den Administrator ein.

> **VMs:** DC01, SUBCA01, AUTH01 und CLIENT01.

##### Nun Authentik herunterladen, Geheimnisse erzeugen und starten

> SSH vom Laptop: `ssh labadmin@10.10.10.20`)

1. Ordner anlegen:

   ```bash
   mkdir -p ~/docker/authentik && cd ~/docker/authentik
   ```
2. Offizielle Compose-Datei herunterladen:

   ```bash
   wget https://docs.goauthentik.io/compose.yml
   ```
3. Datenbankpasswort und geheimen Schlüssel erzeugen und in `.env` schreiben:

   ```bash
   echo "PG_PASS=$(openssl rand -base64 36 | tr -d '\n')" >> .env
   echo "AUTHENTIK_SECRET_KEY=$(openssl rand -base64 60 | tr -d '\n')" >> .env
   ```

   > `openssl rand` erzeugt zufällige Zeichen. `>> .env` hängt die Zeile an die Datei `.env` an. Docker Compose liest diese Datei beim Start automatisch und setzt die Werte in die Compose-Datei ein.
4. Die `.env` vor anderen Benutzern schützen:

   ```bash
   chmod 600 .env
   ```
5. Override-Datei erstellen:

   ```bash
   nano compose.override.yml
   ```
6. Inhalt:

   ```yaml
   services:
     server:
       container_name: authentik-server
       networks:
         - default
         - proxy

   networks:
     proxy:
       external: true
   ```
7. **Speichern:** <kbd>Strg</kbd>+<kbd>O</kbd> → <kbd>Enter</kbd>, **Beenden:** <kbd>Strg</kbd>+<kbd>X</kbd>
8. Images herunterladen und starten:

   ```bash
   docker compose pull
   docker compose up -d
   ```

   > Der Download dauert ein paar Minuten. Beim ersten Start richtet Authentik seine Datenbank ein, das dauert noch einmal 1 bis 2 Minuten.
9. Status prüfen. Warte, bis bei allen drei Containern `healthy` steht:

   ```bash
   docker compose ps
   ```

   Steht dort noch «starting», warte eine Minute und frag noch einmal.

##### Nun Proxy-Host auth.lab.local in NPM

> auf Laptop Browser: `http://10.10.10.20:81`

10. **Hosts → Proxy Hosts** → **Add Proxy Host**
11. Registerkarte **Details:**
    - **Domain Names:** `auth.lab.local`
    - **Scheme:** `http`
    - **Forward Hostname / IP:** `authentik-server`
    - **Forward Port:** `9000`
    - ✅ **Block Common Exploits**
    - ✅ **Websockets Support**

    > **Warum Websockets:** Die Oberfläche von Authentik hält eine dauerhafte Verbindung zum Server offen, zum Beispiel für Live-Aktualisierungen. Ohne diese Einstellung bricht sie ab.
    >
    > **Warum authentik-server:9000:** So heisst der Container im Netz `proxy`, und auf Port 9000 nimmt Authentik intern HTTP-Verbindungen an.
12. Registerkarte **SSL:**
    - **SSL Certificate:** **LAB Webserver AUTH01**
    - ✅ **Force SSL**
    - ✅ **HTTP/2 Support**

    → **Save**
13. In der Liste steht **auth.lab.local** mit dem Status **Online**.

<img width="838" height="327" alt="image" src="https://github.com/user-attachments/assets/24c5b61e-ef5c-4643-83cf-52c02311df77" />

##### Nun auf CLIENT01

14. Melde dich an **CLIENT01** an und öffne **Edge**.
15. Gib die Adresse genau so ein, mit dem Schrägstrich am Ende:

    ```text
    https://auth.lab.local/if/flow/initial-setup/
    ```

    > **Wichtig:** Laut Dokumentation gibt es den Fehler «Not Found», wenn der Schrägstrich am Ende fehlt.
16. Ausfüllen:
    - **Email:** `akadmin@lab.local`
    - **Password** und **Password (repeat):** ein starkes Passwort, im Passwort-Manager speichern

    → **Continue**
17. Authentik meldet dich als `akadmin` an. Klicke oben rechts auf **Admin interface**.

<img width="1462" height="1172" alt="image" src="https://github.com/user-attachments/assets/71e870e6-eed2-47b6-9a2a-a62f9582592c" />


# Schritt 4

> Wir verbinden Authentik verschlüsselt (LDAPS) mit dem Active Directory auf DC01. Danach übernimmt Authentik die Benutzer und Gruppen aus dem AD, und die Mitarbeitenden melden sich in Authentik mit ihrem normalen AD-Passwort an.

> **VMs:** DC01, SUBCA01, AUTH01, CLIENT01.

##### Nun auf auf DC01 Dienstkonto svc-authentik im AD anlegen

1. **Server-Manager → Tools → Active Directory-Benutzer und -Computer**
2. Rechtsklick **LAB → Dienstkonten** → **Neu → Benutzer**
   - **Vorname:** `svc-authentik`
   - **Benutzeranmeldename:** `svc-authentik` `@lab.local`

   → **Weiter**
3. **Kennwort:** ein langes, zufälliges Passwort, mindestens 25 Zeichen, aus dem Passwort-Manager generiert
   - ☐ **Benutzer muss Kennwort bei der nächsten Anmeldung ändern:** leer
   - ✅ **Benutzer kann Kennwort nicht ändern**
   - ✅ **Kennwort läuft nie ab**

   → **Weiter** → **Fertig stellen**
4. Doppelklick auf **svc-authentik** → Registerkarte **Allgemein** → **Beschreibung:** `Lesezugriff AD für Authentik (AUTH01)` → **OK**

   > **Warum «Kennwort läuft nie ab»:** Liefe das Passwort ab, könnte Authentik plötzlich niemanden mehr anmelden. Dafür muss das Passwort lang und zufällig sein. In Projekt 3 siehst du, warum kurze Passwörter bei Dienstkonten gefährlich sind (Kerberoasting).

##### Nun Zertifikatskette der LAB-PKI in Authentik hinterlegen

5. Öffne auf dem Laptop die Datei `C:\Lab\certs\chain.pem` im Editor und kopiere den ganzen Inhalt (beide Blöcke).
6. Öffne auf **CLIENT01** `https://auth.lab.local/if/admin/` und melde dich als `akadmin` an.
7. Links: **System → Certificates** → **Import** (oder **Create → Import**)
   - **Name:** `LAB CA-Kette`
   - **Certificate:** den kopierten Inhalt von `chain.pem` einfügen
   - **Private Key:** leer lassen

   → **Import**

   > **Warum ohne privaten Schlüssel:** Für die Prüfung reicht das öffentliche Zertifikat. Die privaten Schlüssel der CAs bleiben auf ROOTCA und SUBCA01.

<img width="1132" height="288" alt="image" src="https://github.com/user-attachments/assets/4e2f9249-f870-4670-813f-3b03d528081c" />

##### Nun LDAP-Quelle anlegen und synchronisieren

8. Links: **Directory → Federation and Social login** → **Create** → **LDAP Source** → **Next**
9. **Allgemein:**
   - **Name:** `LAB AD`
   - **Slug:** `lab-ad`
   - ✅ **Enabled**
   - ✅ **Sync users**
   - ✅ **Sync groups**
   - ☐ **User password writeback:** leer
   - ☐ **Password login update internal password:** leer

   > **Warum kein «password writeback»:** Damit könnte Authentik Passwörter ins AD zurückschreiben. Das brauchen wir nicht, und das Dienstkonto bekäme dafür zusätzliche Rechte.
10. **Connection settings:**
    - **Server URI:** `ldaps://dc01.lab.local`
    - ✅ **Use Server URI for SNI verification**
    - ☐ **Enable StartTLS:** leer
    - **TLS Verification Certificate:** **LAB CA-Kette**
    - **TLS Client authentication certificate:** leer
    - **Bind CN:** `svc-authentik@lab.local`
    - **Bind Password:** das Passwort aus Teil 4a
    - **Base DN:** `DC=lab,DC=local`
11. **LDAP Attribute mapping:**
    - **User Property Mappings:**

<img width="289" height="443" alt="image" src="https://github.com/user-attachments/assets/29593641-6fa6-431b-8b8f-44e66b54cdae" />

    - **Group Property Mappings:**
    
<img width="296" height="433" alt="image" src="https://github.com/user-attachments/assets/3b05397a-4d56-4c0a-b747-bdac3e2df7c1" />


12. **Additional settings:**
    - **Addition User DN:** `OU=Benutzer,OU=LAB`
    - **Addition Group DN:** `OU=Gruppen,OU=LAB`
    - **User object filter:** `(&(objectClass=user)(!(objectClass=computer)))`
    - **Group object filter:** `(objectClass=group)`
    - **Group membership field:** `member`
    - **Object uniqueness field:** `objectSid`
13. Jetzt auf **Create**.
    > Der erste Abgleich startet im Hintergrund.
14. Klicke auf **LAB AD** in der Liste. Unter **Sync status** siehst du den Fortschritt. Ist nach einer Minute noch nichts da: **Run sync again**.

<img width="1136" height="431" alt="image" src="https://github.com/user-attachments/assets/f850f869-65bf-4113-ac88-f7985ac999ed" />

##### Nun testen und prüfen

> **Auf CLIENT01**

15. Öffne in Edge ein InPrivate-Fenster (<kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd>).
16. `https://auth.lab.local`
17. **Benutzername:** `max.muster` → **Passwort:** sein AD-Passwort → **Log in**

<img width="1445" height="218" alt="image" src="https://github.com/user-attachments/assets/13faad77-848f-439e-8f0d-f83cb79574bd" />


# Schritt 5

> **MFA mit TOTP erzwingen bei der Anmeldung**

> **VMs:** DC01, SUBCA01, AUTH01 und CLIENT01. Handy mit Authenticator-App bereitlegen

##### Nun Uhrzeit von AUTH01 dauerhaft richtig halten

1. **VMware:** **AUTH01** auswählen → **VM → Settings…**
2. Registerkarte **Options** → **VMware Tools**
   - ✅ **Synchronize guest time with host**
3. **OK**

##### Nun MFA-Stage auf «TOTP erzwingen» umstellen

> **CLIENT01:** `https://auth.lab.local/if/admin/`, angemeldet als `akadmin@lab.local`

4. Links: **Flows and Stages → Stages**
5. Bei **default-authentication-mfa-validation** auf das Stift-Symbol (**Edit**) klicken
6. **Device classes** (Geräteklassen): nur ✅ **TOTP Authenticators**. Alle anderen Haken entfernen (Static, WebAuthn, Duo, SMS, Email).
7. **Not configured action** → Benutzer auffordern einen Authenticator einzurichten
8. **Configuration stages** (Konfigurations-Stages): **default-authenticator-totp-setup** auswählen

<img width="418" height="426" alt="image" src="https://github.com/user-attachments/assets/af91a574-438a-42e9-9337-b3f831ade8a9" />

9. → **Save Changes**
10. Links: **Flows and Stages → Flows** → **default-authentication-flow** anklicken → Registerkarte **Stage Bindings**
11. Die Reihenfolge muss so aussehen:

<img width="537" height="864" alt="image" src="https://github.com/user-attachments/assets/eafcb8f8-fbe8-4bd5-b467-72a1d24750cd" />

##### Nun Testen
12. InPrivat-Fenster → `https://auth.lab.local`
13. Benutzername `max.muster` → AD-Passwort
14. Neu erscheint eine Seite mit einem QR-Code.
15. **Handy:** Authenticator-App öffnen → **Konto hinzufügen** → QR-Code scannen.
16. Die App zeigt jetzt einen Eintrag wie **authentik (max.muster)** mit einem 6-stelligen Code.
17. Gib den aktuellen Code im Browser ein → **Continue**
18. Max ist angemeldet.
19. Schliess das InPrivate-Fenster und öffne ein neues.
20. `https://auth.lab.local` → `max.muster` → Passwort
21. Jetzt erscheint kein QR-Code mehr, sondern nur das Feld für den Code → Code aus der App eingeben → angemeldet.
22. Wenn es klappt ist nach dem MFA Max angemeldet

##### Nun einfach als INFO:

> **Notfallzugang:** Verlierst du dein Handy, kommst du nicht mehr als `akadmin` hinein. Authentik bietet dafür einen offiziellen Wiederherstellungsweg. Auf **AUTH01** im Ordner `~/docker/authentik` erzeugt dieser Befehl einen einmaligen Wiederherstellungslink:
>
> ```bash
> docker compose run --rm server create_recovery_key 10 akadmin
> ```
>
> Den Befehl brauchst du jetzt nicht auszuführen. Notier ihn dir nur für den Notfall.


# Schritt 6

> Wir installieren drei Anwendungen auf **AUTH01** und verbinden jede mit Authentik. Danach meldet man sich in keiner der drei mehr mit einem eigenen Konto an, sondern immer über Authentik: einmal mit AD-Passwort und TOTP-Code.

> **VMs:** DC01, SUBCA01, AUTH01, CLIENT01.

##### Nun CA-Kette auf AUTH01 ablegen

> **Auf Laptop Terminal aber keine SSH-Sitzung**

1. Kopier die Kette auf **AUTH01**:

   ```powershell
   scp C:\Lab\certs\chain.pem labadmin@10.10.10.20:~/docker/lab-ca.pem
   ```

   > Die Datei `lab-ca.pem` nutzen ab jetzt alle Anwendungen, die Authentik direkt ansprechen müssen.

##### Nun Portainer installieren (SSH auf AUTH01)

2. Ordner anlegen:

   ```bash
   mkdir -p ~/docker/portainer && cd ~/docker/portainer
   ```
3. Compose-Datei erstellen:

   ```bash
   nano docker-compose.yml
   ```
4. Inhalt:

   ```yaml
   services:
     portainer:
       image: portainer/portainer-ce:lts
       container_name: portainer
       restart: unless-stopped
       volumes:
         - /var/run/docker.sock:/var/run/docker.sock
         - ./data:/data
         - ../lab-ca.pem:/certs/lab-ca.pem:ro
       environment:
         SSL_CERT_FILE: /certs/lab-ca.pem
       dns:
         - 10.10.10.10
       networks:
         - proxy

   networks:
     proxy:
       external: true
   ```
5. Starten:

   ```bash
   docker compose up -d
   ```

##### Nun Proxy-Host in NPM (Laptop: http://10.10.10.20:81)

6. **Hosts → Proxy Hosts** → **Add Proxy Host**
7. **Details:**
   - **Domain** `portainer.lab.local`
   - **Scheme** `http`
   - **Forward Hostname** `portainer`
   - **Port** `9000`
   - ✅ **Block Common Exploits**
   - ✅ **Websockets Support**
8. **SSL:**
   - **LAB Webserver AUTH01**
   - ✅ **Force SSL**
   - ✅ **HTTP/2 Support**
9. → **Save**

<img width="846" height="438" alt="image" src="https://github.com/user-attachments/assets/40259e31-ba30-48f9-8765-91b6861f122b" />

##### Nun Portainer-Administrator anlegen

10. Portainer neu starten (SSH auf **AUTH01**):

    ```bash
    docker restart portainer
    ```

    > Ab hier laufen 5 Minuten.
11. Den neuen Setup-Token auslesen:

    ```bash
    docker logs portainer 2>&1 | grep -i token
    ```

    Stehen mehrere Zeilen da, nimm die unterste. Das ist der Token nach dem Neustart, die älteren gelten nicht mehr.
12. Markier nur den Token (die lange Zeichenfolge) und kopier ihn mit <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>.

<img width="936" height="122" alt="image" src="https://github.com/user-attachments/assets/417e097f-5ab2-4020-abfd-cb283ab9e13a" />

13. (**CLIENT01**, Edge) `https://portainer.lab.local`
14. Ausfüllen:
    - **Username:** `admin`
    - **Password** und **Confirm password:** das vorbereitete Passwort
    - **Setup token:** den kopierten Token einfügen

    → **Create user**
15. **Get Started**. Portainer verbindet sich mit dem Docker auf **AUTH01** (Umgebung «local»).

> **Klappt es wieder nicht rechtzeitig:** Fang einfach bei Schritt 9 neu an. Es geht dabei nichts kaputt.

> **Warum ein lokaler Administrator trotz SSO:** Er ist der Notfallzugang, falls Authentik einmal ausfällt. Im Alltag meldet man sich über SSO an.

##### Nun Application und Provider in Authentik (CLIENT01: https://auth.lab.local/if/admin/)

16. **Applications → Applications** → **New Application** (Assistent)
17. **Application:**
    - **Name:** `Portainer`
    - **Slug:** `portainer`
    - **Launch URL** (unter **UI settings**): `https://portainer.lab.local/`

    → **Next**
18. **Provider type:** **OAuth2/OpenID Connect** → **Next**
19. **Configure the Provider:**
    - **Name:** Vorschlag übernehmen
    - **Authorization flow:** `default-provider-authorization-implicit-consent`
    - **Client type:** **Confidential**
    - **Client ID** und **Client Secret** → beide kopieren und im Editor auf dem Laptop zwischenspeichern
    - **Redirect URIs:** **Strict** · Typ **Authorization** (falls angezeigt) · `https://portainer.lab.local/`
    - **Signing Key:** **authentik Self-signed Certificate**

    → **Next**
20. **Configure Bindings:** nichts eintragen → **Next**
    > Die Zugriffsregeln (nur **GG-App-Portainer**) richten wir laut Auftrag in Schritt 7 ein.
21. → **Submit**

<img width="821" height="120" alt="image" src="https://github.com/user-attachments/assets/ac9b18ec-8db2-4018-8891-103224a2d199" />

##### Nun OAuth in Portainer einschalten (CLIENT01, Portainer als admin)

22. Links **Settings → Authentication**
23. **Authentication method:** **OAuth**
24. ✅ **Use SSO** · ✅ **Automatic user provisioning**
25. **Provider:** **Custom**
26. **OAuth Configuration:**

    | Feld | Wert |
    |------|------|
    | Client ID | aus Authentik |
    | Client Secret | aus Authentik |
    | Authorization URL | `https://auth.lab.local/application/o/authorize/` |
    | Access Token URL | `https://auth.lab.local/application/o/token/` |
    | Resource URL | `https://auth.lab.local/application/o/userinfo/` |
    | Redirect URL | `https://portainer.lab.local/` |
    | Logout URL | `https://auth.lab.local/application/o/portainer/end-session/` |
    | User Identifier | `preferred_username` |
    | Scopes | `openid profile email` |

    > ⚠️ Bei den Scopes nur Leerzeichen verwenden. Die Authentik-Anleitung warnt ausdrücklich: nur Leerzeichen, keine Kommas. integrations.goauthentik.io
27. → **Save settings**

    > **Warum preferred_username:** Dann heisst der Benutzer in Portainer genau wie im AD, also `max.muster`.
    >
    > **Warum «Automatic user provisioning»:** Meldet sich jemand zum ersten Mal per SSO an, legt Portainer das Konto automatisch an.

##### Nun Prüfen

28. Öffne ein InPrivate-Fenster → `https://portainer.lab.local`
29. Klicke auf **Login with OAuth**
30. Du landest bei Authentik → `max.muster` → AD-Passwort → TOTP-Code
31. Du landest wieder in Portainer, angemeldet als `max.muster`
    > Dass max noch keine Docker-Umgebung sieht («No environment available»), ist richtig: Portainer legt SSO-Benutzer als normale Benutzer ohne Rechte an. Die Rechte in einer Anwendung vergibt die Anwendung selbst. SSO regelt nur, wer sich anmelden darf.

##### Nun Grafana per OIDC

###### Grafana installieren 💻 (SSH auf AUTH01)

32. Ordner anlegen:

    ```bash
    mkdir -p ~/docker/grafana && cd ~/docker/grafana
    ```
33. Compose-Datei erstellen:

    ```bash
    nano docker-compose.yml
    ```
34. Inhalt:

    ```yaml
    services:
      grafana:
        image: grafana/grafana:latest
        container_name: grafana
        restart: unless-stopped
        environment:
          GF_SERVER_ROOT_URL: https://grafana.lab.local/
          SSL_CERT_FILE: /certs/lab-ca.pem
        volumes:
          - grafana-data:/var/lib/grafana
          - ../lab-ca.pem:/certs/lab-ca.pem:ro
        dns:
          - 10.10.10.10
        networks:
          - proxy

    volumes:
      grafana-data:

    networks:
      proxy:
        external: true
    ```
35. Starten:

    ```bash
    docker compose up -d
    ```

##### Nun Proxy-Host in NPM (Laptop: http://10.10.10.20:81)

36. **Hosts → Proxy Hosts** → **Add Proxy Host**
37. **Details:**
    - **Domain** `grafana.lab.local`
    - **Scheme** `http`
    - **Forward Hostname** `grafana`
    - **Port** `3000`
    - ✅ **Block Common Exploits**
    - ✅ **Websockets Support**
38. **SSL:**
    - **LAB Webserver AUTH01**
    - ✅ **Force SSL**
    - ✅ **HTTP/2 Support**
39. Bei **SSL Certificate** muss **LAB Webserver AUTH01** stehen.
40. Steht dort **None** oder nichts → **LAB Webserver AUTH01** auswählen, ✅ **Force SSL**, ✅ **HTTP/2 Support** → **Save**

    > Port 3000 ist der Standardport von Grafana im Container.

<img width="840" height="532" alt="image" src="https://github.com/user-attachments/assets/dd7cb67c-9051-4097-9b36-64ac8317da06" />

##### Nun Grafana-Administrator einrichten (CLIENT01, Edge)

41. `https://grafana.lab.local`
42. Melde dich mit dem Standardkonto an: Benutzername `admin`, Passwort `admin`
43. Grafana verlangt sofort ein neues Passwort → starkes Passwort setzen → im Passwort-Manager speichern → **Submit**

<img width="1465" height="538" alt="image" src="https://github.com/user-attachments/assets/101e6a58-bf3d-4b2b-a21c-003d55fe86d1" />

##### Nun Application und Provider in Authentik (CLIENT01: https://auth.lab.local/if/admin/)

44. **Applications → Applications** → **New Application**
45. **Application:**
    - **Name:** `Grafana`
    - **Slug:** `grafana`
    - **Launch URL:** `https://grafana.lab.local/`

    → **Next**
46. **Provider type:** **OAuth2/OpenID Connect** → **Next**
47. **Configure the Provider:**
    - **Authorization flow:** `default-provider-authorization-implicit-consent`
    - **Client type:** **Confidential**
    - **Client ID** und **Client Secret** kopieren und zwischenspeichern
    - **Redirect URIs:** **Strict** · Typ **Authorization** (falls angezeigt) · `https://grafana.lab.local/login/generic_oauth`
    - **Signing Key:** **authentik Self-signed Certificate**

    → **Next**
48. **Configure Bindings:** nichts → **Next** → **Submit**

<img width="832" height="117" alt="image" src="https://github.com/user-attachments/assets/9929866e-5bd1-41e2-8d78-434db109b807" />

##### Nun Generic OAuth in Grafana einschalten (CLIENT01, Grafana als admin)

49. Menü links (☰) → **Administration → Authentication**
50. Klicke auf **Generic OAuth**
51. Ausfüllen:

    | Feld | Wert |
    |------|------|
    | Display name | `Authentik` |
    | Client ID | aus Authentik |
    | Client secret | aus Authentik |
    | Scopes | `openid`, `profile`, `email` (jeden einzeln eingeben und mit <kbd>Enter</kbd> bestätigen) |
    | Auth URL | `https://auth.lab.local/application/o/authorize/` |
    | Token URL | `https://auth.lab.local/application/o/token/` |
    | API URL | `https://auth.lab.local/application/o/userinfo/` |
52. Klappe weiter unten **User mapping** auf:
    - **Login attribute path:** `preferred_username`
    - **Name attribute path:** `name`
    - **Allow sign up:** Schalter → einschalten
    - **Auto login:** Schalter → aus lassen
    - **Sign out redirect URL:** `https://auth.lab.local/application/o/grafana/end-session/`
53. → **Save and enable** (bzw. erst **Enabled** einschalten, dann **Save**)

##### Prüfen

54. In `https://grafana.lab.local` abmelden
55. Nun beim Login Page **Sign in with Authentik** auswählen
56. Wenn du in Grafana eingeloggt bist hat es geklappt

##### Nun Nextcloud installieren (SSH auf AUTH01)

57. Ordner anlegen:

    ```bash
    mkdir -p ~/docker/nextcloud && cd ~/docker/nextcloud
    ```
58. Compose-Datei erstellen:

    ```bash
    nano docker-compose.yml
    ```
59. Inhalt:

    ```yaml
    services:
      nextcloud:
        image: nextcloud:apache
        container_name: nextcloud
        restart: unless-stopped
        environment:
          NEXTCLOUD_TRUSTED_DOMAINS: nextcloud.lab.local
          TRUSTED_PROXIES: 172.16.0.0/12
          OVERWRITEPROTOCOL: https
          OVERWRITECLIURL: https://nextcloud.lab.local
        volumes:
          - nextcloud-data:/var/www/html
        networks:
          - proxy

    volumes:
      nextcloud-data:

    networks:
      proxy:
        external: true
    ```
60. Starten:

    ```bash
    docker compose up -d
    ```

##### Nun Proxy-Host in NPM (Laptop: http://10.10.10.20:81)

61. **Hosts → Proxy Hosts** → **Add Proxy Host**
62. **Details:**
    - **Domain** `nextcloud.lab.local`
    - **Scheme** `http`
    - **Forward Hostname** `nextcloud`
    - **Port** `80`
    - ✅ **Block Common Exploits**
    - ✅ **Websockets Support**
63. **SSL:**
    - **LAB Webserver AUTH01**
    - ✅ **Force SSL**
    - ✅ **HTTP/2 Support**
64. → **Save**

<img width="845" height="651" alt="image" src="https://github.com/user-attachments/assets/34e4596c-001a-4ea8-9512-a49667a77260" />

##### Nun DNS-Eintrag prüfen auf DC01

65. **Tools → DNS → DC01 → Forward-Lookupzonen → lab.local**: Der Eintrag **nextcloud** ist da, Typ **Alias (CNAME)**, Ziel `auth01.lab.local`.
66. Fehlt er: Rechtsklick **lab.local** → **Neuer Alias (CNAME)…** → **Aliasname** `nextcloud` → **Zielhost** `auth01.lab.local` → **OK**. ✅ erledigt

##### Nun Nextcloud einrichten (CLIENT01, Edge)

67. Schliess alle InPrivate-Fenster und öffne ein neues → `https://nextcloud.lab.local`
68. Administratorkonto anlegen:
    - **Benutzername:** `ncadmin`
    - **Passwort:** stark, im Passwort-Manager speichern
69. **Speicher & Datenbank** aufklappen (falls nötig) → **SQLite** → **Installieren**
70. Erscheint die Seite **Empfohlene Apps** → **Überspringen**

    > **Warum ncadmin statt admin:** So ist auf einen Blick klar, dass das der lokale Notfall-Administrator von Nextcloud ist und nicht ein Konto aus dem AD.

##### Nun SAML-Erweiterung installieren (Nextcloud als ncadmin)

71. Oben rechts auf das Profilbild → **Apps**
72. Suche (Lupe) → `SSO & SAML authentication`
73. Bei **SSO & SAML authentication** → **Herunterladen und aktivieren** (bzw. **Download and enable**)

<img width="1466" height="179" alt="image" src="https://github.com/user-attachments/assets/5c880acc-597e-4fe5-98ff-1b14e80f26f0" />

##### Nun Application und SAML-Provider in Authentik (CLIENT01: https://auth.lab.local/if/admin/)

74. **Applications → Applications** → **New Application**
75. **Application:**
    - **Name:** `Nextcloud`
    - **Slug:** `nextcloud`
    - **Launch URL:** `https://nextcloud.lab.local/`

    → **Next**
76. **Provider type:** **SAML Provider** → **Next**
77. **Configure the Provider:**

    | Feld | Wert |
    |------|------|
    | Authorization flow | `default-provider-authorization-implicit-consent` |
    | ACS URL | `https://nextcloud.lab.local/apps/user_saml/saml/acs` |
    | Audience | `https://nextcloud.lab.local/apps/user_saml/saml/metadata` |
    | Service Provider Binding | **Post** |
    | SLS URL | `https://nextcloud.lab.local/apps/user_saml/saml/sls` |
    | SLS Binding | **Redirect** |
    | Logout Method (falls angezeigt) | **Front-channel (Iframe)** |

    Unter **Advanced protocol settings**:
    - **Signing Certificate:** **authentik Self-signed Certificate**

    → **Next**
78. **Configure Bindings:** nichts → **Next** → **Submit**

<img width="820" height="214" alt="image" src="https://github.com/user-attachments/assets/5ac44089-5ff2-4caf-bff9-bfb55f964173" />

79. **Applications → Providers** → **Provider Nextcloud** (bzw. **Provider for Nextcloud**) anklicken
80. Bei **Download signing certificate** → **Download**
81. Öffne die heruntergeladene Datei mit dem Editor und kopiere den ganzen Inhalt, von `-----BEGIN CERTIFICATE-----` bis `-----END CERTIFICATE-----`.

##### Nun SAML in Nextcloud einrichten (Nextcloud als ncadmin)

82. (Authentik Admin) **Applications → Providers** → **Provider Nextcloud** anklicken
83. Auf der Übersicht oder in der Registerkarte **Metadata** steht die **Entity ID** bzw. der **Issuer**, zum Beispiel:

    ```text
    https://auth.lab.local/application/saml/nextcloud/metadata/
    ```

    Kopier diesen Wert.
84. Nextcloud öffnen
85. Profilbild → **Verwaltungseinstellungen** → links ganz unten **SSO & SAML-Autorisierung**
86. **Globale Einstellungen:** alle drei Schalter aus lassen
87. Unter **Registrierte Anbieter** ist **Anbieter 1** ausgewählt. Darunter steht **Konfiguriere: Anbieter 1**.
88. Abschnitt **«Allgemein»**

    | Feld | Wert |
    |------|------|
    | Attribut dem die UID zugeordnet werden soll | `http://schemas.goauthentik.io/2021/02/saml/uid` |
    | Optional den Namen des Identitätsanbieters anzeigen | `Authentik` |
89. Abschnitt **«Daten des Autorisierungsdienstes»** (der «Autorisierungsdienst» ist Authentik)

    | Feld | Wert |
    |------|------|
    | Identifikationsmerkmal des Autorisierungsdienstes (muss eine URI sein) | der Issuer aus Authentik bei Anwendung > Provider und dann Privider for Nextcloud der EntityID Aussteller, z. B. `https://auth.lab.local/application/saml/nextcloud/metadata/` |
    | URL-Ziel des Autorisierungsdienstes, an den der Dienstanbieter die Anmeldungsanfrage senden soll | `https://auth.lab.local/application/saml/nextcloud/` |
    | URL-Adresse des Autorisierungsdienstes, an den der Diensteanbieter die SLO-Anfrage senden soll | `https://auth.lab.local/application/saml/nextcloud/` |
    | URL-Adresse der SLO-Antwort des Autorisierungsdienstes | leer lassen |
    | Öffentliches X.509-Zertifikat des Identitätsanbieters | das Signaturzertifikat aus dem vorherigen Schritt einfügen, von `-----BEGIN CERTIFICATE-----` bis `-----END CERTIFICATE-----` |
    | idp_hint, extra_parameter | leer lassen |
90. Abschnitt **«Attribute zuordnen»**

    | Feld | Wert |
    |------|------|
    | Attribut dem der Anzeigename zugeordnet werden soll | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name` |
    | Attribut, dem die E-Mail-Adresse zugeordnet werden soll | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` |
91. Ganz unten → **Änderungen speichern**

> ⚠️ **Ab jetzt kommst du als ncadmin nur noch so hinein:**
>
> ```text
> https://nextcloud.lab.local/login?direct=1
> ```

##### Prüfen

92. InPrivate-Fenster → `https://nextcloud.lab.local`
93. Nextcloud leitet direkt zu Authentik weiter.
94. **Authentik:** `max.muster` → AD-Passwort → TOTP-Code
95. Du landest im Dashboard von Nextcloud, oben rechts mit dem Namen **Max Muster**.

##### Nun NAT-Adapter entfernen: Lab wieder vollständig isolieren

96. **AUTH01** herunterfahren
97. **VMware:** **AUTH01** → **VM → Settings…**
98. Markier **Network Adapter 2** (der mit NAT) → **Remove** → **OK**
99. Prüf, ob nur noch ein Netzwerkadapter da ist: **Network Adapter**, **Custom (VMnet2)**.
100. **AUTH01** starten


# Schritt 7

> Im Moment darf jeder AD-Benutzer, der sich bei Authentik anmelden kann, jede Anwendung öffnen. Das ändern wir jetzt: Jede Anwendung wird an ihre GG-App-Gruppe aus dem AD gebunden. Danach kommt nur noch hinein, wer in dieser Gruppe ist.

> **VMs:** DC01, SUBCA01, AUTH01, CLIENT01. Handy bereithalten: erika und hans richten beim ersten Login TOTP ein.

##### Nun Gruppen an die Anwendungen binden

> (**CLIENT01:** `https://auth.lab.local/if/admin/`, angemeldet als `akadmin`)

###### Portainer

1. Links **Applications → Applications** → auf den Namen **Portainer** klicken
2. Registerkarte **Policy / Group / User Bindings** (bzw. **Richtlinien-/Gruppen-/Benutzerbindungen**)
3. Auf **Create or Bind...** klicken
4. **Bind a group** wählen
   - **Group:** **GG-App-Portainer**
   - ✅ **Enabled** (aktiviert) bleibt an
5. → **Create** (bzw. **Erstellen**)
6. In der Liste der Bindungen steht jetzt **Group GG-App-Portainer**.

###### Grafana

7. Dasselbe bei **Grafana** → Gruppe **GG-App-Grafana**

###### Nextcloud

8. Dasselbe bei **Nextcloud** → Gruppe **GG-App-Nextcloud**

<img width="1127" height="198" alt="image" src="https://github.com/user-attachments/assets/6e9f739d-59dc-4ea8-ae19-d112860e2802" />

> **Warum wir die Gruppen direkt binden und keine eigene «Richtlinie» schreiben:** Eine Gruppenbindung ist die einfachste Regel: «Mitglied ja oder nein». Richtlinien (Policies) braucht man erst für kompliziertere Bedingungen, zum Beispiel nur zu Bürozeiten oder nur aus einem bestimmten Netz.

9. Links **Directory → Federation and Social login** → **LAB AD** → **Run sync again**

   Damit ist sicher, dass Authentik die aktuellen Gruppenmitgliedschaften aus dem AD kennt.

##### Prüfen

> **Wichtig für jeden Test:** Nimm für jeden Benutzer ein neues InPrivate-Fenster und schliess das vorherige ganz. Sonst bist du noch als der vorherige Benutzer bei Authentik angemeldet, und der Test zeigt ein falsches Ergebnis.

###### Test 1 – max.muster (IT)

10. Neues InPrivate-Fenster → `https://auth.lab.local` → `max.muster` → Passwort → TOTP
11. Auf der Startseite **My applications** siehst du alle drei Anwendungen.
12. Öffne nacheinander **Portainer**, **Grafana** und **Nextcloud** → überall Zugriff.

<img width="680" height="298" alt="image" src="https://github.com/user-attachments/assets/cfe58ed4-a0b4-4730-ac6e-465ac007136e" />

###### Test 2 – hans.muster (Vertrieb)

13. Neues InPrivate-Fenster → `https://auth.lab.local` → `hans.muster` → Passwort
14. Hans hat noch kein TOTP → QR-Code scannen und Code eingeben (wie bei max in Schritt 5)
15. **My applications** zeigt nur **Grafana** und **Nextcloud**. Portainer fehlt.
16. Gib trotzdem `https://portainer.lab.local` ein → **Login with OAuth**
17. Authentik zeigt **Permission denied** bzw. **Zugriff verweigert**. ✅ Die Gruppenregel greift.
18. `https://grafana.lab.local` und `https://nextcloud.lab.local` → Zugriff

<img width="432" height="285" alt="image" src="https://github.com/user-attachments/assets/4181beaa-e873-4e0f-bb62-92dbd8157c60" />

<img width="585" height="472" alt="image" src="https://github.com/user-attachments/assets/d16bb0da-1d45-49f4-972f-95ffcd0bc9eb" />

###### Test 3 – erika.musterfrau (HR)

19. Neues InPrivate-Fenster → `https://auth.lab.local` → `erika.musterfrau` → Passwort → TOTP einrichten
20. **My applications** zeigt nur **Nextcloud**
21. **Portainer** und **Grafana** → Zugriff verweigert. **Nextcloud** → Zugriff

<img width="339" height="300" alt="image" src="https://github.com/user-attachments/assets/05bd6805-545f-4e4c-8315-27b3518ed32a" />



Fertig.

