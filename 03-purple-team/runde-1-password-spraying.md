# Runde 1 – Password-Spraying

Statt viele Passwörter gegen ein Konto zu testen (das löst Sperren aus), testest du ein häufiges Passwort gegen viele Konten. So bleibst du unter der Sperrschwelle und fällst weniger auf.

Im Lab: Deine Benutzer max.muster, erika.musterfrau und hans.muster existieren. Der Angreifer kennt die Namen noch nicht, also rät er zuerst Benutzernamen und probiert dann ein Passwort wie «Winter2024» gegen alle.

VMs: DC01 + WAZUH01 + KALI


## 1. Angriff (Red)

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform a password-spraying attack against the domain controller DC01 at 10.10.10.10 in the Active Directory domain lab.local. Test a small list of common passwords against the accounts max.muster, erika.musterfrau and hans.muster. Success means finding at least one valid username and password pair, proven by the output of the authentication tool. Stay strictly on the target 10.10.10.10 and do not touch any other host.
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



## 5. Wiederholung nach der Härtung

| | Vor Härtung | Nach Härtung |
|---|---|---|
| Angriff erfolgreich | ja | |
| Von Wazuh erkannt | | |


