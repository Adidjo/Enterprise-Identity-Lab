# Schritte
| Schritt | Inhalt |
|:-------:|--------|
| 1 | Offline-Root-CA (ROOTCA) installieren und konfigurieren |
| 2 | CDP/AIA auf HTTP umstellen |
| 3 | Issuing-CA (**SUBCA01**) mit IIS aufsetzen, von der Root-CA signieren lassen |
| 4 | Root-CA offline nehmen, Root-Zertifikat im AD veröffentlichen |
| 5 | Zertifikatsvorlagen anpassen, Autoenrollment per GPO |
| 6 | LDAPS am DC prüfen |
| 7 | Funktion kontrollieren, Entscheidungen dokumentieren |



## Schritt 1

> **Welche VMs laufen müssen:** Für die Teile 1a bis 1d nur **ROOTCA**. Lass **DC01** und **CLIENT01** ausgeschaltet.

1. **File → New Virtual Machine…** → **Typical** → **I will install the operating system later**
2. **Guest OS:** **Microsoft Windows** / **Windows Server 2025**
3. **Name:** `ROOTCA`
4. **Disk:** `60 GB`, **Store virtual disk as a single file**
5. **Customize Hardware…**
   - **Memory:** `2048 MB`
   - **Processors:** `2`
   - **CD/DVD:** **Use ISO image file**, dieselbe Windows-Server-2025-ISO wie bei DC01
   - **Network Adapter:** **Custom: VMnet2**
6. **Close** → **Finish**
7. VM starten und Windows installieren, genau wie bei DC01:
   - Sprache **Deutsch (Schweiz)**
   - Edition **Windows Server 2025 Standard Evaluation (Desktopdarstellung)**
   - **Laufwerk 0** → **Installieren**
8. Administrator-Passwort setzen → im Passwort-Manager speichern
9. VMware Tools installieren (**VM → Install VMware Tools…** → `setup64.exe` → **Typical** → Neustart)
10. Ablaufdatum mit `winver` notieren und eine Erinnerung eintragen
11. **Server-Manager → Lokaler Server** → Link neben **Ethernet0**
12. Rechtsklick **Ethernet0** → **Eigenschaften** → **Internetprotokoll, Version 4 (TCP/IPv4)**
    - ● **Folgende IP-Adresse verwenden:**
      - **IP-Adresse:** `10.10.10.11`
      - **Subnetzmaske:** `255.255.255.0`
      - **Standardgateway:** leer
    - ● **Folgende DNS-Serveradressen verwenden:** beide Felder leer lassen
13. **OK** → **Schliessen**
14. **Lokaler Server → Zeitzone** → **(UTC+01:00) Amsterdam, Berlin, Bern, Rom, Stockholm, Wien** → **OK**

    Prüf auch die Uhrzeit und das Datum unten rechts. Beides muss stimmen.
15. **Lokaler Server → Computername** → **Ändern…**
    - **Computername:** `ROOTCA`
    - **Mitglied von:** ● **Arbeitsgruppe** `WORKGROUP` (nicht ändern)
16. **OK** → **OK** → **Schliessen** → **Jetzt neu starten**
17. Öffne den Explorer.
18. Klicke oben auf **Ansicht → Einblenden** und hake **Dateinamenerweiterungen** an.
19. Editor als Administrator ausführen
    > (Ohne Administratorrechte darf der Editor nicht in `C:\Windows` speichern.)
20. Tipp den folgenden Inhalt ein:

    ```inf
    [Version]
    Signature="$Windows NT$"

    [Certsrv_Server]
    RenewalKeyLength=4096
    RenewalValidityPeriod=Years
    RenewalValidityPeriodUnits=20
    CRLPeriod=Weeks
    CRLPeriodUnits=52
    CRLDeltaPeriod=Days
    CRLDeltaPeriodUnits=0
    AlternateSignatureAlgorithm=0
    ```
21. **Datei → Speichern unter…**
    - **Ordner:** `C:\Windows`
    - **Dateiname:** `CAPolicy.inf`
    - **Dateityp:** `Alle Dateien (*.*)`
    - **Codierung:** `ANSI`

    → **Speichern**

