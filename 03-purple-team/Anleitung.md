# Schritte
| Schritt | Inhalt |
|:-------:|--------|
| 1 | Netz vollständig isolieren  |
| 2 | Wazuh (SIEM) aufsetzen, Agents plus Sysmon auf die Windows-VMs ausrollen |
| 3 | Absichtlich zwei Schwachstellen einbauen: ein schwaches Dienstkonto plus eine verwundbare Zertifikatsvorlage (ESC1) |


# Schritt 1

> Wir stellen sicher, dass keine der Lab-VMs eine Verbindung nach draussen hat, und wir laden die zwei Images (Wazuh plus Kali) herunter, solange wir noch dürfen. Dein Lab-Netz **VMnet2** ist schon seit der Grundinfrastruktur host-only. Wir prüfen das jetzt noch einmal gründlich, weil ab Schritt 4 echte Angriffswerkzeuge laufen.

##### Nun VMnet2 im Virtual Network Editor prüfen

1. **VMware Workstation** öffnen → Menü **Edit → Virtual Network Editor**
2. Falls die Schaltfläche **Change Settings** unten erscheint: darauf klicken (Administratorrechte)
3. In der Liste **VMnet2** anklicken. Unten muss stehen:

<img width="603" height="530" alt="image" src="https://github.com/user-attachments/assets/c1b81073-9a5b-4ca1-98e3-185daa791de7" />

##### Nun Netzwerkadapter aller VMs prüfen

4. VM in der Bibliothek anklicken (nicht starten) → Rechtsklick → **Settings**
5. Links **Network Adapter** anklicken
6. Rechts muss **Custom: VMnet2** gewählt sein. Steht dort **NAT**, **Bridged** oder ein anderes VMnet, stellst du es auf **VMnet2** um.
7. Gibt es in der Liste links einen zweiten **Network Adapter**: diesen anklicken → **Remove**.
8. **OK**

##### Nun Images auf dem Laptop herunterladen

- https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html
- https://www.kali.org/get-kali/#kali-virtual-machines


# Schritt 2

> Wir machen aus dem heruntergeladenen Wazuh-Image die VM **WAZUH01**, geben ihr die feste Adresse `10.10.10.30`, und öffnen zum ersten Mal das Wazuh-Dashboard. Wazuh ist unser SIEM: Es sammelt die Logs von den Windows-VMs, und erkennt daran später die Angriffe.

1. **VMware Workstation** → Menü **File → Open**
2. Die heruntergeladene Wazuh-OVA-Datei auswählen → **Open**
3. Im Import-Fenster:
   - **Name:** `WAZUH01`
   - **Storage path:** dein VM-Ordner (wie bei den anderen VMs)
4. **Import** klicken. Erscheint eine Meldung über «failed compliance / retry», klickst du auf **Retry**.
5. Nach dem Import die VM nicht starten. Rechtsklick auf **WAZUH01** → **Settings**
   - **Memory:** auf `6144 MB` stellen
   - **Processors:** auf `2` stellen
   - **Network Adapter:** auf **Custom: VMnet2** stellen. Einen zweiten Adapter, falls vorhanden → **Remove**.
6. **OK**

##### Nun Tastatur auf Schweiz stellen und feste IP 10.10.10.30 setzen

7. **WAZUH01** starten und warten, bis der Anmeldetext erscheint
   - **Benutzer:** `wazuh-user`
   - **Passwort:** `wazuh`
8. Gib diesen Befehl ein:

   ```bash
   sudo localectl set-keymap ch
   ```
9. Damit das Layout sofort gilt:

   ```bash
   sudo loadkeys ch
   ```
10. In VMware Rechtsklick auf **WAZUH01** → **Settings** → **Network Adapter** → unten rechts **Advanced…**
11. Bei **MAC Address** steht eine Adresse wie `00:0C:29:7C:19:D9`. Kopiere die Adresse
12. **Cancel** → **Cancel** (nichts ändern)
13. (**DC01**) **Server-Manager → Tools → DHCP**
14. **dc01.lab.local** → **IPv4** aufklappen → Rechtsklick auf **Bereich [10.10.10.0] LAB-Clients** → **Eigenschaften**
15. Registerkarte **Allgemein** → **Start-IP-Adresse:** `10.10.10.30` → **OK**
16. Unter dem Bereich Rechtsklick auf **Adresspool** → **Neuer Ausschlussbereich…**
17. **Start-IP-Adresse:** `10.10.10.31` · **End-IP-Adresse:** `10.10.10.99` → **Hinzufügen** → **Schliessen**

##### Reservierung anlegen (DC01)

18. Unter dem Bereich Rechtsklick auf **Reservierungen** → **Neue Reservierung…**
19. Ausfüllen:

    | Feld | Wert |
    |------|------|
    | Reservierungsname | `WAZUH01` |
    | IP-Adresse | `10.10.10.30` |
    | MAC-Adresse | deine MAC aus Punkt 8, ohne Doppelpunkte, z. B. `000C29ABCDEF` |
    | Beschreibung | `Wazuh SIEM` |
    | Unterstützte Typen | **Beide** |
