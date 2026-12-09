# Ressourcenplanung (RAM)

[← Zurück zur Übersicht](../README.md)

Der Laptop hat 16 GB RAM. Rund 4 GB bleiben für das Host-System reserviert. Für die VMs stehen also etwa **12 GB** zur Verfügung. Deshalb laufen pro Projekt nur die VMs, die wirklich gebraucht werden.

## RAM pro VM und Projekt

| VM | Grundinfra | Projekt 1 | Projekt 2 | Projekt 3 |
|----|-----------:|----------:|----------:|----------:|
| DC01 | 2 GB | 2 GB | 2 GB | 2 GB |
| ROOTCA | – | 2 GB (nur kurz) | – | – |
| SUBCA01 | – | 2 GB | 1.5 GB | 1.5 GB |
| AUTH01 | – | – | 5 GB | – |
| WAZUH01 | – | – | – | 4 GB |
| KALI | – | – | – | 2 GB |
| CLIENT01 | 4 GB | 4 GB | 3 GB | 2.5 GB |
| **Total** | **6 GB** | **10 GB** | **11.5 GB** | **12 GB** |

## Massnahmen gegen RAM-Knappheit

- **ROOTCA** läuft nur zum Signieren der Issuing-CA und zum Erneuern der Root-CRL. Danach wird sie ausgeschaltet.
- **Windows Server Core** statt Desktop-Erfahrung für DC01 und SUBCA01 spart jeweils ca. 0.5–1 GB.
- **Wazuh-Indexer:** Java-Heap begrenzen (`-Xms1g` und `-Xmx1g` in `/etc/wazuh-indexer/jvm.options`).
- **AUTH01:** Nextcloud, Grafana und Portainer nur starten, wenn sie getestet werden.
- **Projekt 3:** AUTH01 bleibt ausgeschaltet, ausser ein Angriff zielt auf das SSO.

## Messwerte (selbst ausfüllen)

| Projekt | Geplantes Total | Tatsächlich gemessen | Bemerkung |
|---------|----------------:|---------------------:|-----------|
| Grundinfra | 6 GB | | |
| Projekt 1 | 10 GB | | |
| Projekt 2 | 11.5 GB | | |
| Projekt 3 | 12 GB | | |
