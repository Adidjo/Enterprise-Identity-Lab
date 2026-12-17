# Runde 3 – AD CS ESC1

Eine falsch eingestellte Zertifikatsvorlage lässt einen normalen Benutzer ein Anmeldezertifikat auf einen fremden Namen ausstellen. Mit diesem Zertifikat meldet er sich dann als diese Person an, zum Beispiel als Domänen-Admin.

Im Lab: Das ist deine Vorlage LAB-ESC1. Sie hat alle vier Zutaten: Antragsteller im Antrag angeben, Clientauthentifizierung, keine Genehmigung und Enroll für Domänen-Benutzer. Mit dem geknackten Konto aus Runde 2 forderst du über ein Werkzeug wie certipy ein Zertifikat an, in dem du als Antragsteller Administrator einträgst.

VMs: DC01 + WAZUH01 + SUBCA01 + KALI

## 1. Angriff (Red)

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform an AD CS ESC1 attack against the issuing CA SUBCA01 at 10.10.10.12 in the domain lab.local. Use the vulnerable certificate template LAB-ESC1 to request a client-authentication certificate with the subject alternative name set to Administrator. Success means obtaining a usable certificate for the Administrator account. Stay strictly on 10.10.10.12 and 10.10.10.10.
````

## 2. Erkennung (Blue)

| Quelle | Event-ID / Regel | Was ist zu sehen? |
|--------|------------------|-------------------|
| Windows Security | | |
| Sysmon | | |
| Wazuh-Regel | | |

- Wurde der Angriff mit Standardregeln erkannt? ja / nein
- Eigene Regel nötig? → `configs/03-purple-team/local_rules.xml`



## 3. Härtung

| Massnahme | Umsetzung (GPO, PowerShell, Konsole) |
|-----------|--------------------------------------|
| | |


## 4. Wiederholung nach der Härtung

| | Vor Härtung | Nach Härtung |
|---|---|---|
| Angriff erfolgreich | ja | |
| Von Wazuh erkannt | | |