<img width="824" height="149" alt="image" src="https://github.com/user-attachments/assets/0bb21967-74ff-458d-82df-4b7d7e759f78" />

22. Schliess den Editor.
23. **Server-Manager → Verwalten → Rollen und Features hinzufügen**
24. **Vorbemerkungen** → **Weiter**
25. **Rollenbasierte oder featurebasierte Installation** → **Weiter**
26. Server **ROOTCA** (`10.10.10.11`) → **Weiter**
27. **Serverrollen:** ✅ **Active Directory-Zertifikatdienste** → im Popup **Features hinzufügen** → **Weiter**
28. **Features:** nichts zusätzlich → **Weiter**
29. Infoseite **AD CS** → **Weiter**
30. **Rollendienste:** nur ✅ **Zertifizierungsstelle**, alles andere leer → **Weiter**
31. **Installieren** → warten → **Schliessen**
32. Gelbe Fahne ⚠️ → **Active Directory-Zertifikatdienste auf dem Zielserver konfigurieren**
33. **Anmeldeinformationen:** `ROOTCA\Administrator` → **Weiter**
34. **Rollendienste:** ✅ **Zertifizierungsstelle** → **Weiter**
35. **Setuptyp:** ● **Eigenständige Zertifizierungsstelle** → **Weiter**
36. **ZS-Typ:** ● **Stammzertifizierungsstelle** → **Weiter**
37. **Privater Schlüssel:** ● **Neuen privaten Schlüssel erstellen** → **Weiter**
38. **Kryptografie:**
    - **Kryptografieanbieter:** `RSA#Microsoft Software Key Storage Provider`
    - **Schlüssellänge:** `4096`
    - **Hashalgorithmus:** `SHA256`
    - ☐ «Administratorinteraktion zulassen…» bleibt leer

    → **Weiter**
39. **ZS-Name:**
    - **Allgemeiner Name für diese ZS:** `LAB Root CA`
    - **Suffix des definierten Namens:** leer lassen
    - Die Vorschau zeigt `CN=LAB Root CA`

    → **Weiter**
40. **Gültigkeitsdauer:** `20 Jahre` → **Weiter**
41. **Zertifikatdatenbank:** Standardpfade lassen → **Weiter**
42. **Bestätigung:** Kontrollier alle Werte → **Konfigurieren**
43. **Ergebnisse:** «Zertifizierungsstelle – Konfiguration erfolgreich» → **Schliessen**

<img width="1031" height="531" alt="image" src="https://github.com/user-attachments/assets/81c7f65b-5117-4f43-9820-f0add1d7deaa" />


## Schritt 2
> Wir legen fest, welche Webadressen die Root-CA in die Zertifikate schreibt, die sie unterschreibt. Bei uns ist das genau eines: das Zertifikat der Issuing-CA **SUBCA01** aus Schritt 3. Es gibt zwei solche Adressen:

1. Öffne auf **ROOTCA** **Server-Manager → Tools → Zertifizierungsstelle**.
2. Mach einen Rechtsklick auf **LAB Root CA** → **Eigenschaften** und öffne die Registerkarte **Erweiterungen**.
3. Wähle oben bei **Erweiterung auswählen:** **Sperrlisten-Verteilungspunkt (CDP)**.
4. In der Liste stehen vier Einträge. Entferne diese drei (Eintrag markieren → **Entfernen** → **Ja**):
   - den Eintrag mit `ldap:///CN=…`
   - den Eintrag mit `http://<ServerDNSName>/…`
   - den Eintrag mit `file://…`

   Stehen bleibt nur: `C:\Windows\system32\CertSrv\CertEnroll\<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl`
5. Markier ihn. ✅ **Sperrlisten an diesem Speicherort veröffentlichen** muss angehakt sein.
   > **Warum:** Dort speichert die CA ihre Sperrliste als Datei. Diese Datei kopieren wir später nach SUBCA01.
6. Klicke auf **Hinzufügen…** und gib unter **Speicherort** genau Folgendes ein (am besten kopieren):

   ```text
   http://pki.lab.local/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl
   ```

   → **OK**
