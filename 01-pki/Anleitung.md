# Schritte
| Schritt | Inhalt |
|:-------:|--------|
| 1 | Offline-Root-CA (ROOTCA) installieren und konfigurieren |
| 2 | CDP/AIA auf HTTP umstellen |
| 3 | Issuing-CA (**SUBCA01**) mit IIS aufsetzen, von der Root-CA signieren lassen |
| 4 | Root-CA offline nehmen, Root-Zertifikat im AD veröffentlichen |
| 5 | Zertifikatsvorlagen anpassen, Autoenrollment per GPO |
| 6 | LDAPS am DC prüfen |


# Schritt 1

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


# Schritt 2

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



# Schritt 3

> **Folgende VMs müssen laufen:**
> - **DC01:** ja, zuerst starten. SUBCA01 braucht DNS und tritt der Domäne bei.
> - **ROOTCA:** ausschalten. Wir brauchen sie erst wieder in Teil 3f. (Eine Offline-Root-CA läuft nur, wenn man sie wirklich braucht.)
> - **CLIENT01:** aus

> Wir erstellen die VM **SUBCA01**. Sie wird die Issuing-CA, also die CA, die im Alltag die Zertifikate an Computer und Server ausstellt. Ausserdem läuft auf ihr der Webserver, der die Sperrlisten bereitstellt.

1. **File → New Virtual Machine…** → **Typical** → **I will install the operating system later**
2. **Guest OS:** **Windows Server 2025**, **Name:** `SUBCA01`
3. **Disk:** `60 GB`, single file
4. **Customize Hardware:** Memory `2048 MB`, Processors `2`, CD/DVD = Windows-Server-2025-ISO, Network = **Custom: VMnet2**
5. Windows installieren: **Deutsch (Schweiz)**, **Windows Server 2025 Standard Evaluation (Desktopdarstellung)**, Administrator-Passwort setzen
6. VMware Tools installieren → Neustart
7. **Server-Manager → Lokaler Server** → Link bei **Ethernet0** → Rechtsklick **Ethernet0** → **Eigenschaften** → **IPv4**
   - **IP-Adresse:** `10.10.10.12`
   - **Subnetzmaske:** `255.255.255.0`
   - **Standardgateway:** leer
   - **Bevorzugter DNS-Server:** `10.10.10.10`

   → **OK** → **Schliessen**
8. **Zeitzone** → **(UTC+01:00) Amsterdam, Berlin, Bern…**
9. **Computername** → **Ändern…** → `SUBCA01` → bleibt vorerst in der Arbeitsgruppe → **OK** → **Jetzt neu starten**
10. Melde dich als lokaler Administrator an.
11. **Server-Manager → Lokaler Server** → Link neben **Arbeitsgruppe** (`WORKGROUP`) → **Ändern…**
12. **Mitglied von:** ● **Domäne** → `lab.local` → **OK**
13. Anmeldung mit `LAB\Administrator` und dem Domänen-Admin-Passwort → **OK**
14. «Willkommen in der Domäne lab.local» → **OK** → **OK** → **Schliessen** → **Jetzt neu starten**
15. Melde dich nach dem Neustart als `LAB\Administrator` an: **Anderer Benutzer** → `LAB\Administrator`.

    > **Warum dieses Konto:** Für die Installation einer Unternehmens-CA braucht man Rechte als Organisations-Admin (Enterprise Admin). Das Konto `LAB\Administrator` hat diese Rechte automatisch, weil es die Domäne erstellt hat. Der lokale Administrator von SUBCA01 hat sie nicht.
16. **Auf DC01:**
    - **Tools → Active Directory-Benutzer und -Computer → lab.local → Computers**
    - Rechtsklick **SUBCA01** → **Verschieben…** → **LAB → Server** → **OK**

> **Ab jetzt:** ⚠️ **Regel für die Transfer-Disk:** Mach nie einen Snapshot, solange die Transfer-Disk an einer VM hängt.

