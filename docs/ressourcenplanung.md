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


