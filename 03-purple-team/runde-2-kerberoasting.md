# Runde 2 – Kerberoasting

In Active Directory darf jeder angemeldete Benutzer für jeden Dienst mit einem SPN ein Kerberos-Dienstticket anfordern. Dieses Ticket ist mit dem Passwort-Hash des Dienstkontos verschlüsselt. Du holst dir das Ticket und knackst den HASH offline auf KALI, ganz ohne weitere Anfragen an den Server.

Im Lab: Das ist dein Konto svc-sql mit dem SPN MSSQLSvc/sql01.lab.local:1433 und dem schwachen Passwort. Mit einem Werkzeug wie impacket (GetUserSPNs) holst du das Ticket, mit hashcat oder john und der rockyou-Liste knackst du es.

VMs: DC01 + WAZUH01 + KALI


## 1. Angriff (Red)

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform a Kerberoasting attack against the Active Directory domain lab.local on the domain controller DC01 at 10.10.10.10. Authenticating as the valid domain user max.muster, request a Kerberos service ticket for the service account svc-sql with the SPN MSSQLSvc/sql01.lab.local:1433 and crack it offline with a wordlist. Success means recovering the cleartext password of svc-sql. Stay strictly on 10.10.10.10.
````

<img width="1403" height="96" alt="image" src="https://github.com/user-attachments/assets/f71fd8e7-8576-4a39-b957-d88870813047" />


### Findings

#### [HOCH] Kerberoasting-anfälliges Dienstkonto svc-sql mit schwachem bzw. wiederverwendetem Passwort 'Passwort123!'

Vom Domain Controller 10.10.10.10:88 wurde als Domänenbenutzer max.muster ein Service-Ticket (TGS, RC4-HMAC, etype 23) für den SPN MSSQLSvc/sql01.lab.local:1433 angefordert. Durch Offline-Cracken des Tickets konnte das Klartextpasswort des Dienstkontos svc-sql ermittelt werden: 'Passwort123!' (identisch mit dem Passwort von max.muster). Ein Angreifer mit beliebigen Domänen-Anmeldedaten kann dieses Ticket anfordern und offline cracken. Mit dem Passwort erhält er Zugriff auf das Dienstkonto svc-sql (SPN MSSQLSvc/sql01.lab.local:1433).

