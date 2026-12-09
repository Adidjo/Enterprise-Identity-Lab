# Enterprise Identity Lab

![Status](https://img.shields.io/badge/Status-in%20Arbeit-yellow)
![Plattform](https://img.shields.io/badge/Plattform-VMware%20Workstation-blue)
![Windows Server](https://img.shields.io/badge/Windows%20Server-AD%20DS%20%7C%20AD%20CS-0078D6)
![Authentik](https://img.shields.io/badge/SSO-Authentik-FD4B2D)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3595F5)

Nachbau einer kleinen Firmenumgebung in einem isolierten virtuellen Lab. Die Umgebung wird in drei aufeinander aufbauenden Projekten **aufgebaut, abgesichert, angegriffen und gehärtet**:

| # | Projekt | Kurzbeschreibung | Status |
|---|---------|------------------|--------|
| 0 | [Grundinfrastruktur](docs/00-grundinfrastruktur/README.md) | Active Directory, DNS, DHCP, Windows-11-Client | ⬜ offen |
| 1 | [Zweistufige PKI mit AD CS](docs/01-pki/README.md) | Offline-Root-CA, Issuing-CA, Autoenrollment, LDAPS | ⬜ offen |
| 2 | [Single Sign-On mit Authentik und MFA](docs/02-sso/README.md) | AD als Benutzerquelle, TOTP, OIDC und SAML | ⬜ offen |
| 3 | [Purple Team im eigenen AD](docs/03-purple-team/README.md) | Angriffe ausführen, mit Wazuh erkennen, härten | ⬜ offen |

> Status-Legende: ⬜ offen · 🟨 in Arbeit · ✅ abgeschlossen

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

## Gezeigte Kompetenzen

| Bereich | Inhalte |
|---------|---------|
| **Active Directory** | Domänenaufbau, OU-Design, Gruppen, GPOs, DNS, DHCP |
| **PKI** | Zweistufige CA-Hierarchie, Offline-Root, CDP/AIA, Zertifikatsvorlagen, Autoenrollment, LDAPS |
| **Identity & Access Management** | Single Sign-On, MFA (TOTP), OIDC, SAML, LDAP-Anbindung, gruppenbasierte Zugriffsregeln |
| **Linux & Container** | Ubuntu Server, Docker, Docker Compose, Reverse Proxy mit TLS |
| **Security Monitoring** | Wazuh SIEM, Sysmon, Windows-Eventlogs, Erkennungsregeln |
| **Offensive & Defensive Security** | Password-Spraying, Kerberoasting, AD CS ESC1 sowie die passende Erkennung und Härtung |
| **Härtung** | Windows LAPS, Protected Users, Tiering-Modell |
| **Dokumentation** | Netzwerkplan, Entscheidungsprotokoll, Fehleranalyse, Abnahmekriterien |

---

## Rahmenbedingungen

- **Hardware:** Laptop mit 16 GB RAM (ca. 4 GB für das Host-System)
- **Virtualisierung:** VMware Workstation Pro, isoliertes Host-only-Netz ohne Internet
- **Betrieb:** Pro Projekt laufen nur die benötigten VMs
- **Snapshots:** Vor jedem grösseren Schritt wird ein Snapshot angelegt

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

## Sicherheitshinweis

Dieses Lab läuft vollständig isoliert. Alle Angriffe in Projekt 3 richten sich ausschliesslich gegen die eigene Testumgebung. Das Repository enthält **keine Passwörter, privaten Schlüssel oder echten Personendaten**. Alle Benutzer sind fiktiv.

## Autor

**[Dein Name]** · [LinkedIn](https://www.linkedin.com/in/DEIN-PROFIL) · Ausbildung/Studium: [z. B. Informatiker EFZ Systemtechnik]
