# Grundinfrastruktur – Active Directory, DNS, DHCP

[← Zurück zur Übersicht](../../README.md) · Weiter: [Projekt 1 – PKI →](../01-pki/README.md)

**Status:** ⬜ offen · **Zeitraum:** TT.MM.JJJJ – TT.MM.JJJJ

## Ziel

Eine funktionierende Windows-Domäne **lab.local** als Basis für alle weiteren Projekte: Domänencontroller mit DNS und DHCP, ein domänenintegrierter Windows-11-Client sowie eine saubere OU-, Gruppen- und Benutzerstruktur.

## Beteiligte VMs

| VM | IP | RAM | Rolle |
|----|----|-----|-------|
| DC01 | 10.10.10.10 | 2 GB | AD DS, DNS, DHCP |
| CLIENT01 | DHCP | 4 GB | Windows 11 |

## Umsetzung

- [ ] **1. Virtualisierung und isoliertes Netz**
  - VMware Workstation Pro installiert
  - Virtual Network Editor: Host-only-Netz 10.10.10.0/24 angelegt, **VMware-DHCP deaktiviert**
  - 📸 `screenshots/00-grundinfrastruktur/01-vmnet-host-only.png`
- [ ] **2. DC01 installieren und Domäne lab.local aufsetzen**
  - Statische IP und Hostname: [`scripts/00-grundinfrastruktur/01-dc01-netzwerk.ps1`](../../scripts/00-grundinfrastruktur/01-dc01-netzwerk.ps1)
  - AD DS und neue Gesamtstruktur: [`02-dc01-adds.ps1`](../../scripts/00-grundinfrastruktur/02-dc01-adds.ps1)
  - DHCP und DNS-Reverse-Zone: [`03-dc01-dhcp-dns.ps1`](../../scripts/00-grundinfrastruktur/03-dc01-dhcp-dns.ps1)
  - 📸 `02-adds-installiert.png`, `03-dhcp-bereich.png`
- [ ] **3. CLIENT01 in die Domäne aufnehmen**
  - Erhält IP per DHCP von DC01, Domänenbeitritt mit `Add-Computer -DomainName lab.local -Restart`
  - 📸 `04-client01-domaene.png`
- [ ] **4. Benutzer, Gruppen und OUs anlegen**
  - [`04-ou-gruppen-benutzer.ps1`](../../scripts/00-grundinfrastruktur/04-ou-gruppen-benutzer.ps1)
  - 📸 `05-ou-struktur.png`

## OU-Struktur

```text
lab.local
└── LAB
    ├── Admins          Administrative Konten (Tier 0)
    ├── Benutzer
    │   ├── IT
    │   ├── HR
    │   └── Vertrieb
    ├── Computer        Standard-Ziel für neue Clients (redircmp)
    ├── Dienstkonten
    ├── Gruppen
    └── Server
```

## Abnahme

| Kriterium | Prüfung | Ergebnis |
|-----------|---------|----------|
| Domäne lab.local läuft | `Get-ADDomain` auf DC01 | ⬜ |
| DNS löst intern auf | `Resolve-DnsName dc01.lab.local` auf CLIENT01 | ⬜ |
| DHCP verteilt Adressen | `ipconfig /all` auf CLIENT01 zeigt 10.10.10.1xx und DNS 10.10.10.10 | ⬜ |
| Client ist Domänenmitglied | Anmeldung mit `LAB\max.muster` auf CLIENT01 | ⬜ |
| Kein Internetzugang | `Test-NetConnection 8.8.8.8` schlägt fehl | ⬜ |

## Entscheidungen

| # | Entscheidung | Alternativen | Begründung |
|---|--------------|--------------|------------|
| E1 | Domänenname `lab.local` | `ad.firma.ch` (Subdomain einer echten Domain) | Vorgabe des Auftrags, rein internes Lab ohne öffentliche Domain. In der Praxis wäre eine Subdomain einer registrierten Domain Best Practice. |
| E2 | DHCP auf DC01 statt VMware-DHCP | VMware-DHCP | DHCP-Optionen (DNS-Server, Domäne) zentral im AD steuerbar, realitätsnah |
| E3 | Eigene OU `LAB` statt Standardcontainer | Standardcontainer `Users`/`Computers` | GPOs lassen sich nur auf OUs verknüpfen |
| E4 | | | |

## Probleme und Lösungen

| # | Problem | Ursache | Lösung |
|---|---------|---------|--------|
| P1 | | | |

## Erkenntnisse

- …