20. **Hinzufügen** → **Schliessen**
21. (**DC01**) **DHCP-Konsole → dc01.lab.local → IPv4 → Bereich [10.10.10.0] → Adressleases**
22. In der Liste die Zeile mit `10.10.10.104` suchen (Name **wazuh** oder ähnlich)
23. Rechtsklick → **Löschen** → **Ja**
24. Kontrolle unter **Reservierungen**: Dort steht **[10.10.10.30] WAZUH01**.
25. Nun auf **WAZUH01**:

    ```bash
    sudo reboot
    ```

##### Wenn es immernoch nicht funktioniert:

###### Die echte ID von WAZUH01 ablesen

26. (**DC01**) **DHCP → IPv4 → Bereich [10.10.10.0] → Adressleases**
27. Zieh das Fenster breiter, bis die Spalte **Eindeutige ID** zu sehen ist.
28. Doppelklick auf die Zeile `10.10.10.103` (oder halt auf die aktuelle Reservierung) **wazuh.lab.local**. Falls sich nichts öffnet, liest du die ID direkt in der Spalte **Eindeutige ID** ab.
29. Schreib diese ID genau ab. Sie ist deutlich länger als die MAC-Adresse.

###### Reservierung korrigieren

30. Unter **Reservierungen** → Rechtsklick auf **[10.10.10.30] WAZUH01** → **Eigenschaften**
31. Im Feld **MAC-Adresse** die alte Adresse löschen und die lange ID aus Punkt 4 ohne Bindestriche eintragen
32. **OK**
33. nun auf **WAZUH01**:

    ```bash
    sudo reboot
    ```
34. jetzt

    ```bash
    ip -br a
    ```

    > Jetzt sollte man die IP `10.10.10.30` haben

##### Nun Dashboard öffnen und DNS-Eintrag prüfen

35. (**DC01**) **DNS-Manager → DC01 → Forward-Lookupzonen → lab.local**
36. Rechtsklick in die Liste → **Neuer Host (A oder AAAA)…** → Name `wazuh` → IP `10.10.10.30` → Haken bei **Verknüpften PTR-Eintrag erstellen** → **Host hinzufügen** → **Fertig**
37. Gibt es zwei Einträge «wazuh» mit verschiedenen IPs, löschst du den falschen mit Rechtsklick → **Löschen**.
38. **CLIENT01** starten und als `LAB\max.muster` anmelden
39. **Startmenü** → `cmd` → Eingabeaufforderung öffnen
40. ```cmd
    ipconfig /flushdns
    ```

    > Damit vergisst CLIENT01 alte Namensantworten.
41. ```cmd
    nslookup wazuh.lab.local
    ```

    > Unter **Name** muss `wazuh.lab.local` stehen und unter **Address** `10.10.10.30`.

##### Nun Passwort anpassen von admin

42. ```bash
    sudo find / -name "wazuh-passwords-tool.sh" 2>/dev/null
    ```

    > Pfad kopieren
43. ```bash
    sudo bash /usr/share/wazuh-indexer/tools/wazuh-passwords-tool.sh -u admin -p
    ```

    > Pfad anpassen
44. **Edge** öffnen → `https://wazuh.lab.local`
45. Edge zeigt eine Zertifikatswarnung. Klick **Erweitert** → **Weiter zu wazuh.lab.local (unsicher)**.
    > Wazuh bringt ein eigenes Zertifikat mit, das nicht von unserer PKI stammt. Wir binden es bewusst nicht an, weil das nicht zum Auftrag gehört.
46. Anmelden:
    - **Benutzer:** `admin`
    - **Passwort:** `DeinPasswort`

<img width="1029" height="781" alt="image" src="https://github.com/user-attachments/assets/fe262097-5377-47ea-bd5e-ec31c72877c8" />

##### Nun Vorbereitung für die Agents

###### Downloads (Laptop)

47. Leg auf dem Desktop den Ordner `Lab-Install` an. Darin legst du den Unterordner `Sysmon` an.
48. Öffne in Edge `https://packages.wazuh.com/production/5.x/windows/wazuh-agent-5.0.0.msi` und speichere die Datei in `Lab-Install`. Die Wazuh-Doku nennt genau diesen Link für `wazuh-agent-5.0.0.msi`. Der Agent muss die gleiche Version 5.0.0 haben wie dein Manager. documentation.wazuh.com
49. Öffne in Edge `https://learn.microsoft.com/de-de/sysinternals/downloads/sysmon` → **Sysmon herunterladen** → `Sysmon.zip`
50. Rechtsklick auf `Sysmon.zip` → **Alle extrahieren…** → Ziel `Desktop\Lab-Install\Sysmon` → **Extrahieren**
51. Öffne in Edge `https://github.com/SwiftOnSecurity/sysmon-config` → klick auf die Datei `sysmonconfig-export.xml` → oben rechts **Download raw file** → speichern in `Lab-Install\Sysmon`

###### Freigabe «Install» (DC01, als LAB\Administrator)

52. **Explorer → Dieser PC → Lokaler Datenträger (C:)** → Rechtsklick → **Neu → Ordner** → `Install`
53. Rechtsklick auf **Install** → **Eigenschaften** → Registerkarte **Freigabe** → **Erweiterte Freigabe…**
54. Setz den Haken bei **Diesen Ordner freigeben**. **Freigabename:** `Install`
55. **Berechtigungen** → **Jeder** bleibt mit **Lesen** → **Hinzufügen…** → `Domänen-Admins` → **Namen überprüfen** → **OK** → bei **Domänen-Admins** den Haken **Vollzugriff** setzen → **OK** → **OK** → **Schliessen**

##### Nun Zertifikat auf WAZUH01 ergänzen (WAZUH01)

> Auf WAZUH01 gibt es keine grafische Oberfläche.

56. Melde dich als `wazuh-user` an.
57. Schau nach, welche Adressen im Zertifikat stehen:

    ```bash
    sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
    ```

    > **Erwartet:** Du siehst eine alte Adresse wie `IP Address:10.10.10.104`, aber nicht `10.10.10.30`. Stehen `IP Address:10.10.10.30` und `DNS:wazuh.lab.local` schon drin, machst du direkt bei Punkt 22 weiter.
58. Stopp den Manager:

    ```bash
    sudo systemctl stop wazuh-manager
    sudo /var/wazuh-manager/bin/wazuh-manager-control status
    ```

    Endet eine Zeile mit `is running...`, gibst du zusätzlich ein:

    ```bash
    sudo /var/wazuh-manager/bin/wazuh-manager-control stop
    ```
59. Trag die neuen Adressen ein (auf der Schweizer Tastatur ist `|` <kbd>AltGr</kbd>+<kbd>7</kbd>):

    ```bash
    sudo touch /etc/wazuh-manager/local.env
    sudo sed -i -e '/^WAZUH_MANAGER_REMOTED_CERT_SANS=/d' -e '/^WAZUH_MANAGER_APID_CERT_SANS=/d' /etc/wazuh-manager/local.env
    echo 'WAZUH_MANAGER_REMOTED_CERT_SANS=IP:10.10.10.30,DNS:wazuh.lab.local' | sudo tee -a /etc/wazuh-manager/local.env
    echo 'WAZUH_MANAGER_APID_CERT_SANS=IP:10.10.10.30,DNS:wazuh.lab.local' | sudo tee -a /etc/wazuh-manager/local.env
    sudo chown root:root /etc/wazuh-manager/local.env
    sudo chmod 600 /etc/wazuh-manager/local.env
    sudo cat /etc/wazuh-manager/local.env
    ```

    > Jede der beiden Zeilen darf nur einmal vorkommen. Wazuh verlangt, dass jeder Schlüssel nur einmal in der Datei steht. documentation.wazuh.com
60. Verschieb die alten Zertifikate in eine Sicherung. Ein Zertifikatspaar, das nicht verschoben wird, behält laut Wazuh die alten Adressen.

    ```bash
    sudo mkdir -p /root/wazuh-certs-backup
    sudo mv /etc/wazuh-manager/certs/remoted.pem /etc/wazuh-manager/certs/remoted-key.pem /etc/wazuh-manager/certs/apid.pem /etc/wazuh-manager/certs/apid-key.pem /root/wazuh-certs-backup/
    ```

    documentation.wazuh.com
61. 💻 Lass die Zertifikate neu ausstellen:

    ```bash
    sudo /var/wazuh-manager/bin/wazuh-manager-resolve-credentials --install
    sudo /var/wazuh-manager/bin/wazuh-manager-certs stamp
    ```

    In der Ausgabe muss eine Zeile stehen, die mit `resolve-credentials: /etc/wazuh-manager/certs/remoted.pem: issued;` beginnt und die neue Adresse nennt. Fehlt diese Zeile, kopierst du die vier Dateien aus `/root/wazuh-certs-backup/` zurück nach `/etc/wazuh-manager/certs/`, startest den Manager und schickst mir einen Screenshot.
62. Start den Manager:

    ```bash
    sudo systemctl start wazuh-manager
    ```
63. Nun den Befehl

    ```bash
    sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
    ```

    > Jetzt müssen `IP Address:10.10.10.30` und `DNS:wazuh.lab.local` dastehen.
64. Prüf, ob der Manager läuft:

    ```bash
    sudo systemctl status wazuh-manager --no-pager
    ```

##### Enrollment-Token erstellen (CLIENT01, als LAB\max.muster)

65. Edge → `https://wazuh.lab.local` → Anmeldung als `admin`
66. Oben links das Menü ☰ → **Agents management → Enrollment tokens** → **Create enrollment token**
67. Füll das Formular so aus:

    | Feld | Was du einträgst |
    |------|------------------|
    | Address | `10.10.10.30` aus der Liste auswählen |
    | Port - optional | `1517` stehen lassen |
    | Path prefix - optional | `/wazuh-manager/` stehen lassen |
    | Remember address, port, and path prefix | Haken setzen |
    | Lifetime - optional | `30d` löschen, `7d` eintragen |
    | Enrollments allowed - optional | `0` löschen, `3` eintragen |
    | Description - optional | `LAB Windows-Agents DC01 SUBCA01 CLIENT01` |
    | Embed CA | Haken nicht setzen |
    | Without credential | Haken nicht setzen |
68. Unten auf die Schaltfläche zum Erstellen klicken.
69. Kopier das Token sofort in den Passwortmanager (Eintrag «Wazuh Enrollment-Token LAB») und schliess danach das Fenster. Das Token ist wie ein Passwort zu behandeln.
70. Snapshot auf **WAZUH01**: `WAZUH01-02-Zertifikat-1517`

