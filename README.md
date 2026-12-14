# Enterprise Identity Lab

![Plattform](https://img.shields.io/badge/Plattform-VMware%20Workstation-blue)
![Windows Server](https://img.shields.io/badge/Windows%20Server-AD%20DS%20%7C%20AD%20CS-0078D6)
![Authentik](https://img.shields.io/badge/SSO-Authentik-FD4B2D)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3595F5)

Nachbau einer kleinen Firmenumgebung in einem isolierten virtuellen Lab. Die Umgebung wird in drei aufeinander aufbauenden Projekten **aufgebaut, abgesichert, angegriffen und gehärtet**:

| # | Projekt | Kurzbeschreibung | 
|---|---------|------------------|
| 0 | [Grundinfrastruktur](docs/00-grundinfrastruktur/README.md) | Active Directory, DNS, DHCP, Windows-11-Client
| 1 | [Zweistufige PKI mit AD CS](docs/01-pki/README.md) | Offline-Root-CA, Issuing-CA, Autoenrollment, LDAPS |
| 2 | [Single Sign-On mit Authentik und MFA](docs/02-sso/README.md) | AD als Benutzerquelle, TOTP, OIDC und SAML |
| 3 | [Purple Team im eigenen AD](docs/03-purple-team/README.md) | Angriffe ausführen, mit Wazuh erkennen, härten |



---

## Architektur

```mermaid
flowchart LR
    subgraph NET["Host-only-Netz 10.10.10.0/24 · Domäne lab.local · kein Internet"]
        DC01["DC01<br/>10.10.10.10<br/>AD DS · DNS · DHCP"]
        ROOTCA["ROOTCA<br/>10.10.10.11<br/>Offline Root-CA"]
        SUBCA01["SUBCA01<br/>10.10.10.12<br/>Issuing-CA · IIS"]
        AUTH01["AUTH01<br/>10.10.10.20<br/>Authentik · Docker"]
        WAZUH01["WAZUH01<br/>10.10.10.30<br/>Wazuh SIEM"]
        KALI["KALI<br/>10.10.10.66<br/>Angreifer-VM"]
        CLIENT01["CLIENT01<br/>DHCP<br/>Windows 11"]
    end

    ROOTCA -. "signiert (offline)" .-> SUBCA01
    SUBCA01 -- "Zertifikate · CRL/AIA über HTTP" --> DC01
    SUBCA01 -- "Autoenrollment" --> CLIENT01
    SUBCA01 -- "TLS-Zertifikat" --> AUTH01
    AUTH01 -- "LDAPS 636" --> DC01
    CLIENT01 -- "SSO + MFA" --> AUTH01
    DC01 -- "Wazuh-Agent · Sysmon" --> WAZUH01
    CLIENT01 -- "Wazuh-Agent · Sysmon" --> WAZUH01
    KALI -. "Angriffe" .-> DC01
```

Details: [Netzwerkplan](docs/netzwerkplan.md) · [Ressourcenplanung (RAM)](docs/ressourcenplanung.md)


---

## Repository-Struktur

```text
enterprise-identity-lab/
├── README.md                     Übersicht (diese Datei)
├── docs/
│   ├── netzwerkplan.md           IP-Plan, DNS-Einträge, Ports
│   ├── ressourcenplanung.md      RAM-Verteilung pro Projekt
│   ├── 00-grundinfrastruktur/    Dokumentation Grundinfrastruktur
│   ├── 01-pki/                   Dokumentation Projekt 1
│   ├── 02-sso/                   Dokumentation Projekt 2
│   ├── 03-purple-team/           Dokumentation Projekt 3
│   └── vorlagen/                 Vorlage für Angriffsrunden
├── scripts/                      PowerShell- und Bash-Skripte
├── configs/                      Konfigurationsdateien (ohne Geheimnisse)
└── screenshots/                  Screenshots pro Projekt
```