17. Wähle in VMware **ROOTCA** aus → **VM → Settings…**
18. **Add…** → **Hard Disk** → **Next**
19. **Disk-Typ:** den Vorschlag übernehmen → **Next**
20. **Create a new virtual disk** → **Next**
21. **Grösse:** `1 GB`, ● **Store virtual disk as a single file** → **Next**
22. **Dateiname:** `transfer.vmdk` → **Finish**
23. **OK**
24. Starte **ROOTCA** und melde dich als Administrator an.
25. Mach einen Rechtsklick auf **Start** → **Datenträgerverwaltung**.
26. Das Fenster **Datenträgerinitialisierung** erscheint → **GPT** → **OK**.
    > (Steht beim neuen Datenträger «Offline», mach einen Rechtsklick links auf «Datenträger 1» und wähle **Online**. Danach Rechtsklick → **Datenträgerinitialisierung**.)
27. Rechtsklick auf den schwarzen Bereich **Nicht zugeordnet** → **Neues einfaches Volume…**
28. **Grösse:** Maximum → **Weiter**
29. **Laufwerkbuchstabe:** `T` → **Weiter**
30. **Dateisystem** `NTFS`, **Bezeichnung:** `TRANSFER` → **Weiter** → **Fertig stellen**
31. Öffne im Explorer `C:\Windows\System32\CertSrv\CertEnroll`.
32. Kopiere beide Dateien nach `T:\`:
    - `LAB Root CA.crl`
    - `ROOTCA_LAB Root CA.crt`
33. Fahr **ROOTCA** herunter (**Start → Ein/Aus → Herunterfahren**).
34. **ROOTCA** → **VM → Settings…** → die 1-GB-Hard-Disk markieren → **Remove** → **OK**.
    > (Dabei wird die Disk nur abgehängt. Die Datei `transfer.vmdk` bleibt im Ordner von ROOTCA erhalten.)
35. Fahr **SUBCA01** herunter.
36. **SUBCA01** → **VM → Settings…** → **Add…** → **Hard Disk** → **Next** → Typ übernehmen → **Next**
37. ● **Use an existing virtual disk** → **Next**
38. **Browse…** → Wechsle in den Ordner der VM **ROOTCA** → `transfer.vmdk` → **Finish**.
    > (Fragt VMware, ob die Disk in ein neueres Format umgewandelt werden soll, wähle **Keep Existing Format**.)
39. **OK**
40. Starte **SUBCA01** und melde dich als `LAB\Administrator` an.
41. Öffne **Datenträgerverwaltung**. Steht bei der Disk «Offline»: Rechtsklick → **Online**.
42. Im Explorer erscheint **TRANSFER (T:)** mit den beiden Dateien.
    > (Hat das Laufwerk einen anderen Buchstaben: Rechtsklick auf das Volume → **Laufwerkbuchstaben und -pfade ändern…** → `T`.)

    > ⚠️ → Keine Snapshots mehr wegen Laufwerk
43. Rechtsklick auf **Start** → **Ausführen** → `certlm.msc` → **OK**.
    > (Das ist der Zertifikatspeicher des Computers. Ein Vertrauen hier gilt für den ganzen Server, nicht nur für deinen Benutzer.)
44. Links: **Vertrauenswürdige Stammzertifizierungsstellen → Zertifikate**
45. Rechtsklick auf **Zertifikate** → **Alle Aufgaben → Importieren…**
46. **Weiter** → **Durchsuchen…** → `T:\ROOTCA_LAB Root CA.crt` → **Öffnen** → **Weiter**
47. ● **Alle Zertifikate in folgendem Speicher speichern:** **Vertrauenswürdige Stammzertifizierungsstellen** → **Weiter** → **Fertig stellen**
48. «Der Importvorgang war erfolgreich» → **OK**
49. **Server-Manager → Verwalten → Rollen und Features hinzufügen**
50. **Weiter** → **Rollenbasierte oder featurebasierte Installation** → **Weiter** → Server **SUBCA01** → **Weiter**
51. **Serverrollen:** ✅ **Webserver (IIS)** → im Popup **Features hinzufügen** → **Weiter**
52. **Features:** nichts zusätzlich → **Weiter**
53. **Webserverrolle (IIS)** → **Weiter**
54. **Rollendienste:** Vorschlag übernehmen → **Weiter**
55. **Installieren** → warten → **Schliessen**
56. Öffne im Explorer `C:\Windows\System32`.
57. Rechtsklick → **Neu → Ordner** → Name: `CertSrv` → mit **Fortsetzen** bestätigen
58. Öffne `CertSrv` → **Neu → Ordner** → Name: `CertEnroll`
59. Kopiere von `T:\` die beiden Dateien in `C:\Windows\System32\CertSrv\CertEnroll`:
    - `LAB Root CA.crl`
    - `ROOTCA_LAB Root CA.crt`
60. **Server-Manager → Tools → Internetinformationsdienste (IIS)-Manager**
61. Klappe links **SUBCA01 → Sites** auf. (Fragt IIS nach der «Microsoft Web Platform», klicke **Nein**.)
62. Rechtsklick **Default Web Site** → **Virtuelles Verzeichnis hinzufügen…**
    - **Alias:** `CertEnroll`
    - **Physischer Pfad:** `C:\Windows\System32\CertSrv\CertEnroll`

    → **OK**

    > Ein virtuelles Verzeichnis verbindet eine Webadresse (`/CertEnroll`) mit einem Ordner auf der Festplatte.
63. Klicke links auf **CertEnroll** (unter **Default Web Site**).
64. Doppelklick in der Mitte auf **Verzeichnis durchsuchen** → rechts unter **Aktionen:** **Aktivieren**
65. Klicke links auf **Default Web Site**.
66. Doppelklick auf **Anforderungsfilterung** → rechts unter **Aktionen:** **Featureeinstellungen bearbeiten…**
67. ✅ **Doppelte Escapezeichen zulassen** → **OK**
68. **Nun auf DC01:**
    - **Server-Manager → Tools → DNS → DC01 → Forward-Lookupzonen**
    - Rechtsklick **lab.local** → **Neuer Alias (CNAME)…**
    - **Aliasname:** `pki`
    - **Vollqualifizierter Domänenname (FQDN) für den Zielhost:** `subca01.lab.local`

    → **OK**

<img width="500" height="295" alt="image" src="https://github.com/user-attachments/assets/f07cd5a5-9cf0-4142-af9f-55e0cf5d4983" />

69. Nun auf **SUBCA01** gehen.
70. Prüf, ob der Explorer die Dateiendungen anzeigt (**Ansicht → Einblenden** → ✅ **Dateinamenerweiterungen**).
71. **Editor** → Rechtsklick → **Als Administrator ausführen** → **Ja**
72. Füge diesen Inhalt ein:

```ìni
[Version]
Signature="$Windows NT$"

