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
> Wir legen fest, welche Webadressen die Root-CA in die Zertifikate schreibt, die sie unterschreibt. Bei uns ist das genau eines: das Zertifikat der Issuing-CA SUBCA01 aus Schritt 3. Es gibt zwei solche Adressen:







