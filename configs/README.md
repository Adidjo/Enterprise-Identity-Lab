# Konfigurationsdateien

[← Zurück zur Übersicht](../README.md)

| Ordner | Inhalt |
|--------|--------|
| `01-pki/` | `CAPolicy.inf` für Root-CA und Issuing-CA, Exporte der Zertifikatsvorlagen-Einstellungen |
| `02-sso/` | Reverse-Proxy-Konfiguration, `docker-compose.yml`, `.env.example`, Authentik-Blueprints oder Exporte |
| `03-purple-team/` | Sysmon-Konfiguration, eigene Wazuh-Regeln (`local_rules.xml`), GPO-Berichte der Härtung |

## Regeln vor jedem Commit

- Keine Passwörter, Tokens, Client-Secrets oder privaten Schlüssel
- Geheimnisse nur als Platzhalter in `*.example`-Dateien
- Vor dem Push prüfen: `git diff --cached` und nach `password`, `secret`, `BEGIN PRIVATE KEY` suchen