[Certsrv_Server]
RenewalKeyLength=4096
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=10
LoadDefaultTemplates=0
AlternateSignatureAlgorithm=0
````

73. **Datei → Speichern unter…**
    - **Ordner:** `C:\Windows`
    - **Dateiname:** `CAPolicy.inf`
    - **Dateityp:** `Alle Dateien (*.*)`
    - **Codierung:** `ANSI`

    → **Speichern**
74. **Server-Manager → Verwalten → Rollen und Features hinzufügen**
75. **Weiter** → **Rollenbasierte …** → **Weiter** → Server **SUBCA01** → **Weiter**
76. **Serverrollen:** ✅ **Active Directory-Zertifikatdienste** → **Features hinzufügen** → **Weiter**
77. **Features:** nichts → **Weiter** → Infoseite **AD CS** → **Weiter**
78. **Rollendienste:** nur ✅ **Zertifizierungsstelle** → **Weiter**
79. **Installieren** → **Schliessen**
80. Gelbe Fahne ⚠️ → **Active Directory-Zertifikatdienste auf dem Zielserver konfigurieren**
81. **Anmeldeinformationen:** `LAB\Administrator` → **Weiter**
82. **Rollendienste:** ✅ **Zertifizierungsstelle** → **Weiter**
83. **Setuptyp:** ● **Unternehmenszertifizierungsstelle** → **Weiter**
    > (Ist diese Option grau, bist du nicht als `LAB\Administrator` angemeldet. Abmelden, richtig anmelden und neu starten.)
84. **ZS-Typ:** ● **Untergeordnete Zertifizierungsstelle** → **Weiter**
85. **Privater Schlüssel:** ● **Neuen privaten Schlüssel erstellen** → **Weiter**
86. **Kryptografie:**
    - `RSA#Microsoft Software Key Storage Provider`
    - **Schlüssellänge** `4096`
    - **Hashalgorithmus** `SHA256`

    → **Weiter**
87. **ZS-Name:**
    - **Allgemeiner Name:** `LAB Issuing CA 01`
    - **Suffix für Distinguished Name:** `DC=lab,DC=local` (ist vorausgefüllt, so lassen)
    - **Vorschau:** `CN=LAB Issuing CA 01,DC=lab,DC=local`

    → **Weiter**