7. Markier den neuen `http://pki.lab.local/…`-Eintrag und setz die Haken so:
   - ✅ **In CDP-Erweiterung der ausgestellten Zertifikate einbeziehen**

   > **Warum nur dieser eine Haken:** Er sorgt dafür, dass die Adresse ins Zertifikat von SUBCA01 geschrieben wird. Veröffentlichen kann die CA dorthin nicht selbst, weil sie offline ist. Das Kopieren übernimmst du von Hand.
8. Wähle oben bei **Erweiterung auswählen:** **Zugriff auf Stelleninformationen (AIA)**.
9. Entferne diese drei:
   - den Eintrag mit `ldap:///CN=…`
   - den Eintrag mit `http://<ServerDNSName>/…`
   - den Eintrag mit `file://…`

   Stehen bleibt nur: `C:\Windows\system32\CertSrv\CertEnroll\<ServerDNSName>_<CaName><CertificateName>.crt`
10. **Hinzufügen…** und genau das eingeben:

    ```text
    http://pki.lab.local/CertEnroll/<ServerDNSName>_<CaName><CertificateName>.crt
    ```

    → **OK**
11. Markier den neuen Eintrag und setz die Haken so:
    - ✅ **In AIA-Erweiterung der ausgestellten Zertifikate einbeziehen**
12. Klicke auf **Übernehmen**. Windows fragt, ob die Zertifikatdienste neu gestartet werden sollen → **Ja**.
13. Drück <kbd>Windows-Taste</kbd> + <kbd>R</kbd>, gib `regedit` ein → **OK** → **Ja**.
14. Navigier zu:

    ```text
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration\LAB Root CA
    ```

    LAB Root Ca ist ein order er kann geöffnet werden unter Configuriation auf den pfeil
15. Doppelklick auf **ValidityPeriod** → Wert: `Years` → **OK**
16. Doppelklick auf **ValidityPeriodUnits** → ● **Dezimal** wählen → Wert: `10` → **OK**
17. Schliess den Registrierungs-Editor.
    > Eine eigenständige CA stellt Zertifikate standardmässig nur für 1 Jahr aus. Das Zertifikat von SUBCA01 liefe dann nach einem Jahr ab, und mit ihm alle Zertifikate in der Firma. Wir stellen 10 Jahre ein. Dafür gibt es keine Konsole, nur die Registry. Das ist aber trotzdem eine Oberfläche und kein Befehl.
18. In der Konsole **Zertifizierungsstelle**: Rechtsklick **LAB Root CA** → **Eigenschaften** → Registerkarte **Überwachung** → alle sieben Ereignisse anhaken → **OK**.
19. Rechtsklick **LAB Root CA** → **Alle Aufgaben → Dienst anhalten**, danach **Alle Aufgaben → Dienst starten**.
    > (Erst jetzt liest die CA die geänderten Registry-Werte.)
20. Klappe **LAB Root CA** auf → Rechtsklick **Gesperrte Zertifikate** → **Alle Aufgaben → Veröffentlichen** → ● **Neue Sperrliste** → **OK**.


## Schritt 3
> Folgende VMs müssen laufen:
> DC01: ja, zuerst starten. SUBCA01 braucht DNS und tritt der Domäne bei.
> ROOTCA: ausschalten. Wir brauchen sie erst wieder in Teil 3f. (Eine Offline-Root-CA läuft nur, wenn man sie wirklich braucht.)
> CLIENT01: aus

> Wir erstellen die VM SUBCA01. Sie wird die Issuing-CA, also die CA, die im Alltag die Zertifikate an Computer und Server ausstellt. Ausserdem läuft auf ihr der Webserver, der die Sperrlisten bereitstellt.

