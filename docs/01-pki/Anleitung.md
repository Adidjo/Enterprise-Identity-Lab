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











