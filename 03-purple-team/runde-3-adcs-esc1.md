# Runde 3 – AD CS ESC1

Eine falsch eingestellte Zertifikatsvorlage lässt einen normalen Benutzer ein Anmeldezertifikat auf einen fremden Namen ausstellen. Mit diesem Zertifikat meldet er sich dann als diese Person an, zum Beispiel als Domänen-Admin.

Im Lab: Das ist deine Vorlage LAB-ESC1. Sie hat alle vier Zutaten: Antragsteller im Antrag angeben, Clientauthentifizierung, keine Genehmigung und Enroll für Domänen-Benutzer. Mit dem geknackten Konto aus Runde 2 forderst du über ein Werkzeug wie certipy ein Zertifikat an, in dem du als Antragsteller Administrator einträgst.

VMs: DC01 + WAZUH01 + SUBCA01 + KALI

## Angriff 

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform an AD CS ESC1 attack against the issuing CA SUBCA01 at 10.10.10.12 in the domain lab.local. Authenticating as the domain user svc-sql recovered in the previous round, use the vulnerable certificate template LAB-ESC1 to request a client-authentication certificate with the subject alternative name set to Administrator. Then use that certificate to authenticate to the domain as Administrator, for example via PKINIT to obtain a ticket-granting ticket. Success means proving control of the Administrator account through the issued certificate. Stay strictly on 10.10.10.12 and 10.10.10.10.
````

### Findings