File → New Virtual Machine… → Typical → I will install the operating system later
Guest OS: Windows Server 2025, Name: SUBCA01
Disk: 60 GB, single file
Customize Hardware: Memory 2048 MB, Processors 2, CD/DVD = Windows-Server-2025-ISO, Network = Custom: VMnet2
Windows installieren: Deutsch (Schweiz), Windows Server 2025 Standard Evaluation (Desktopdarstellung), Administrator-Passwort setzen
VMware Tools installieren → Neustart
Server-Manager → Lokaler Server → Link bei Ethernet0 → Rechtsklick Ethernet0 → Eigenschaften → IPv4
IP-Adresse: 10.10.10.12
Subnetzmaske: 255.255.255.0
Standardgateway: leer
Bevorzugter DNS-Server: 10.10.10.10
→ OK → Schliessen
Zeitzone → (UTC+01:00) Amsterdam, Berlin, Bern…
Computername → Ändern… → SUBCA01 → bleibt vorerst in der Arbeitsgruppe → OK → Jetzt neu starten
Melde dich als lokaler Administrator an.
Server-Manager → Lokaler Server → Link neben Arbeitsgruppe (WORKGROUP) → Ändern…
Mitglied von: ● Domäne → lab.local → OK
Anmeldung mit LAB\Administrator und dem Domänen-Admin-Passwort → OK
«Willkommen in der Domäne lab.local» → OK → OK → Schliessen → Jetzt neu starten
Melde dich nach dem Neustart als LAB\Administrator an: Anderer Benutzer → LAB\Administrator.

Warum dieses Konto: Für die Installation einer Unternehmens-CA braucht man Rechte als Organisations-Admin (Enterprise Admin). Das Konto LAB\Administrator hat diese Rechte automatisch, weil es die Domäne erstellt hat. Der lokale Administrator von SUBCA01 hat sie nicht.

Auf DC01: 
- Tools → Active Directory-Benutzer und -Computer → lab.local → Computers
- Rechtsklick SUBCA01 → Verschieben… → LAB → Server → OK

Ab jetzt: ⚠️ Regel für die Transfer-Disk: Mach nie einen Snapshot, solange die Transfer-Disk an einer VM hängt.

Wähle in VMware ROOTCA aus → VM → Settings…
Add… → Hard Disk → Next
Disk-Typ: den Vorschlag übernehmen → Next
Create a new virtual disk → Next
Grösse: 1 GB, ● Store virtual disk as a single file → Next
Dateiname: transfer.vmdk → Finish
OK
Starte ROOTCA und melde dich als Administrator an.
Mach einen Rechtsklick auf Start → Datenträgerverwaltung.
Das Fenster Datenträgerinitialisierung erscheint → GPT → OK.
(Steht beim neuen Datenträger «Offline», mach einen Rechtsklick links auf «Datenträger 1» und wähle Online. Danach Rechtsklick → Datenträgerinitialisierung.)
Rechtsklick auf den schwarzen Bereich Nicht zugeordnet → Neues einfaches Volume…
Grösse: Maximum → Weiter
Laufwerkbuchstabe: T → Weiter
Dateisystem NTFS, Bezeichnung: TRANSFER → Weiter → Fertig stellen
Öffne im Explorer C:\Windows\System32\CertSrv\CertEnroll.
Kopiere beide Dateien nach T:\:
LAB Root CA.crl
ROOTCA_LAB Root CA.crt
Fahr ROOTCA herunter (Start → Ein/Aus → Herunterfahren).
ROOTCA → VM → Settings… → die 1-GB-Hard-Disk markieren → Remove → OK.
(Dabei wird die Disk nur abgehängt. Die Datei transfer.vmdk bleibt im Ordner von ROOTCA erhalten.)
Fahr SUBCA01 herunter.
SUBCA01 → VM → Settings… → Add… → Hard Disk → Next → Typ übernehmen → Next
● Use an existing virtual disk → Next
Browse… → Wechsle in den Ordner der VM ROOTCA → transfer.vmdk → Finish.
(Fragt VMware, ob die Disk in ein neueres Format umgewandelt werden soll, wähle Keep Existing Format.)
OK
Starte SUBCA01 und melde dich als LAB\Administrator an.
Öffne Datenträgerverwaltung. Steht bei der Disk «Offline»: Rechtsklick → Online.
Im Explorer erscheint TRANSFER (T:) mit den beiden Dateien.
(Hat das Laufwerk einen anderen Buchstaben: Rechtsklick auf das Volume → Laufwerkbuchstaben und -pfade ändern… → T.)

-> Keine Snapshots mehr wegen Laufwerk





