# Enterprise Identity Lab

![Plattform](https://img.shields.io/badge/Plattform-VMware%20Workstation-blue)
![Windows Server](https://img.shields.io/badge/Windows%20Server-AD%20DS%20%7C%20AD%20CS-0078D6)
![Authentik](https://img.shields.io/badge/SSO-Authentik-FD4B2D)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3595F5)

Nachbau einer kleinen Firmenumgebung in einem isolierten virtuellen Lab. Die Umgebung wird in drei aufeinander aufbauenden Projekten **aufgebaut, abgesichert, angegriffen und gehärtet**:

| # | Projekt | Kurzbeschreibung | 
|---|---------|------------------|
| 0 | [Grundinfrastruktur](00-grundinfrastruktur/README.md) | Active Directory, DNS, DHCP, Windows-11-Client
| 1 | [Zweistufige PKI mit AD CS](01-pki/README.md) | Offline-Root-CA, Issuing-CA, Autoenrollment, LDAPS |
| 2 | [Single Sign-On mit Authentik und MFA](02-sso/README.md) | AD als Benutzerquelle, TOTP, OIDC und SAML |
| 3 | [Purple Team im eigenen AD](03-purple-team/README.md) | Angriffe ausführen, mit Wazuh erkennen, härten |



---

## Architektur

<img width="4600" height="1890" alt="Gesamtuebersicht (2)" src="https://github.com/user-attachments/assets/d0ebefe8-19b9-4c06-b803-e8c205fe2e8f" />