<img width="1016" height="508" alt="image" src="https://github.com/user-attachments/assets/f4931ed5-1ebd-4b98-bea3-d761a6115ca1" />

##### Nun Agent und Sysmon auf DC01 und CLIENT01

###### Agent auf DC01 (DC01, als LAB\Administrator)

71. Explorer → `C:\Install` → Doppelklick auf `wazuh-agent-5.0.0.msi`
72. Im Setup-Assistenten die Lizenzbedingungen annehmen → **Install**. Die Benutzerkontensteuerung mit **Ja** bestätigen.
73. Am Ende den Haken **Run Agent configuration interface** setzen → **Finish**. Es öffnet sich das Fenster **Wazuh Agent Manager**.
74. Im **Wazuh Agent Manager**: Menü **Manage → Enroll**
75. Token aus dem Passwortmanager einfügen → **OK**. Als Agent-Name nimmt Wazuh automatisch den Computernamen **DC01**.
76. Menü **Manage → Start**
77. Menü **View → Logs**. In den letzten Zeilen muss `Token bootstrap: enrollment succeeded` stehen. Fenster schliessen.

###### Sysmon auf DC01 (DC01)

78. Startmenü → `cmd` eintippen → Rechtsklick auf **Eingabeaufforderung** → **Als Administrator ausführen**
79. Für die Installation von Sysmon gibt es keine Oberfläche:

    ```cmd
    cd /d C:\Install\Sysmon
    Sysmon64.exe -accepteula -i sysmonconfig-export.xml
    ```

    Am Schluss muss `Sysmon64 started.` stehen. Fenster schliessen.

###### Dateien auf CLIENT01 kopieren (CLIENT01)

80. Melde dich ab und als `LAB\Administrator` wieder an. Für die Installation braucht es Administratorrechte auf CLIENT01.
81. **Explorer → Dieser PC → Lokaler Datenträger (C:)** → Rechtsklick → **Neu → Ordner** → `Install`
82. Explorer → Adressleiste `\\dc01\Install` → <kbd>Enter</kbd> → alles markieren → **Kopieren** → in `C:\Install` einfügen

###### Agent auf CLIENT01 (CLIENT01)

83. Explorer → `C:\Install` → Doppelklick auf `wazuh-agent-5.0.0.msi`
84. Lizenzbedingungen annehmen → **Install** → Benutzerkontensteuerung mit **Ja** bestätigen
85. Haken **Run Agent configuration interface** setzen → **Finish**
86. **Manage → Enroll** → Token einfügen → **OK**
87. **Manage → Start**
88. **View → Logs** → `Token bootstrap: enrollment succeeded` muss dastehen → Fenster schliessen

###### Sysmon auf CLIENT01 (CLIENT01)

89. Startmenü → `cmd` → Rechtsklick → **Als Administrator ausführen**
90. ```cmd
    cd /d C:\Install\Sysmon
    Sysmon64.exe -accepteula -i sysmonconfig-export.xml
    ```

    Am Schluss muss `Sysmon64 started.` stehen.

###### Kontrolle im Dashboard (CLIENT01)

91. Edge → `https://wazuh.lab.local` → Anmeldung als `admin`
92. Menü ☰ → **Agents management → Summary**. Nach ein bis zwei Minuten stehen dort **DC01** und **CLIENT01** mit Status **Active**.
93. Menü ☰ → **Agents management → Enrollment tokens**. Beim Token «LAB Windows-Agents …» sind jetzt 2 von 3 Einschreibungen verbraucht.

    <img width="1017" height="775" alt="image" src="https://github.com/user-attachments/assets/66a187a5-275e-425e-ba49-fe51fa95721d" />

##### Nun Agent und Sysmon auf SUBCA01

> **Laufende VMs:** DC01 (2 GB) · WAZUH01 (6 GB) · SUBCA01 (2 GB) = 10 GB.

###### Dateien kopieren (SUBCA01)

94. **Explorer → Dieser PC → Lokaler Datenträger (C:)** → Rechtsklick → **Neu → Ordner** → `Install`
95. Explorer → Adressleiste `\\dc01\Install` → <kbd>Enter</kbd> → alles markieren → **Kopieren** → in `C:\Install` einfügen

###### Agent installieren und einschreiben (SUBCA01)

96. Explorer → `C:\Install` → Doppelklick auf `wazuh-agent-5.0.0.msi`
97. Lizenzbedingungen annehmen → **Install** → Benutzerkontensteuerung mit **Ja** bestätigen
98. Haken **Run Agent configuration interface** setzen → **Finish**
99. Im **Wazuh Agent Manager**: **Manage → Enroll** → Token aus dem Passwortmanager einfügen → **OK**
100. **Manage → Start**
101. **View → Logs** → `Token bootstrap: enrollment succeeded` muss dastehen → Fenster schliessen

###### Sysmon installieren (SUBCA01)

102. Startmenü → `cmd` → Rechtsklick auf **Eingabeaufforderung** → **Als Administrator ausführen**
103. ```cmd
     cd /d C:\Install\Sysmon
     Sysmon64.exe -accepteula -i sysmonconfig-export.xml
     ```

     Am Schluss muss `Sysmon64 started.` stehen. Fenster schliessen.

###### Kontrolle im Dashboard (SUBCA01)

