# Projekt 2 – Single Sign-On mit Authentik und MFA

[← Projekt 1 – PKI](../01-pki/README.md) · [Übersicht](../../README.md) · Weiter: [Projekt 3 – Purple Team →](../03-purple-team/README.md)

**Status:** ⬜ offen · **Zeitraum:** TT.MM.JJJJ – TT.MM.JJJJ

## Ausgangslage

Mitarbeitende brauchen für ihre Arbeit viele Anwendungen mit je eigenem Login. Viele nutzen überall dasselbe schwache Passwort. Verlässt jemand die Firma, muss jedes Konto einzeln gesperrt werden. Mit Single Sign-On gibt es nur noch ein Konto: einmal mit MFA anmelden und auf alle Apps zugreifen. Wird das Konto deaktiviert, ist der Zugriff überall sofort weg.

## Ziel

Einmal mit dem AD-Konto plus MFA anmelden und Zugriff auf mehrere Anwendungen erhalten.

## Architektur

```mermaid
flowchart LR
    USER["Benutzer auf CLIENT01"] -- "HTTPS 443" --> RP
    subgraph AUTH01["AUTH01 · 10.10.10.20 · Docker"]
        RP["Reverse Proxy<br/>Zertifikat von SUBCA01"]
        AK["Authentik<br/>Server + Worker + PostgreSQL"]
        PT["Portainer"]
        GF["Grafana"]
        NC["Nextcloud"]
        RP --> AK
        RP --> PT
        RP --> GF
        RP --> NC
    end
    AK -- "LDAPS 636" --> DC01["DC01<br/>Benutzer und Gruppen"]
    PT -. "OIDC" .-> AK
    GF -. "OIDC" .-> AK
    NC -. "SAML" .-> AK
```

## Beteiligte VMs

| VM | IP | RAM | Rolle |
|----|----|-----|-------|
| DC01 | 10.10.10.10 | 2 GB | Benutzerquelle (LDAPS) |
| SUBCA01 | 10.10.10.12 | 1.5 GB | Stellt TLS-Zertifikat aus, CRL über HTTP |
| AUTH01 | 10.10.10.20 | 5 GB | Authentik, Reverse Proxy, Apps |
| CLIENT01 | DHCP | 3 GB | Test der Anmeldung |

## Umsetzung

- [ ] **1. Linux-Server AUTH01 mit Docker aufsetzen**
  - Ubuntu Server LTS, statische IP 10.10.10.20, DNS 10.10.10.10
  - Docker Engine und Compose-Plugin (Pakete offline bereitstellen oder vorübergehend NAT-Adapter, danach wieder entfernen)
  - 📸 `screenshots/02-sso/01-docker-version.png`
- [ ] **2. Reverse Proxy mit Zertifikat von SUBCA01 (HTTPS)**
  - CSR auf AUTH01 erzeugen (SAN: auth, portainer, grafana, nextcloud .lab.local), mit Vorlage `LAB-Webserver` auf SUBCA01 ausstellen
  - Root- und Issuing-CA-Zertifikat auf AUTH01 ins Truststore aufnehmen (`/usr/local/share/ca-certificates/` + `update-ca-certificates`)
  - Konfiguration: `configs/02-sso/`
  - 📸 `02-zertifikat-browser-ohne-warnung.png`
- [ ] **3. Authentik installieren**
  - Offizielle `docker-compose.yml` von goauthentik.io verwenden, Geheimnisse in `.env` (nicht im Repo, siehe `.env.example`)
  - 📸 `03-authentik-admin.png`
- [ ] **4. AD per LDAPS als Benutzerquelle anbinden**
  - Dienstkonto `svc-authentik` (nur Leserechte) in `OU=Dienstkonten`
  - Server-URI `ldaps://dc01.lab.local:636`, Base DN `DC=lab,DC=local`
  - Benutzer und Gruppen synchronisieren
  - 📸 `04-ldap-source.png`, `05-sync-benutzer.png`
- [ ] **5. MFA mit TOTP erzwingen**
  - Authentication-Flow mit Stage «Authenticator Validation», TOTP als Pflicht
  - 📸 `06-mfa-totp.png`
- [ ] **6. Anwendungen anbinden**
  - Portainer per OIDC · Grafana per OIDC · Nextcloud per SAML
  - 📸 `07-portainer-sso.png`, `08-grafana-sso.png`, `09-nextcloud-sso.png`
- [ ] **7. Gruppenbasierte Zugriffsrichtlinien festlegen und testen**
  - Policy Bindings: Portainer nur `GG-App-Portainer`, Grafana nur `GG-App-Grafana`, Nextcloud nur `GG-App-Nextcloud`
  - Test: `hans.muster` (Vertrieb) wird bei Portainer abgewiesen
  - Test: Konto im AD deaktivieren → nach Sync kein Zugriff mehr
  - 📸 `10-zugriff-verweigert.png`

## Abnahme

| Kriterium | Prüfung | Ergebnis |
|-----------|---------|----------|
| Eine Anmeldung mit MFA gibt Zugriff auf alle drei Apps | `max.muster` meldet sich einmal an und öffnet Portainer, Grafana und Nextcloud | ⬜ |
| Zertifikat von der eigenen PKI, keine Browserwarnung | Schloss-Symbol, Aussteller «LAB Issuing CA 01» | ⬜ |
| Eine Gruppenregel greift | `hans.muster` erhält bei Portainer «Zugriff verweigert» | ⬜ |

## Entscheidungen

| # | Entscheidung | Alternativen | Begründung |
|---|--------------|--------------|------------|
| E1 | Authentik als Identity Provider | Keycloak, Microsoft Entra ID | Open Source, läuft lokal ohne Internet, moderne Oberfläche, OIDC und SAML in einem Produkt |
| E2 | LDAPS statt LDAP | LDAP auf Port 389 | Passwörter und Benutzerdaten werden verschlüsselt übertragen. Nutzt die PKI aus Projekt 1. |
| E3 | TOTP als MFA-Methode | WebAuthn/Passkeys, Push | Funktioniert offline mit jeder Authenticator-App |
| E4 | Zugriff über AD-Gruppen | Berechtigungen direkt in Authentik | Berechtigungen bleiben zentral im AD gepflegt (eine Quelle der Wahrheit) |
| E5 | Reverse Proxy: [Caddy / Traefik / Nginx] | | |
| E6 | | | |

## Probleme und Lösungen

| # | Problem | Ursache | Lösung |
|---|---------|---------|--------|
| P1 | | | |

## Erkenntnisse

- …