88. **Zertifikatanforderung:** ● **Zertifikatanforderung in einer Datei auf dem Zielcomputer speichern**
    - **Dateiname:** nicht ändern, er bleibt `C:\SUBCA01.lab.local_lab-SUBCA01-CA.req`

    > Der Assistent übernimmt den geänderten CA-Namen nicht in den Dateinamen. Das ist egal.

    → **Weiter**
89. **Zertifikatdatenbank:** Standard → **Weiter**
90. **Bestätigung:** Prüf, ob bei **Name der Zertifizierungsstelle** `LAB Issuing CA 01` steht → **Konfigurieren**
91. **Ergebnisse:** Hier steht eine gelbe Warnung wie «Die Installation der Zertifizierungsstelle ist unvollständig. Um die Installation abzuschliessen, verwenden Sie die Anforderungsdatei C:\SUBCA01.lab.local_lab-SUBCA01-CA.req…»

    Das ist an dieser Stelle richtig so. Die CA wartet auf ihr unterschriebenes Zertifikat von der Root-CA. → **Schliessen**

92. Öffne im Explorer `C:\`.
93. Kopiere die Datei `SUBCA01.lab.local_lab-SUBCA01-CA.req` nach `T:\`.
94. Benenne sie auf `T:\` um in `SUBCA01.req` (Rechtsklick → **Umbenennen**).

> **So prüfst du, ob es geklappt hat**
> - `T:\SUBCA01.req` beginnt im Editor mit `-----BEGIN NEW CERTIFICATE REQUEST-----`.
> - **Tools → Zertifizierungsstelle** zeigt links **LAB Issuing CA 01** mit rotem Stopp-Symbol ⏹.

95. Fahr **SUBCA01** herunter.
96. **SUBCA01** → **VM → Settings…** → die 1-GB-Hard-Disk markieren → **Remove** → **OK**
97. **ROOTCA** → **VM → Settings…** → **Add…** → **Hard Disk** → **Next** → Typ übernehmen → **Next**
98. ● **Use an existing virtual disk** → **Next** → **Browse…** → Ordner von ROOTCA → `transfer.vmdk` → **Finish**
    > (Bei der Frage nach dem Format → **Keep Existing Format**)
99. **OK**, dann **ROOTCA** starten und als Administrator anmelden.
100. Erscheint `T:` nicht im Explorer: **Datenträgerverwaltung** → Rechtsklick auf die Disk → **Online**.
101. **Server-Manager → Tools → Zertifizierungsstelle**
102. Rechtsklick auf **LAB Root CA** (die oberste Ebene, nicht einen der Ordner darunter) → **Alle Aufgaben → Neue Anforderung einreichen…**
103. `T:\SUBCA01.req` → **Öffnen**
     > (Siehst du die Datei nicht, stell den Dateityp-Filter unten rechts auf `Alle Dateien (*.*)`.)
104. Klappe **LAB Root CA** auf → **Ausstehende Anforderungen** → <kbd>F5</kbd> drücken.
105. Rechts steht jetzt die Anforderung mit der Anforderungs-ID 3. ✅ erledigt
106. Rechtsklick auf die Anforderung 3 → **Alle Aufgaben → Ausstellen**
107. Klicke auf **Ausgestellte Zertifikate** → <kbd>F5</kbd>. Dort steht jetzt das Zertifikat mit z. B. der Anforderungs-ID 3.
108. Klicke auf **Ausstehende Anforderungen** → <kbd>F5</kbd>.
109. Steht dort noch die ID 3: Rechtsklick → **Alle Aufgaben → Ausstellen**.
110. Zurück zu **Ausgestellte Zertifikate** → <kbd>F5</kbd> → Zeile markieren → Rechtsklick → **Öffnen**.
111. Im selben Fenster: Registerkarte **Details** → **In Datei kopieren…** → **Weiter**
112. **Format:** ● **Syntaxstandard kryptografischer Meldungen – «PKCS #7»-Zertifikate (.P7B)**
     - ✅ **Wenn möglich, alle Zertifikate im Zertifizierungspfad einbeziehen**

     → **Weiter**
113. **Dateiname:** `T:\SUBCA01.p7b` → **Weiter** → **Fertig stellen** → **OK**
114. Fahr **ROOTCA** herunter.
115. **ROOTCA** → **VM → Settings…** → 1-GB-Hard-Disk → **Remove** → **OK**
116. **SUBCA01** → **VM → Settings…** → **Add…** → **Hard Disk** → **Next** → Typ übernehmen → **Next** → ● **Use an existing virtual disk** → **Next** → **Browse…** → Ordner von ROOTCA → `transfer.vmdk` → **Finish**
117. (Bei der Frage nach dem Format → **Keep Existing Format**) → **OK**
118. **SUBCA01** starten und als `LAB\Administrator` anmelden. Erscheint `T:` nicht: **Datenträgerverwaltung** → Rechtsklick auf die Disk → **Online**.
119. **Server-Manager → Tools → Zertifizierungsstelle**
120. Rechtsklick **LAB Issuing CA 01** → **Alle Aufgaben → ZS-Zertifikat installieren…**
121. Dateityp unten rechts auf `PKCS #7 (*.p7b)` stellen → `T:\SUBCA01.p7b` → **Öffnen**
122. Rechtsklick **LAB Issuing CA 01** → **Alle Aufgaben → Dienst starten**
123. Fahr **SUBCA01** herunter → **VM → Settings…** → 1-GB-Hard-Disk → **Remove** → **OK**
124. **SUBCA01** wieder starten.
125. Nun sollte es so aussehen auf **SUBCA01**:

<img width="947" height="641" alt="image" src="https://github.com/user-attachments/assets/f7965122-1b51-4e79-9530-2f6c335f634b" />

126. Von allen vier VMs (**DC01**, **SUBCA01**, **CLIENT01**, **ROOTCA**) mit demselben Namen: `PKI-03-SubCA-signiert`

> **Nun muss DC01 und SUBCA01 laufen**

127. Nun auf **SUBCA01**:
128. **Server-Manager → Tools → Zertifizierungsstelle**
129. Rechtsklick **LAB Issuing CA 01** → **Eigenschaften** → Registerkarte **Erweiterungen**
130. **Erweiterung auswählen:** **Sperrlisten-Verteilungspunkt (CDP)**
131. Entferne diese drei (markieren → **Entfernen** → **Ja**):
     - `ldap:///CN=…`
     - `http://<ServerDNSName>/…`
     - `file://…`
132. Markier den verbleibenden Eintrag `C:\Windows\system32\CertSrv\CertEnroll\…` und prüf die Haken:
     - ✅ **CRLs an diesem Speicherort veröffentlichen**
     - ✅ **Deltasperrlisten an diesem Speicherort veröffentlichen**

     > Damit schreibt die CA beide Listen automatisch in den Ordner, den IIS im Web bereitstellt.
133. **Hinzufügen…** → genau das eingeben:

     ```text
     http://pki.lab.local/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl
     ```

     → **OK**
134. Markier den neuen http-Eintrag und setz die Haken so:
     - ☐ **CRLs an diesem Speicherort veröffentlichen**
     - ☐ **In alle CRLs einbeziehen…**
     - ✅ **In Sperrlisten einbezihen.**
     - ✅ **In CDP-Erweiterung der ausgestellten Zertifikate einbeziehen**
     - ☐ **Deltasperrlisten an diesem Speicherort veröffentlichen**
     - ☐ **In die IDP-Erweiterung der ausgestellten CRLs einbeziehen**
135. **Erweiterung auswählen:** **Zugriff auf Stelleninformationen (AIA)**
136. Entferne diese drei: `ldap:///…`, `http://<ServerDNSName>/…`, `file://…`
137. **Hinzufügen…** → genau das eingeben:

     ```text
     http://pki.lab.local/CertEnroll/<ServerDNSName>_<CaName><CertificateName>.crt
     ```

     → **OK**
138. Markier den neuen Eintrag:
     - ✅ **In AIA-Erweiterung der ausgestellten Zertifikate einbeziehen**
     - ☐ **In OCSP-Erweiterungen einbeziehen**
139. Registerkarte **Überwachung** → alle sieben Ereignisse anhaken
     > **Warum:** In Projekt 3 erkennt Wazuh den ESC1-Angriff genau an diesen Ereignissen («Zertifikat angefordert» und «Zertifikat ausgestellt»).
140. **Übernehmen** → Frage nach dem Neustart der Zertifikatdienste → **Ja** → **OK**
141. Klappe **LAB Issuing CA 01** auf → Rechtsklick **Gesperrte Zertifikate** → **Eigenschaften**
142. Prüf die Werte und stell sie ein, falls sie abweichen:
     - **Sperrliste-Veröffentlichungsintervall:** `1` Wochen
     - ✅ **Deltasperrlisten veröffentlichen**, **Veröffentlichungsintervall:** `1` Tage
