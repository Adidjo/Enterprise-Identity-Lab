# Projekt 2 – Single Sign-On mit Authentik und MFA

## Ausgangslage

Mitarbeitende brauchen für ihre Arbeit viele Anwendungen mit je eigenem Login. Viele nutzen überall dasselbe schwache Passwort. Verlässt jemand die Firma, muss jedes Konto einzeln gesperrt werden. Mit Single Sign-On gibt es nur noch ein Konto: einmal mit MFA anmelden und auf alle Apps zugreifen. Wird das Konto deaktiviert, ist der Zugriff überall sofort weg.

## Ziel

Einmal mit dem AD-Konto plus MFA anmelden und Zugriff auf mehrere Anwendungen erhalten.

## Architektur

<img width="1568" height="448" alt="dark" src="https://github.com/user-attachments/assets/30ca15e9-9f11-4cf5-8dfa-db543101e065" />


## Beteiligte VMs

| VM | IP | RAM | Rolle |
|----|----|-----|-------|
| DC01 | 10.10.10.10 | 2 GB | Benutzerquelle (LDAPS) |
| SUBCA01 | 10.10.10.12 | 1.5 GB | Stellt TLS-Zertifikat aus, CRL über HTTP |
| AUTH01 | 10.10.10.20 | 5 GB | Authentik, Reverse Proxy, Apps |
| CLIENT01 | DHCP | 3 GB | Test der Anmeldung |



