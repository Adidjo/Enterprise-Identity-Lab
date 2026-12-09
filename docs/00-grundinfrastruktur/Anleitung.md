## VMware Netz einrichten
1. Gehe in **VMware Workstation** auf **Edit** dann auf **virtual network Editor**
2. Klicke auf **Add Network…**
3. Wähle im kleinen Fenster **VMnet2** aus und klicke **OK**. VMnet2 erscheint jetzt in der Liste.
4. Klicke in der Liste auf **VMnet2**, damit die Zeile markiert ist.
5. Wähle unten **Host-only (connect VMs internally in a private network)**.
6. Lass **Connect a host virtual adapter to this network** angehakt.
7. Entferne den Haken bei **Use local DHCP service to distribute IP address to VMs**.
8. Trage bei **Subnet IP** `10.10.10.0` ein.
9. Trage bei **Subnet mask** `255.255.255.0` ein.
10. Klicke auf **Apply** und danach auf **OK**.

<img width="601" height="531" alt="image" src="https://github.com/user-attachments/assets/8ea426ca-59e0-47e4-8f22-5abdb542c36d" />


## Windows Server einrichten (DC01)

1. Lade **Windows Server 2025 Evaluation** als ISO herunter. Du findest es im **Microsoft Evaluation Center**. Die Testversion ist gratis und läuft 180 Tage.
2. Klicke in VMware auf **File → New Virtual Machine…**
3. Wähle **Typical (recommended)** → **Next**.
4. Wähle **I will install the operating system later** → **Next**.
5. Wähle bei **Guest operating system** **Microsoft Windows** und als Version **Windows Server 2025** → **Next**.
6. Gib als **Virtual machine name** `DC01` ein → **Next**.
7. Stelle die **Maximum disk size** auf `60 GB` und wähle **Store virtual disk as a single file** → **Next**.
8. Klicke auf **Customize Hardware…** und stelle Folgendes ein:
   - **Memory:** `2048 MB`
   - **Processors:** `2`
   - **New CD/DVD:** wähle **Use ISO image file** und dann die heruntergeladene Windows-Server-ISO
   - **Network Adapter:** wähle **Custom: Specific virtual network** und dann **VMnet2**
9. **Close** → **Finish**.
10. Wähle **DC01** aus und klicke auf **Power on this virtual machine**.
11. Erscheint «Press any key to boot from CD or DVD», klicke sofort ins VM-Fenster und drück eine Taste.
12. Wähle Sprache und Tastatur **Deutsch (Schweiz)** → **Weiter**.
13. Wähle **Windows Server installieren** und bestätige die Hinweise mit **Weiter**.
14. Wähle als Edition **Windows Server 2025 Standard Evaluation (Desktopdarstellung)** → **Weiter**.
15. Lizenzbedingungen → **Akzeptieren**.
16. Wähle **Laufwerk 0 – Nicht zugewiesener Speicherplatz** → **Weiter** → **Installieren**.
17. Warte, bis die VM neu startet. Das dauert ungefähr 10 bis 15 Minuten.
18. Setze ein Administrator-Passwort und speichere es in deinem Passwort-Manager. Es kommt nicht ins Repo.
19. Melde dich an. In der VM drückst du dafür in VMware <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Insert</kbd> statt <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Del</kbd>.
20. Klicke in VMware auf **VM → Install VMware Tools…**
21. Öffne in der VM den Explorer → DVD-Laufwerk und starte `setup64.exe`.
22. Wähle **Typical**, klicke **Install** und starte danach neu.
23. **VM → Snapshot → Take Snapshot…** → Name: `DC01-01-Windows-installiert`
24. Klicke im Server-Manager links auf **Lokaler Server**.
25. Klicke neben **Ethernet0** auf den blauen Link, zum Beispiel «Von DHCP zugewiesene IPv4-Adresse…».
26. Mach im Fenster **Netzwerkverbindungen** einen Rechtsklick auf **Ethernet0** und wähle **Eigenschaften**.
27. Doppelklicke auf **Internetprotokoll, Version 4 (TCP/IPv4)**.
28. Wähle **Folgende IP-Adresse verwenden** und trag ein:
    - **IP-Adresse:** `10.10.10.10`
    - **Subnetzmaske:** `255.255.255.0`
    - **Standardgateway:** leer lassen