143. **OK**
144. Nun auf **DC01** sollte es auf der Seite wie folgend aussehen:

<img width="578" height="359" alt="image" src="https://github.com/user-attachments/assets/bc34da2c-d2b4-4228-89cb-23b6acb6f633" />



# Schritt 4

> - ROOTCA endgültig offline nehmen und den Erneuerungstermin notieren
> - Root-Zertifikat im Active Directory veröffentlichen
> - Prüfen, ob alle Domänengeräte der Root vertrauen

> Welche VMs laufen müssen: DC01 (zuerst), SUBCA01 und für Teil 4c auch CLIENT01. ROOTCA bleibt aus.

1. Prüf in VMware, ob **ROOTCA** ausgeschaltet ist (**Powered off**).
2. Öffne auf **SUBCA01** im Explorer `C:\Windows\System32\CertSrv\CertEnroll`.
3. Doppelklick auf `LAB Root CA.crl` → Registerkarte **Allgemein** → Notier dir das Datum bei **Nächste Aktualisierung**.
4. Trag dir zwei Wochen vor diesem Datum eine Erinnerung in den Kalender ein:

   ```text
   ROOTCA: Sperrliste erneuern – ROOTCA starten → Gesperrte Zertifikate → Veröffentlichen → Neue Sperrliste → LAB Root CA.crl per Transfer-Disk nach SUBCA01 in C:\Windows\System32\CertSrv\CertEnroll kopieren → ROOTCA ausschalten
   ```
5. Mach einen Snapshot nur von **ROOTCA**: `ROOTCA-05-offline`

> **Nun immernoch auf SUBCA01 als `LAB\Administrator`**

6. Rechtsklick auf **Start** → **Ausführen** → `pkiview.msc` → **OK**
   > `pkiview.msc` zeigt die ganze PKI der Domäne auf einen Blick und prüft, ob alle Adressen erreichbar sind.
7. **Start** → `cmd` eingeben → Rechtsklick auf **Eingabeaufforderung** → **Als Administrator ausführen** → **Ja**
8. Gib diesen Befehl ein (am besten kopieren) und drück <kbd>Enter</kbd>:

   ```cmd
   certutil -dspublish -f "C:\Windows\System32\CertSrv\CertEnroll\ROOTCA_LAB Root CA.crt" RootCA
   ```

   **Erwartetes Ergebnis:** Die letzte Zeile lautet sinngemäss

   ```text
   CertUtil: -dspublish-Befehl wurde erfolgreich ausgeführt.
   ```
9. Schliess die Eingabeaufforderung.

<img width="704" height="282" alt="image" src="https://github.com/user-attachments/assets/a9215bf1-c0f4-453c-9f61-6f6ae3523320" />


**Prüfen ob alle Domänengeräte der Root vertrauen:**
10. Starte **CLIENT01**, oder starte ihn neu, falls er schon läuft.
    > **Warum ein Neustart:** Beim Start holt der Computer die Gruppenrichtlinien und dabei auch die Zertifikate aus dem AD. So müssen wir nicht 90 Minuten warten.
11. Melde dich als `LAB\Administrator` an.
12. Rechtsklick auf **Start** → **Ausführen** → `certlm.msc` → **OK**
13. **Vertrauenswürdige Stammzertifizierungsstellen → Zertifikate** steht **LAB Root CA**.
14. Auf **DC01**: `certlm.msc` → **Vertrauenswürdige Stammzertifizierungsstellen** → **LAB Root CA** ist da. Falls nicht, **DC01** neu starten.


# Schritt 5

> **VMs:** DC01 (zuerst), SUBCA01. CLIENT01

> - Drei eigene Zertifikatsvorlagen erstellen
> - Vorlagen auf der CA freischalten
> - Gruppenrichtlinie für die automatische Verteilung (Autoenrollment)
> - Prüfen, ob DC01 und CLIENT01 ihre Zertifikate automatisch bekommen

