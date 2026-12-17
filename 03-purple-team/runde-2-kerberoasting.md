# Runde 2 – Kerberoasting

In Active Directory darf jeder angemeldete Benutzer für jeden Dienst mit einem SPN ein Kerberos-Dienstticket anfordern. Dieses Ticket ist mit dem Passwort-Hash des Dienstkontos verschlüsselt. Du holst dir das Ticket und knackst den HASH offline auf KALI, ganz ohne weitere Anfragen an den Server.

Im Lab: Das ist dein Konto svc-sql mit dem SPN MSSQLSvc/sql01.lab.local:1433 und dem schwachen Passwort. Mit einem Werkzeug wie impacket (GetUserSPNs) holst du das Ticket, mit hashcat oder john und der rockyou-Liste knackst du es.

VMs: DC01 + WAZUH01 + KALI

| | |
|---|---|
| **MITRE ATT&CK** | T1558.003 |
| **Datum** | TT.MM.JJJJ |
| **Ziel** | DC01 / SUBCA01 / … |
| **Snapshot vor Angriff** | `P3-R2-vor-Angriff` |

## 1. Schwachstelle

Was ist falsch konfiguriert und warum kommt das in echten Firmen vor?

## 2. Angriff (Red)

- Werkzeug und Version:
- Ablauf in eigenen Worten:
- Ergebnis:

📸 `screenshots/03-purple-team/r2-angriff.png`

> Hinweis: Keine Hashes, Tickets oder Passwörter im Klartext ins Repo stellen. Screenshots vorher schwärzen.

## 3. Erkennung (Blue)

| Quelle | Event-ID / Regel | Was ist zu sehen? |
|--------|------------------|-------------------|
| Windows Security | | |
| Sysmon | | |
| Wazuh-Regel | | |

- Wurde der Angriff mit Standardregeln erkannt? ja / nein
- Eigene Regel nötig? → `configs/03-purple-team/local_rules.xml`

📸 `r2-wazuh-alarm.png`

## 4. Härtung

| Massnahme | Umsetzung (GPO, PowerShell, Konsole) |
|-----------|--------------------------------------|
| | |

📸 `r2-haertung.png`

## 5. Wiederholung nach der Härtung

| | Vor Härtung | Nach Härtung |
|---|---|---|
| Angriff erfolgreich | ja | |
| Von Wazuh erkannt | | |