29. Wähle **Folgende DNS-Serveradressen verwenden** und trag ein:
    - **Bevorzugter DNS-Server:** `127.0.0.1`
    - **Alternativer DNS-Server:** leer lassen
30. Klicke **OK** → **Schliessen** und schliess das Fenster **Netzwerkverbindungen**.
31. Klicke im Server-Manager unter **Lokaler Server** neben **Zeitzone** auf den Link.
32. Stell **(UTC+01:00) Amsterdam, Berlin, Bern, Rom, Stockholm, Wien** ein → **OK**.
33. Klicke im Server-Manager neben **Computername** auf den Link (zum Beispiel WIN-ABC123…).
34. Klicke im Fenster **Systemeigenschaften** auf **Ändern…**
35. Gib als Computername `DC01` ein → **OK** → **OK**.
36. Klicke auf **Schliessen** → **Jetzt neu starten**.
37. VM → Snapshot → Take Snapshot… → Name: `DC01-02-Name-IP`

#### Rollen AD DS, DNS und DHCP installieren
1. Klicke im Server-Manager oben rechts auf **Verwalten → Rollen und Features hinzufügen**.
2. **Vorbemerkungen** → **Weiter**.
3. **Installationstyp:** **Rollenbasierte oder featurebasierte Installation** → **Weiter**.
4. **Serverauswahl:** **DC01** ist markiert und hat die IP `10.10.10.10` → **Weiter**.
5. **Serverrollen:** Hake diese drei Rollen an:
   - **Active Directory-Domänendienste** → im Popup **Features hinzufügen**
   - **DHCP-Server** → im Popup **Features hinzufügen**
   - **DNS-Server** → im Popup **Features hinzufügen**

   → **Weiter**.
6. **Features:** Nichts zusätzlich anhaken → **Weiter**.
7. Auf den Infoseiten zu **AD DS**, **DHCP-Server** und **DNS-Server** jeweils → **Weiter**.
8. **Bestätigung:** Prüf, ob alle drei Rollen in der Liste stehen → **Installieren**.
9. Warte, bis «Installation erfolgreich» erscheint. Das dauert etwa 3 bis 5 Minuten.
10. → **Schliessen**.
11. **VM → Snapshot → Take Snapshot…** → Name: `DC01-03-Rollen-installiert`
12. Klicke im Server-Manager auf die gelbe Fahne ⚠️ → **Server zu einem Domänencontroller heraufstufen**.
13. Wähle **Neue Gesamtstruktur hinzufügen**.
14. Gib als **Name der Stammdomäne** `lab.local` ein → **Weiter**.
15. Lass beide Funktionsebenen so, wie sie vorgeschlagen werden.
16. Diese Haken müssen gesetzt sein:
    - ✅ **DNS-Server (Domain Name System)**
    - ✅ **Globaler Katalog (GC)** (ist grau, das ist normal)
    - ☐ **Schreibgeschützter Domänencontroller (RODC)** bleibt leer
17. Gib das DSRM-Kennwort zweimal ein und speichere es im Passwort-Manager, nicht im Repo → **Weiter**.
18. Oben erscheint eine gelbe Warnung: «Eine Delegierung für diesen DNS-Server kann nicht erstellt werden…»
19. Hake nichts an → **Weiter**.
20. Der NetBIOS-Domänenname ist automatisch `LAB`. Prüf ihn und klicke **Weiter**.
21. Lass die Standardpfade stehen → **Weiter**.
22. Kontrollier die Zusammenfassung: Neue Gesamtstruktur, `lab.local`, NetBIOS `LAB`, DNS-Server ✓, Globaler Katalog ✓ → **Weiter**.
23. Dann → **Installieren**.
24. Die VM startet danach automatisch neu. Das dauert etwa 5 bis 10 Minuten.
25. Klicke im Anmeldebildschirm auf **Anderer Benutzer**, falls nötig.
26. Melde dich als `LAB\Administrator` an. Das Passwort ist dasselbe wie das bisherige lokale Administrator-Passwort.
    > **Warum:** Der lokale Administrator wird beim Heraufstufen automatisch zum Domänen-Administrator.
