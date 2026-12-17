# Runde 3 – AD CS ESC1

Eine falsch eingestellte Zertifikatsvorlage lässt einen normalen Benutzer ein Anmeldezertifikat auf einen fremden Namen ausstellen. Mit diesem Zertifikat meldet er sich dann als diese Person an, zum Beispiel als Domänen-Admin.

Im Lab: Das ist deine Vorlage LAB-ESC1. Sie hat alle vier Zutaten: Antragsteller im Antrag angeben, Clientauthentifizierung, keine Genehmigung und Enroll für Domänen-Benutzer. Mit dem geknackten Konto aus Runde 2 forderst du über ein Werkzeug wie certipy ein Zertifikat an, in dem du als Antragsteller Administrator einträgst.



| | |
|---|---|
| **MITRE ATT&CK** | T1649 |
| **Datum** | TT.MM.JJJJ |
| **Ziel** | DC01 / SUBCA01 / … |
| **Snapshot vor Angriff** | `P3-R3-vor-Angriff` |

## 1. Schwachstelle

Was ist falsch konfiguriert und warum kommt das in echten Firmen vor?

## 2. Angriff (Red)

- Werkzeug und Version:
- Ablauf in eigenen Worten:
- Ergebnis:

📸 `screenshots/03-purple-team/r3-angriff.png`

> Hinweis: Keine Hashes, Tickets oder Passwörter im Klartext ins Repo stellen. Screenshots vorher schwärzen.

## 3. Erkennung (Blue)

| Quelle | Event-ID / Regel | Was ist zu sehen? |
|--------|------------------|-------------------|
| Windows Security | | |
| Sysmon | | |
| Wazuh-Regel | | |

- Wurde der Angriff mit Standardregeln erkannt? ja / nein
- Eigene Regel nötig? → `configs/03-purple-team/local_rules.xml`

📸 `r3-wazuh-alarm.png`

## 4. Härtung

| Massnahme | Umsetzung (GPO, PowerShell, Konsole) |
|-----------|--------------------------------------|
| | |

📸 `r3-haertung.png`

## 5. Wiederholung nach der Härtung

| | Vor Härtung | Nach Härtung |
|---|---|---|
| Angriff erfolgreich | ja | |
| Von Wazuh erkannt | | |


