# Runde 1 – Password-Spraying

[← Zurück zu Projekt 3](../03-purple-team/README.md)

| | |
|---|---|
| **MITRE ATT&CK** | T1110.003 |
| **Datum** | TT.MM.JJJJ |
| **Ziel** | DC01 / SUBCA01 / … |
| **Snapshot vor Angriff** | `P3-R1-vor-Angriff` |

## 1. Schwachstelle

Was ist falsch konfiguriert und warum kommt das in echten Firmen vor?

## 2. Angriff (Red)

- Werkzeug und Version:
- Ablauf in eigenen Worten:
- Ergebnis:

📸 `screenshots/03-purple-team/r1-angriff.png`

> Hinweis: Keine Hashes, Tickets oder Passwörter im Klartext ins Repo stellen. Screenshots vorher schwärzen.

## 3. Erkennung (Blue)

| Quelle | Event-ID / Regel | Was ist zu sehen? |
|--------|------------------|-------------------|
| Windows Security | | |
| Sysmon | | |
| Wazuh-Regel | | |

- Wurde der Angriff mit Standardregeln erkannt? ja / nein
- Eigene Regel nötig? → `configs/03-purple-team/local_rules.xml`

📸 `r1-wazuh-alarm.png`

## 4. Härtung

| Massnahme | Umsetzung (GPO, PowerShell, Konsole) |
|-----------|--------------------------------------|
| | |

📸 `r1-haertung.png`

## 5. Wiederholung nach der Härtung

| | Vor Härtung | Nach Härtung |
|---|---|---|
| Angriff erfolgreich | ja | |
| Von Wazuh erkannt | | |

## 6. Erkenntnisse

- …