104. Edge → `https://wazuh.lab.local` → bei der Zertifikatswarnung **Erweitert** → **Weiter zu wazuh.lab.local (unsicher)** → Anmeldung als `admin`
105. Menü ☰ → **Agents management → Summary**. Nach ein bis zwei Minuten:

     <img width="1016" height="504" alt="image" src="https://github.com/user-attachments/assets/d0a4cf69-b692-454c-90fe-693c336eea6f" />
106. Menü ☰ → **Agents management → Enrollment tokens**. Das Token «LAB Windows-Agents …» ist jetzt mit 3 von 3 aufgebraucht. Mehr Agents kann es nicht mehr einschreiben, du musst nichts weiter damit tun.

     <img width="980" height="149" alt="image" src="https://github.com/user-attachments/assets/a9e669c3-2a24-48ca-8475-c49a0c303d99" />

##### Nun Uhrzeit von WAZUH01 richtig stellen

###### Uhrzeit von WAZUH01 richtig stellen (WAZUH01 und VMware) ✅ erledigt

107. 💻 (**WAZUH01**) Prüf, ob die VMware Tools laufen:

     ```bash
     systemctl is-active vmtoolsd
     ```

     **Erwartet:** `active`
108. (**VMware**) Rechtsklick auf **WAZUH01** → **Settings…** → Registerkarte **Options** → **VMware Tools** → Haken bei **Synchronize guest time with host** setzen → **OK**
109. (**WAZUH01**) Lass die VMware Tools die Zeit einmal vom Laptop holen:

     ```bash
     sudo systemctl restart vmtoolsd
     ```
110. 10 Sekunden warten.
111. Vergleich die Zeit mit deinem Laptop:

     ```bash
     timedatectl
     ```

     - **Universal time** = Laptopzeit minus eine Stunde: richtig, weiter bei Punkt 7.
     - **Universal time** = Laptopzeit, die Uhr geht also eine Stunde vor: Punkt 6 machen.
     - **Universal time** = Laptopzeit minus zwei Stunden, die Uhr geht also nach: Eine Minute warten und Punkt 5 wiederholen. Die VMware Tools holen die Stunde auf.
112. Nur wenn die Uhr vorgeht, und nur einmal:

     ```bash
     sudo date -s "1 hour ago"
     ```

     Danach Punkt 5 wiederholen.
113. Die richtige Zeit als UTC in die Hardware-Uhr schreiben:

     ```bash
     sudo hwclock --systohc --utc
     timedatectl
     ```

     **Erwartet:** **Universal time** und **RTC time** liegen beide eine Stunde hinter deiner Laptopzeit.
114. Manager mit der richtigen Zeit neu starten:

     ```bash
     sudo systemctl restart wazuh-manager
     sudo systemctl status wazuh-manager --no-pager
     ```

     **Erwartet:** `active (running)`

##### Nun Sysmon-Protokoll in der Gruppe eintragen (SUBCA01, Edge, Dashboard als admin)

115. Edge → `https://wazuh.lab.local` → Anmeldung als `admin`
116. Menü ☰ → **Agents management → Groups** → in der Zeile **default** auf **Edit group configuration** klicken
117. Scroll ganz nach unten. Klick hinter das letzte `</agent_config>` und drück <kbd>Enter</kbd>.
118. Füg dort den Sysmon-Block ein. Das Ende der Datei sieht danach genau so aus:

     ```xml
     -->
       <agent_config>
     </agent_config>
     <agent_config os="Windows">
       <localfile>
         <location>Microsoft-Windows-Sysmon/Operational</location>
         <log_format>eventchannel</log_format>
       </localfile>
     </agent_config>
     ```

     → **Save**. Danach wartest du zwei Minuten.

##### Nun Einstellung auf DC01 prüfen und Agent neu starten

119. (**DC01**, als `LAB\Administrator`) Explorer → `C:\Program Files (x86)\ossec-agent\shared` → Rechtsklick auf `agent.conf` → **Öffnen mit → Editor**
120. Scroll ganz nach unten. Das Ende muss genau so aussehen wie aus dem vorherigen abschnitt
121. (**DC01**) Startmenü → **Wazuh Agent Manager** → Menü **Manage → Restart**
122. Zwei Minuten warten.
123. (**SUBCA01**) Dashboard → Menü ☰ → **Agents management → Summary** → **DC01** → **Configuration** → **Refresh**
124. Neben «Configuration» steht ein Zeitpunkt nach dem Neustart, zum Beispiel «Reported a minute ago».
125. Links unter **Log data analysis → Log collection**. Unter **Windows events logs** stehen jetzt vier Einträge:
     - `Application` (eventchannel)
     - `Security` (eventchannel)
     - `System` (eventchannel)
     - `Microsoft-Windows-Sysmon/Operational` (eventchannel)

##### Nun Testereignis auf SUBCA01 erzeugen (SUBCA01)

