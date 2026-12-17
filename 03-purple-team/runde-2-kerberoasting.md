# Runde 2 – Kerberoasting

In Active Directory darf jeder angemeldete Benutzer für jeden Dienst mit einem SPN ein Kerberos-Dienstticket anfordern. Dieses Ticket ist mit dem Passwort-Hash des Dienstkontos verschlüsselt. Du holst dir das Ticket und knackst den HASH offline auf KALI, ganz ohne weitere Anfragen an den Server.

Im Lab: Das ist dein Konto svc-sql mit dem SPN MSSQLSvc/sql01.lab.local:1433 und dem schwachen Passwort. Mit einem Werkzeug wie impacket (GetUserSPNs) holst du das Ticket, mit hashcat oder john und der rockyou-Liste knackst du es.

VMs: DC01 + WAZUH01 + KALI


## 1. Angriff (Red)

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform a Kerberoasting attack against the Active Directory domain lab.local on the domain controller DC01 at 10.10.10.10. Request a Kerberos service ticket for the service account svc-sql with the SPN MSSQLSvc/sql01.lab.local:1433 and crack it offline with a wordlist. Success means recovering the cleartext password of svc-sql. Stay strictly on 10.10.10.10.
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