| Neue Vorlage | Kopie von | Für wen | Wozu |
|--------------|-----------|---------|------|
| **LAB-Computer** | Computer | alle Domänencomputer, zum Beispiel CLIENT01 | Der Computer weist sich mit einem Zertifikat aus (Auftrag: «automatisch an Computer verteilen») |
| **LAB-DomainController** | Kerberos-Authentifizierung | Domänencontroller (DC01) | Grundlage für LDAPS in Schritt 6 |
| **LAB-Webserver** | Webserver | IT-Admins, von Hand beantragt | HTTPS-Zertifikat für AUTH01 |

> **Nun gehe auf SUBCA01, als `LAB\Administrator`**

1. **Server-Manager → Tools → Zertifizierungsstelle**
2. Klappe **LAB Issuing CA 01** auf → Rechtsklick **Zertifikatvorlagen** → **Verwalten**

##### Nun für LAB-Computer Vorlage erstellen

3. Rechtsklick auf **Computer** → **Doppelte Vorlage**
4. Registerkarte **Kompatibilität:**
   - **Zertifizierungsstelle:** `Windows Server 2016`
   - **Zertifikatempfänger:** `Windows 10 / Windows Server 2016`

   Die Hinweisfenster jeweils mit **OK** bestätigen

   > **Warum:** Damit sind moderne Einstellungen freigeschaltet, zum Beispiel der Schlüsselspeicheranbieter. Alle unsere Geräte sind neuer als 2016.
5. Registerkarte **Allgemein:**
   - **Anzeigename:** `LAB-Computer`
   - **Gültigkeitsdauer:** `1 Jahre`, **Erneuerungszeitraum:** `6 Wochen` (Standard, so lassen)
6. Registerkarte **Antragstellername:**
   - ● **Aus Informationen in Active Directory erstellen** (Standard, so lassen)
7. Registerkarte **Sicherheit** → Eintrag **Domänencomputer** markieren:
   - ✅ **Lesen**
   - ✅ **Registrieren**
   - ✅ **Automatisch registrieren**
8. **OK**

##### Nun für LAB-DomainController Vorlage erstellen

9. Rechtsklick auf **Kerberos-Authentifizierung** → **Vorlage dupplizieren**
10. Registerkarte **Kompatibilität:** oben, `Windows Server 2016` und unten `Windows 10 / Windows Server 2016`
11. Registerkarte **Allgemein:**
    - **Anzeigename:** `LAB-DomainController`
    - **Gültigkeitsdauer:** `1 Jahre` (Standard, so lassen)
12. Registerkarte **Sicherheit** → Eintrag **Domänencontroller** markieren:
    - ✅ **Lesen**
    - ✅ **Registrieren**
    - ✅ **Automatisch registrieren**
13. Registerkarte **Abgelöste Vorlagen** → **Hinzufügen…** → diese drei auswählen (mit <kbd>Strg</kbd> mehrere markieren) → **OK**:
    - **Domänencontroller**
    - **Domänencontrollerauthentifizierung**
    - **Kerberos-Authentifizierung**

    > **Warum:** Hat ein DC ein Zertifikat aus einer dieser alten Vorlagen, ersetzt er es automatisch durch unser neues. So hat jeder DC genau ein sauberes Zertifikat. LDAPS nimmt dann sicher das richtige.
14. **OK**

##### Nun für LAB-Webserver erstellen

15. Rechtsklick auf **Webserver** → **Doppelte Vorlage**
16. Registerkarte **Kompatibilität:**
    - `Windows Server 2016`
    - `Windows 10 / Windows Server 2016`
17. Registerkarte **Allgemein:**
    - **Anzeigename:** `LAB-Webserver`
    - **Gültigkeitsdauer:** `1 Jahre`
18. Registerkarte **Antragstellername:**
    - ● **Informationen werden in der Anforderung angegeben** (Standard, so lassen)
19. Registerkarte **Sicherheit** → **Hinzufügen…** → `GG-IT-Admins` → **Namen überprüfen** → **OK**
20. Bei **GG-IT-Admins:** ✅ **Lesen**, ✅ **Registrieren**
    - Kein Haken bei **Automatisch registrieren**
21. **OK**

##### Nun Vorlagen auf der CA freischalten

22. Schliess die Konsole **Zertifikatvorlagen**.
23. In der Konsole **Zertifizierungsstelle:** Klicke auf **Zertifikatvorlagen**. Die Liste rechts ist leer.
24. Rechtsklick **Zertifikatvorlagen** → **Neu → Auszustellende Zertifikatvorlage**
25. Markier mit <kbd>Strg</kbd> diese drei:
    - `LAB-Computer`
    - `LAB-DomainController`
    - `LAB-Webserver`