126. Startmenü → `Editor` eintippen → Editor öffnen → gleich wieder schliessen
127. **Ereignisanzeige → Anwendungs- und Dienstprotokolle → Microsoft → Windows → Sysmon → Operational**
128. Rechts unter **Aktionen** auf **Aktualisieren** klicken
129. Rechts unter **Aktionen** → **Suchen…** → **Suchen nach:** `notepad` → **Weitersuchen** → **Abbrechen**
130. Das gefundene Ereignis ist jetzt markiert. Unten im Reiter **Allgemein** scrollst du im Textfeld nach unten, bis du diese Zeilen siehst:

     ```text
     Image: C:\Windows\System32\notepad.exe
     ```

     <img width="629" height="435" alt="image" src="https://github.com/user-attachments/assets/6ec80e86-fd38-47b3-8401-930080a0f5a1" />

##### Nun Testereignis im Dashboard suchen (SUBCA01, Dashboard)

131. **Discover** → Indexmuster `wazuh-events-v5*` → Zeitraum **Last 4 hours**
132. Suchleiste ganz leeren → **Refresh**. Die 11 160 Ereignisse erscheinen wieder, links steht die Feldliste.
133. Links im Suchfeld über der Feldliste `agent` eintippen. Es erscheinen ein paar Felder mit «agent» im Namen.
134. Klick auf das Feld, das auf `.name` endet, zum Beispiel `wazuh.agent.name`. Es öffnet sich eine Liste der häufigsten Werte. Dort stehen Agent-Namen, zum Beispiel **DC01**, **SUBCA01** oder der Name von WAZUH01 selbst.
135. Klick neben **SUBCA01** auf die Lupe mit dem Plus. Unter der Suchleiste erscheint ein Filter, und du siehst nur noch Ereignisse von SUBCA01.
136. Links im Suchfeld über der Feldliste das Wort `dataset` eintippen. Das Feld `event.dataset` erscheint.
137. Klick auf `event.dataset`. In der Liste der häufigsten Werte stehen Datenquellen, zum Beispiel `security`, `system` und ein Wert mit `sysmon` im Namen. Klick neben dem Sysmon-Wert auf die Lupe mit dem Plus. Jetzt siehst du nur noch die Sysmon-Ereignisse von SUBCA01.
138. Links im Suchfeld der Feldliste `process.name` eintippen → auf das Feld klicken. Steht dort `notepad.exe`, klickst du daneben auf die Lupe mit dem Plus. Sonst gibst du in der Suchleiste `process.name:notepad.exe` ein → <kbd>Enter</kbd>. Das Notepad-Ereignis erscheint. Klapp es mit dem Pfeil links auf.

<img width="1022" height="426" alt="image" src="https://github.com/user-attachments/assets/51056462-a9ad-43f1-9875-2c892039b960" />



# Schritt 3

> **Laufende VMs:** DC01 · WAZUH01 · CLIENT01

> Wir erstellen die GPO **LAB-Audit-DC** und verknüpfen sie mit der OU **Domain Controllers**. Darin schalten wir die erweiterte Überwachung für Anmeldungen, Kerberos und Kontoänderungen ein, jeweils für Erfolg und Fehler. Danach lösen wir eine fehlgeschlagene Anmeldung aus und prüfen, ob DC01 sie protokolliert und Wazuh sie bekommt.

##### Nun GPO erstellen und verknüpfen

1. (**VMware Workstation**) Starte **DC01** und warte, bis der Anmeldebildschirm erscheint. Starte danach **WAZUH01** und zuletzt **CLIENT01**.
2. (**DC01**) Melde dich mit deinem Domänen-Admin-Konto an.
3. (**DC01**) Klicke im Server-Manager auf **Tools → Gruppenrichtlinienverwaltung**.
4. (**DC01**) Klappe links **Gesamtstruktur: lab.local → Domänen → lab.local** auf.
5. (**DC01**) Klicke mit der rechten Maustaste auf den Ordner **Domain Controllers** → **Gruppenrichtlinienobjekt in dieser Domäne erstellen und hier verknüpfen…**
6. (**DC01**) Gib bei **Name:** `LAB-Audit-DC` ein → **OK**.
7. (**DC01**) Klicke links mit der linken Maustaste auf den Ordner **Domain Controllers** (nicht auf **LAB-Audit-DC** darunter).
8. (**DC01**) Klicke rechts auf die Registerkarte **Verknüpfte Gruppenrichtlinienobjekte**. Dort stehen zwei Zeilen:
   - **Default Domain Controllers Policy** → Verknüpfungsreihenfolge 1
   - **LAB-Audit-DC** → Verknüpfungsreihenfolge 2
9. (**DC01**) Klicke in dieser Liste auf die Zeile **LAB-Audit-DC**.
10. (**DC01**) Links neben der Liste sind vier Pfeil-Schaltflächen untereinander. Klicke auf die oberste (Doppelpfeil nach oben). **LAB-Audit-DC** hat jetzt Verknüpfungsreihenfolge 1.

    <img width="781" height="273" alt="image" src="https://github.com/user-attachments/assets/45498fc9-ca65-4e4a-942d-0f844c537729" />

##### Nun Erweiterte Überwachung einstellen

