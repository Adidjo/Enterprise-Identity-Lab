# Projekt 3 – Purple Team im eigenen Active Directory

[← Projekt 2 – SSO](../02-sso/README.md) · [Übersicht](../../README.md)

**Status:** ⬜ offen · **Zeitraum:** TT.MM.JJJJ – TT.MM.JJJJ

> ⚠️ Alle Angriffe richten sich ausschliesslich gegen die eigene, vollständig isolierte Testumgebung.

## Ausgangslage

Ein Mitarbeitender öffnet einen präparierten Anhang. Der Angreifer ist im Netz und arbeitet sich über schwache Dienstkonten und eine falsch konfigurierte Zertifikatsvorlage bis zum Domänen-Administrator vor. So laufen viele echte Ransomware-Angriffe ab. Im Purple Team wird die eigene Umgebung angegriffen (Red), der Angriff erkannt (Blue) und anschliessend gehärtet.

## Ziel

Die eigene Infrastruktur angreifen, die Angriffe mit einem SIEM erkennen und danach härten.

## Architektur

```mermaid
flowchart LR
    KALI["KALI<br/>10.10.10.66<br/>Red Team"] -- "1 Password-Spraying<br/>2 Kerberoasting<br/>3 ESC1" --> DC01
    KALI -- "3 ESC1" --> SUBCA01
    subgraph ZIEL["Angriffsziel"]
        DC01["DC01<br/>Wazuh-Agent + Sysmon"]
        SUBCA01["SUBCA01<br/>Wazuh-Agent + Sysmon"]
        CLIENT01["CLIENT01<br/>Wazuh-Agent + Sysmon"]
    end
    DC01 -- "Events" --> WAZUH01
    SUBCA01 -- "Events" --> WAZUH01
    CLIENT01 -- "Events" --> WAZUH01
    WAZUH01["WAZUH01<br/>10.10.10.30<br/>Blue Team"]
```

## Beteiligte VMs

| VM | IP | RAM | Rolle |
|----|----|-----|-------|
| DC01 | 10.10.10.10 | 2 GB | Ziel |
| SUBCA01 | 10.10.10.12 | 1.5 GB | Ziel (ESC1) |
| WAZUH01 | 10.10.10.30 | 4 GB | SIEM |
| KALI | 10.10.10.66 | 2 GB | Angreifer |
| CLIENT01 | DHCP | 2.5 GB | «Kompromittierter» Arbeitsplatz |

## Umsetzung

- [ ] **1. Netz vollständig isolieren**
  - Alle VMs nur im Host-only-Netz, kein NAT-Adapter, keine Bridge
  - Nachweis: `ping 8.8.8.8` und Ping ins Heimnetz schlagen von KALI aus fehl
  - 📸 `screenshots/03-purple-team/01-isolation.png`
- [ ] **2. Wazuh aufsetzen und Agents plus Sysmon ausrollen**
  - Wazuh All-in-One auf WAZUH01, Agents auf DC01, SUBCA01 und CLIENT01
  - Sysmon mit Konfiguration aus `configs/03-purple-team/`
  - Erweiterte Überwachungsrichtlinie per GPO (Anmeldung, Kerberos, Certification Services)
  - 📸 `02-wazuh-agents-aktiv.png`
- [ ] **3. Absichtlich Schwachstellen einbauen**
  - Dienstkonto `svc-sql` mit SPN und schwachem Passwort
  - Vorlage `LAB-ESC1-Vulnerable`: «Antragsteller gibt Namen an», Clientauthentifizierung, Domänenbenutzer dürfen registrieren
  - Schwache Kennwortrichtlinie für Runde 1
  - 📸 `03-schwachstellen.png`
- [ ] **4. Runde 1 – Password-Spraying** → [Bericht](runde-1-password-spraying.md)
- [ ] **5. Runde 2 – Kerberoasting** → [Bericht](runde-2-kerberoasting.md)
- [ ] **6. Runde 3 – AD CS ESC1** → [Bericht](runde-3-adcs-esc1.md)
- [ ] **7. Abschluss-Härtung und alle Angriffe wiederholen**
  - Windows LAPS · Protected Users · Tiering-Modell (Tier 0/1/2)
  - Alle drei Runden erneut ausführen, Ergebnis in der Tabelle unten
  - 📸 `20-laps.png`, `21-protected-users.png`, `22-wiederholung.png`

## Übersicht der Runden

| Runde | Technik | MITRE ATT&CK | Erkennung (Event-IDs) | Härtung | Vorher | Nachher |
|-------|---------|--------------|-----------------------|---------|--------|---------|
| 1 | Password-Spraying | [T1110.003](https://attack.mitre.org/techniques/T1110/003/) | 4625, 4771 (viele Konten, eine Quelle) | Kennwort- und Sperrrichtlinie, Fine-Grained Password Policy | ⬜ | ⬜ |
| 2 | Kerberoasting | [T1558.003](https://attack.mitre.org/techniques/T1558/003/) | 4769 mit Verschlüsselungstyp 0x17 (RC4) | gMSA bzw. 25+ Zeichen, nur AES, Honey-SPN | ⬜ | ⬜ |
| 3 | AD CS ESC1 | [T1649](https://attack.mitre.org/techniques/T1649/) | 4886/4887 mit abweichendem SAN, 4768 mit Zertifikat | Vorlage korrigieren, Registrierungsrechte einschränken, Genehmigung durch CA-Manager | ⬜ | ⬜ |

Legende: ✅ erkannt/blockiert · ❌ nicht erkannt · ⬜ offen

## Abschluss-Härtung

| Massnahme | Wirkung | Umgesetzt |
|-----------|---------|-----------|
| Windows LAPS | Einzigartige, rotierende lokale Admin-Passwörter, verhindert seitliche Bewegung mit einem gemeinsamen Passwort | ⬜ |
| Protected Users | Kein NTLM, kein RC4, kein Caching von Anmeldedaten für privilegierte Konten | ⬜ |
| Tiering | Tier-0-Konten melden sich nur an Tier-0-Systemen an (DC, CA) | ⬜ |

## Abnahme

| Kriterium | Ergebnis |
|-----------|----------|
| Jede Runde wird von Wazuh erkannt | ⬜ |
| Nach der Härtung ist jeder Angriff blockiert oder wird erkannt | ⬜ |
| Angriff, Erkennung und Härtung sind je Runde dokumentiert | ⬜ |

## Entscheidungen

| # | Entscheidung | Alternativen | Begründung |
|---|--------------|--------------|------------|
| E1 | Wazuh als SIEM | Splunk Free, Elastic Security | Open Source, Agents für Windows und Linux, fertige Regeln für Windows-Events |
| E2 | Sysmon zusätzlich zu Windows-Events | Nur Windows-Events | Prozess- und Netzwerkdetails für bessere Erkennung |
| E3 | | | |

## Probleme und Lösungen

| # | Problem | Ursache | Lösung |
|---|---------|---------|--------|
| P1 | | | |

## Erkenntnisse

- …