27. Die erste Anmeldung dauert länger («Bitte warten…»). Das ist normal.
28. **VM → Snapshot → Take Snapshot…** → Name: `DC01-04-Domaene-lab-local`

#### DHCP einrichten

1. Klicke im Server-Manager auf die gelbe Fahne ⚠️ → **DHCP-Konfiguration abschliessen**.
2. **Beschreibung** → **Weiter**.
3. **Autorisierung:** Wähle **Anmeldeinformationen des folgenden Benutzers verwenden**. Dort steht `LAB\Administrator` → **Commit**.
4. **Zusammenfassung:** Bei beiden Punkten muss **Fertig** stehen:
   - Sicherheitsgruppen erstellen: **Fertig**
   - DHCP-Server autorisieren: **Fertig**
5. → **Schliessen**.
6. Klicke im Server-Manager auf **Tools → DHCP**.
7. Klappe links **dc01.lab.local** auf. Mach einen Rechtsklick auf **IPv4** → **Neuer Bereich…**
8. **Willkommen** → **Weiter**.
9. **Bereichsname:**
   - **Name:** `LAB-Clients`
   - **Beschreibung:** `Adressen für Clients im Lab`

   → **Weiter**
10. **IP-Adressbereich:**
    - **Startadresse:** `10.10.10.100`
    - **Endadresse:** `10.10.10.200`
    - **Länge:** `24` (die Subnetzmaske `255.255.255.0` füllt sich selbst aus)

    → **Weiter**
11. **Ausschlüsse und Verzögerung:** Nichts eintragen → **Weiter**.
12. **Leasedauer:** Lass `8 Tage` stehen → **Weiter**.
13. **DHCP-Optionen konfigurieren:** **Ja, diese Optionen jetzt konfigurieren** → **Weiter**.
14. **Router (Standardgateway):** Leer lassen → **Weiter**.
15. **Domänenname und DNS-Server:**
    - **Übergeordnete Domäne:** `lab.local`
    - In der Liste der DNS-Server darf nur `10.10.10.10` stehen. Steht dort eine andere Adresse, markier sie und klicke **Entfernen**. Fehlt `10.10.10.10`, trag die Adresse ein und klicke **Hinzufügen**.

    → **Weiter**
16. **WINS-Server:** Leer lassen → **Weiter**.
17. **Bereich aktivieren:** **Ja, diesen Bereich jetzt aktivieren** → **Weiter** → **Fertig stellen**.

<img width="893" height="263" alt="image" src="https://github.com/user-attachments/assets/eca4a762-a2ee-477f-b947-c90bddfa4a80" />

#### DNS Reverse-Lookupzone

1. Klicke im Server-Manager auf **Tools → DNS**.
2. Klappe links **DC01** auf.
3. Mach einen Rechtsklick auf **Reverse-Lookupzonen** → **Neue Zone…**
4. **Willkommen** → **Weiter**.
5. **Zonentyp:**
   - ● **Primäre Zone**
   - ✅ **Zone in Active Directory speichern**

   → **Weiter**
6. **Active Directory-Zonenreplikationsbereich:**
   - ● **Auf allen DNS-Servern, die auf Domänencontrollern in dieser Domäne ausgeführt werden: lab.local**

   → **Weiter**
7. **Name der Reverse-Lookupzone:** ● **IPv4-Reverse-Lookupzone** → **Weiter**.
8. **Netzwerk-ID:** Gib `10.10.10` ein. Darunter erscheint automatisch der Zonenname `10.10.10.in-addr.arpa` → **Weiter**.
   > (Die Zone wird «rückwärts» geschrieben, weil DNS Namen von hinten nach vorne liest.)
9. **Dynamisches Update:** ● **Nur sichere dynamische Updates zulassen** → **Weiter**.
10. → **Fertig stellen**.

##### B) Eintrag für DC01 erstellen

11. Klappe links **Forward-Lookupzonen → lab.local** auf.
12. Doppelklicke rechts auf den Eintrag **dc01** (Typ **Host (A)**, Daten `10.10.10.10`).
13. Hake ✅ **Entsprechenden Zeigereintrag (PTR) aktualisieren** an → **OK**.
14. **VM → Snapshot → Take Snapshot…** → Name: `DC01-06-DNS-Reverse`


<img width="415" height="233" alt="image" src="https://github.com/user-attachments/assets/beae7d6e-30e8-4c93-ab86-89f75310cc8c" />



## CLIENT01 einrichten

1. Klicke in VMware auf **File → New Virtual Machine…**
2. Wähle **Typical (recommended)** → **Next**.
3. Wähle **I will install the operating system later** → **Next**.
4. Wähle als **Guest operating system** **Microsoft Windows** und als Version **Windows 11 x64** → **Next**.
5. Gib als **Virtual machine name** `CLIENT01` ein → **Next**.
6. **Encryption Information:**
   - ● **Only the files needed to support a TPM are encrypted**
   - Setz ein Passwort und speichere es im Passwort-Manager.
   - ✅ **Remember the password on this machine in Credential Manager**

   → **Next**
7. Stelle die **Maximum disk size** auf `64 GB` und wähle **Store virtual disk as a single file** → **Next**.
   > (Windows 11 verlangt mindestens 64 GB.)
8. Klicke auf **Customize Hardware…** und stelle Folgendes ein:
   - **Memory:** `4096 MB` (Windows 11 braucht mindestens 4 GB)
   - **Processors:** `2`
   - **New CD/DVD:** **Use ISO image file** und dann die ISO von **Windows 11 Enterprise Evaluation**
   - **Network Adapter:** **Custom: Specific virtual network** und dann **VMnet2**
9. **Close** → **Finish**.
10. Starte **CLIENT01** mit **Power on this virtual machine**.
11. Erscheint «Press any key to boot from CD or DVD», klicke sofort ins Fenster und drück eine Taste.
12. Stell Sprache und Tastatur auf **Deutsch (Schweiz)** → **Weiter**.
13. Wähle **Windows 11 installieren**, hake **Ich stimme zu…** an → **Weiter**.
14. Lizenzbedingungen → **Akzeptieren**.
15. Wähle **Laufwerk 0 – Nicht zugewiesener Speicherplatz** → **Weiter** → **Installieren**.
16. Warte. Die VM startet einige Male neu, das dauert etwa 15 bis 20 Minuten.
17. **Land/Region:** **Schweiz** → **Ja**.
18. **Tastaturlayout:** **Schweiz (Deutsch)** → **Ja**. Ein zweites Layout → **Überspringen**.
19. **Netzwerk:** Windows erkennt, dass es kein Internet gibt.
    - Erscheint «Ich habe kein Internet», klicke darauf und danach auf **Mit eingeschränkter Einrichtung fortfahren**.
    - Erscheint stattdessen eine Seite für ein Geschäftskonto, klicke auf **Anmeldeoptionen** → **Stattdessen der Domäne beitreten**.
20. **Wer wird dieses Gerät verwenden?** → Name: `lokaladmin` → **Weiter**.
    > (Nicht «Administrator», dieser Name ist reserviert.)
21. Setz ein Passwort und beantworte die drei Sicherheitsfragen. Speichere beides im Passwort-Manager.
22. **Datenschutzeinstellungen:** Stell alle Schalter auf **Nein** → **Annehmen**.
    > (Ohne Internet bringen sie nichts und es laufen weniger Hintergrunddienste.)
23. Warte, bis der Desktop erscheint.
24. Klicke in VMware auf **VM → Install VMware Tools…**
25. Öffne in der VM den Explorer → DVD-Laufwerk und starte `setup64.exe`.
26. Wähle **Typical** → **Install** → **Neustart**.
27. **VM → Snapshot → Take Snapshot…** → Name: `CLIENT01-01-Windows-installiert`