11. (**DC01**) Klicke links mit der rechten Maustaste auf **LAB-Audit-DC** (unter **Domain Controllers**) → **Bearbeiten…** Der Gruppenrichtlinienverwaltungs-Editor öffnet sich.
12. (**DC01**) Klappe auf: **Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Erweiterte Überwachungsrichtlinienkonfiguration → Überwachungsrichtlinien**.
13. (**DC01**) Klicke auf **Kontoanmeldung**. Mache bei jeder der drei folgenden Einstellungen dasselbe: Doppelklick → Häkchen bei **Folgende Überwachungsereignisse konfigurieren:** → Häkchen bei **Erfolg** und bei **Fehler** → **OK**.
    - **Anmeldeinformationen überprüfen überwachen**
    - **Kerberos-Authentifizierungsdienst überwachen**
    - **Kerberos-Dienstticketvorgänge überwachen**

    <img width="512" height="122" alt="image" src="https://github.com/user-attachments/assets/8d322f40-e6f8-4f76-a13b-993deb684e28" />
14. (**DC01**) Klicke auf **Kontoverwaltung**. Mache bei diesen drei Einstellungen dasselbe bei Kontoanmeldung:
    - **Computerkontoverwaltung überwachen**
    - **Sicherheitsgruppenverwaltung überwachen**
    - **Benutzerkontenverwaltung überwachen**

    <img width="470" height="195" alt="image" src="https://github.com/user-attachments/assets/afd94df2-33b3-4996-afda-9b350c7d02da" />
15. Klicke auf **An-/Abmelden** → Doppelklick auf **Anmelden überwachen** → Häkchen bei **Konfigurieren**, **Erfolg** und **Fehler** → **OK**.

    <img width="456" height="283" alt="image" src="https://github.com/user-attachments/assets/c2afc323-78a1-446e-b139-631fe8809456" />
16. Klicke auf **Berechtigungen** → Doppelklick auf **Sensible Verwendung von Rechten überwachen** → Häkchen bei **Konfigurieren**, **Erfolg** und **Fehler** → **OK**.

    <img width="473" height="107" alt="image" src="https://github.com/user-attachments/assets/c639afc4-acd0-4a2c-b4b6-481fea5bc1af" />

##### Nun Unterkategorien erzwingen

17. Klappe im gleichen Editor auf: **Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Lokale Richtlinien → Sicherheitsoptionen**.
18. Doppelklick auf die Einstellung, die mit **Überwachung: Erzwingen von Überwachungsrichtlinien-Unterkategorieeinstellungen (Windows Vista oder höher)…** beginnt.
19. (**DC01**) Häkchen bei **Diese Richtlinieneinstellung definieren** → **Aktiviert** → **OK**.

    <img width="488" height="61" alt="image" src="https://github.com/user-attachments/assets/c115fc80-c099-4a1d-866b-afe408562889" />
20. Schliesse den Gruppenrichtlinienverwaltungs-Editor.
21. Klicke auf **Start**, tippe `cmd`, klicke mit der rechten Maustaste auf **Eingabeaufforderung** → **Als Administrator ausführen**.

    ```cmd
    gpupdate /force
    ```

##### Nun Überwachung auf SUBCA01

> **VMs für diesen Teil:** DC01 + WAZUH01 laufen weiter. CLIENT01 herunterfahren, danach SUBCA01 starten.

22. **Server-Manager → Tools → Gruppenrichtlinienverwaltung**.
23. Klappe **Gesamtstruktur: lab.local → Domänen → lab.local → LAB** auf.
24. Rechtsklick auf den Ordner **Server** → **Gruppenrichtlinienobjekt in dieser Domäne erstellen und hier verknüpfen…**
25. **Name:** `LAB-Audit-SUBCA01` → **OK**.

    <img width="728" height="370" alt="image" src="https://github.com/user-attachments/assets/fc44a561-8ce5-46b8-b493-46fc1f65d03b" />

##### Nun Überwachung in der GPO einstellen

26. (**DC01**) Rechtsklick auf **LAB-Audit-SUBCA01** (unter **Server**) → **Bearbeiten…**
27. (**DC01**) Klappe auf: **Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Erweiterte Überwachungsrichtlinienkonfiguration → Überwachungsrichtlinien**.
28. (**DC01**) Klicke auf **Objektzugriff** → Doppelklick auf **Zertifizierungsdienste überwachen** → Häkchen bei **Folgende Überwachungsereignisse konfigurieren:** → **Erfolg** und **Fehler** → **OK**.

    <img width="488" height="326" alt="image" src="https://github.com/user-attachments/assets/2f89f8e7-a869-4d73-89e5-bd2e17ae5db8" />
29. Klicke auf **An-/Abmelden** → Doppelklick auf **Anmelden überwachen** → Häkchen bei **Konfigurieren**, **Erfolg** und **Fehler** → **OK**.

    <img width="455" height="76" alt="image" src="https://github.com/user-attachments/assets/053508ba-e5bd-41c6-acb2-c847cdfcad3f" />
30. Klappe auf: **Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Lokale Richtlinien → Sicherheitsoptionen**.
31. (**DC01**) Doppelklick auf **Überwachung: Erzwingen von Überwachungsrichtlinien-Unterkategorieeinstellungen (Windows Vista oder höher)…** → Häkchen bei **Diese Richtlinieneinstellung definieren** → **Aktiviert** → **OK**.

    <img width="475" height="58" alt="image" src="https://github.com/user-attachments/assets/a561fdfc-d24f-4ed9-8d2e-8e6e00c07b47" />
32. Schliesse den Gruppenrichtlinienverwaltungs-Editor.

##### Nun Richtlinie auf SUBCA01 anwenden