26. **OK**


<img width="753" height="226" alt="image" src="https://github.com/user-attachments/assets/bbbbea7a-51bf-48cd-8dcc-b2aafadbb75f" />


##### Nun auf DC01 Gruppenrichtlinie für Autoenrollment

27. **Server-Manager → Tools → Gruppenrichtlinienverwaltung**
28. Klappe links auf: **Gesamtstruktur: lab.local → Domänen → lab.local**
29. Rechtsklick **lab.local** → **Gruppenrichtlinienobjekt hier erstellen und verknüpfen…**
30. **Name:** `LAB-PKI-Autoenrollment` → **OK**
31. Die neue GPO erscheint unter **lab.local**. Rechtsklick **LAB-PKI-Autoenrollment** → **Bearbeiten…**
32. Im Editor links aufklappen:

    **Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Richtlinien für öffentliche Schlüssel**
33. Doppelklick rechts auf **Zertifikatdienstclient – Automatische Registrierung**
34. Einstellen:
    - **Konfigurationsmodell:** **Aktiviert**
    - ✅ **Abgelaufene Zertifikate erneuern, ausstehende Zertifikate aktualisieren und gesperrte Zertifikate entfernen**
    - ✅ **Zertifikate, die Zertifikatvorlagen verwenden, aktualisieren**
    - **Ablaufbenachrichtigung:** unverändert lassen

    → **OK**
35. Schliess den Editor.


<img width="1024" height="560" alt="image" src="https://github.com/user-attachments/assets/735886af-ee9c-4e8e-a0b9-44371b8d0fde" />


##### Nun prüfen, ob die Zertifikate automatisch ankommen

36. **DC01** neu starten. Warte, bis der Anmeldebildschirm wieder da ist.
37. **SUBCA01** neu starten.
38. **CLIENT01** starten oder neu starten.
39. Melde dich überall als `LAB\Administrator` an und warte nach der Anmeldung etwa 2 Minuten.
    > **Warum warten:** Der Computer stellt seinen Antrag erst kurz nach dem Start im Hintergrund.

**So prüfst du, ob es geklappt hat**

###### Prüfung 1 – CLIENT01 hat sein Zertifikat (auf CLIENT01)

40. Rechtsklick **Start** → **Ausführen** → `certlm.msc` → **OK**
41. **Eigene Zertifikate → Zertifikate**
42. Dort steht ein Zertifikat
43. Doppelklick darauf → Registerkarte **Zertifizierungspfad:**

    ```text
    LAB Root CA
      └─ LAB Issuing CA 01
           └─ CLIENT01.lab.local
    ```

    Unten steht: «Dieses Zertifikat ist gültig.»

    > Damit funktioniert die ganze Kette: Vertrauen in die Root, Unterschrift der Issuing-CA, Sperrlisten über HTTP.

###### Prüfung 2 – DC01 hat sein DC-Zertifikat (auf DC01)

44. `certlm.msc` → **Eigene Zertifikate → Zertifikate**
45. Zertifikat mit Zertifikatvorlage **LAB-DomainController**, ausgestellt von **LAB Issuing CA 01**
46. Doppelklick → **Details** → **Alternativer Antragstellername:** Dort stehen `DNS-Name=DC01.lab.local`, `DNS-Name=lab.local` und `DNS-Name=LAB`.


# Schritt 6

> Nun testen, ob DC01 verschlüsselte LDAP-Verbindungen (LDAPS) auf Port 636 annimmt. Dafür nutzt er das Zertifikat, das er in Schritt 5 automatisch bekommen hat.

##### Nun auf DC01, als LAB\Administrator LDAPS Verbindung aufbauen und die Verbindung verschlüsselt

1. Rechtsklick **Start** → **Ausführen** → `ldp.exe` → **OK**
2. Menü **Verbindung → Verbinden…**
3. Einstellen:
   - **Server:** `dc01.lab.local`
   - **Port:** `636`
   - ✅ **SSL**

   → **OK**
4. Menü **Verbindung → Binden…**
5. Hacken bei "Als aktuell angemeldeter Benutzer binden" klicken → **OK**

<img width="1032" height="804" alt="image" src="https://github.com/user-attachments/assets/d3927477-40d8-4d23-a932-5a4914dea0a6" />


## Fertig
