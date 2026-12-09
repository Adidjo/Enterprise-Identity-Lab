# Netzwerkplan

[← Zurück zur Übersicht](../README.md)

## Netz

| Eigenschaft | Wert |
|-------------|------|
| Netztyp | VMware Host-only (z. B. VMnet2), **ohne** NAT und ohne Internet |
| Subnetz | 10.10.10.0/24 |
| Gateway | keines (isoliert) |
| DNS-Server | 10.10.10.10 (DC01) |
| DHCP-Server | 10.10.10.10 (DC01), Bereich 10.10.10.100–10.10.10.200 |
| VMware-DHCP | **deaktiviert** (sonst konkurriert er mit DC01) |
| Domäne | lab.local (NetBIOS: LAB) |

## Hosts

| Hostname | IP-Adresse | Betriebssystem | Rolle | Domänenmitglied | Projekt |
|----------|------------|----------------|-------|-----------------|---------|
| DC01 | 10.10.10.10 | Windows Server 2022/2025 | AD DS, DNS, DHCP | ja (DC) | Grundlage |
| ROOTCA | 10.10.10.11 | Windows Server 2022/2025 | Offline Root-CA | **nein** (Arbeitsgruppe) | 1 |
| SUBCA01 | 10.10.10.12 | Windows Server 2022/2025 | Issuing-CA, IIS (CDP/AIA) | ja | 1 |
| AUTH01 | 10.10.10.20 | Ubuntu Server LTS | Authentik, Docker, Reverse Proxy | nein | 2 |
| WAZUH01 | 10.10.10.30 | Ubuntu Server LTS | Wazuh SIEM | nein | 3 |
| KALI | 10.10.10.66 | Kali Linux | Angreifer-VM | nein | 3 |
| CLIENT01 | DHCP | Windows 11 | Arbeitsplatz | ja | alle |

## DNS-Einträge (Zone lab.local)

| Name | Typ | Ziel | Zweck |
|------|-----|------|-------|
| pki | CNAME | SUBCA01.lab.local | HTTP-Pfad für CRL und CA-Zertifikate |
| auth | A | 10.10.10.20 | Authentik |
| portainer | A | 10.10.10.20 | Portainer (über Reverse Proxy) |
| grafana | A | 10.10.10.20 | Grafana (über Reverse Proxy) |
| nextcloud | A | 10.10.10.20 | Nextcloud (über Reverse Proxy) |
| wazuh | A | 10.10.10.30 | Wazuh-Dashboard |

## Wichtige Ports

| Von | Nach | Port | Zweck |
|-----|------|------|-------|
| Clients/Server | SUBCA01 | 80/TCP | CRL- und AIA-Abruf |
| AUTH01 | DC01 | 636/TCP | LDAPS (Benutzer-Synchronisation) |
| CLIENT01 | AUTH01 | 443/TCP | SSO und Anwendungen |
| Windows-VMs | WAZUH01 | 1514/TCP, 1515/TCP | Wazuh-Agent (Events, Registrierung) |
| CLIENT01 | WAZUH01 | 443/TCP | Wazuh-Dashboard |

## Diagramm

```mermaid
flowchart TB
    subgraph HOST["Laptop (Host) · VMware Workstation Pro"]
        subgraph VMNET["Host-only-Netz 10.10.10.0/24"]
            DC01["DC01 · .10"]
            ROOTCA["ROOTCA · .11<br/>(meist ausgeschaltet)"]
            SUBCA01["SUBCA01 · .12"]
            AUTH01["AUTH01 · .20"]
            WAZUH01["WAZUH01 · .30"]
            KALI["KALI · .66"]
            CLIENT01["CLIENT01 · DHCP"]
        end
    end
    INTERNET(("Internet")) x--x VMNET
```