33. Melde dich mit deinem Domänen-Admin-Konto an.
34. **Start** → `cmd` tippen → Rechtsklick auf **Eingabeaufforderung** → **Als Administrator ausführen**.

    ```cmd
    gpupdate /force
    ```
35. Warte auf `Die Aktualisierung der Computerrichtlinie wurde erfolgreich abgeschlossen.` Lass das Fenster offen.


Nun Schwaches Dienstkonto svc-sql anlegen
(DC01) Server-Manager → Tools → Active Directory-Benutzer und -Computer.
(DC01) Klappe lab.local → LAB auf → Rechtsklick auf Dienstkonten → Neu → Benutzer.
(DC01) Vorname: svc-sql. Benutzeranmeldename: svc-sql → Weiter.
(DC01) Setze ein schwaches Passwort, das in einer Standard-Wortliste vorkommt (die prüfst du in Teil 3d auf Kali). Für den Start eignet sich ein Wort mit Zahl, z. B. nach dem Muster Sommer2023. Es muss die Komplexitätsregeln erfüllen (Gross-, Kleinbuchstabe, Zahl, mindestens 7 Zeichen).
(DC01) Häkchen nur bei Kennwort läuft nie ab. Alle anderen Häkchen leer → Weiter → Fertig stellen. 
(DC01) Start → cmd → Rechtsklick Eingabeaufforderung → Als Administrator ausführen.
(DC01) SPN setzen:
setspn -S MSSQLSvc/sql01.lab.local:1433 svc-sql

> Der Rechner sql01 muss nicht existieren. Für Kerberoasting zählt nur, dass der SPN am Konto hängt.


Nun erwundbare Vorlage LAB-ESC1 erstellen
(SUBCA01) Rechtsklick auf Start → Ausführen → certtmpl.msc → OK. Die Zertifikatvorlagenkonsole öffnet sich.
(SUBCA01) Suche in der Liste die Vorlage Benutzer → Rechtsklick → Vorlage duplizieren.
(SUBCA01) Registerkarte Allgemein: Anzeigename der Vorlage: LAB-ESC1. Entferne das Häkchen bei In Active Directory veröffentlichen (sonst käme das Zertifikat ins AD).
(SUBCA01) Registerkarte Antragstellername: Wähle Im Antrag angeben. Bestätige die Sicherheitswarnung mit OK. 
(SUBCA01) Registerkarte Ausstellungsvoraussetzungen: Das Häkchen bei Genehmigung des Zertifikatregistrierungs-Managers muss leer sein.
(SUBCA01) Registerkarte Erweiterungen: Klicke auf Anwendungsrichtlinien → Bearbeiten. In der Liste muss Clientauthentifizierung stehen. Falls nicht, mit Hinzufügen ergänzen → OK.
(SUBCA01) Registerkarte Sicherheit: Klicke auf Domänen-Benutzer. Falls nicht vorhanden, mit Hinzufügen → Domänen-Benutzer → Namen überprüfen → OK. Setze bei Domänen-Benutzer die Häkchen bei Lesen und Registrieren. Das Häkchen bei Automatisch registrieren bleibt leer. 
(SUBCA01) Übernehmen → OK. Schliesse die Zertifikatvorlagenkonsole.



Nun KALI aufsetzen
(SUBCA01) Start → Ein/Aus → Herunterfahren. Warte, bis die VM aus ist.
(DC01) läuft weiter.
(Laptop) Entpacke das heruntergeladene Kali-VMware-Archiv in einen eigenen Ordner bei deinen anderen VMs.
(VMware Workstation) File → Open… → wähle die Datei mit der Endung .vmx aus dem entpackten Ordner → Open.
(VMware Workstation) Rechtsklick auf die neue VM Kali → Settings…
Memory: 4 GB
Processors: 2
Network Adapter: auf Custom: VMnet2 stellen.
Falls ein zweiter Netzwerkadapter (NAT oder Bridged) vorhanden ist: markieren → Remove.
→ OK → 📸 Screenshot 89
(VMware Workstation) Starte KALI. Wenn VMware fragt, ob du die VM verschoben oder kopiert hast, wähle I Copied It.

Nun Anmelden und Tastatur
(KALI) Melde dich an: Benutzer kali, Passwort kali.
(KALI) Öffne oben links Anwendungen → Einstellungen → Tastatur → Registerkarte Layout.
(KALI) Entferne das Häkchen bei Standardeinstellungen des Systems verwenden → Hinzufügen → German (Switzerland) → wähle es und schiebe es mit Nach oben an die erste Stelle. Entferne das englische Layout mit Entfernen.


Nun Feste IP 10.10.10.66
(KALI) Klicke oben rechts auf das Netzwerk-Symbol → Edit Connections… (Verbindungen bearbeiten).
(KALI) Wähle Wired connection 1 → klicke unten auf das Zahnrad (Bearbeiten).
(KALI) Registerkarte IPv4 Settings:
Method: auf Manual stellen.
Klicke bei Addresses auf Add und trage ein:
Address: 10.10.10.66
Netmask: 24
Gateway: leer lassen
DNS servers: 10.10.10.10
→ Save 
(KALI) Klicke oben rechts auf das Netzwerk-Symbol → schalte Wired connection 1 einmal aus und wieder ein, damit die neue Adresse gilt.


## Fertig 
> Nun Angriffe durchführen




























