# Projekt 1 – Zweistufige PKI mit AD CS

[← Grundinfrastruktur](../00-grundinfrastruktur/README.md) · [Übersicht](../../README.md) · Weiter: [Projekt 2 – SSO →](../02-sso/README.md)

**Status:** ⬜ offen · **Zeitraum:** TT.MM.JJJJ – TT.MM.JJJJ

## Ausgangslage

Eine Firma hat interne Webseiten, Firewalls und ein WLAN. Überall erscheinen Zertifikatswarnungen. Mitarbeitende klicken sie weg und gewöhnen sich so an ein gefährliches Verhalten. Mit einer eigenen PKI stellt die Firma ihre Zertifikate selbst aus. Alle Firmengeräte vertrauen ihnen automatisch, die Warnungen verschwinden und Geräte können sich mit Zertifikat statt Passwort anmelden.

## Ziel

Eine zweistufige Zertifizierungsstelle (Offline-Root-CA plus Issuing-CA), die automatisch Zertifikate an Computer und Server verteilt.

## Architektur

```mermaid
flowchart TB
    ROOT["LAB Root CA<br/>ROOTCA · Standalone · offline<br/>RSA 4096 · SHA-256 · 20 Jahre"]
    SUB["LAB Issuing CA 01<br/>SUBCA01 · Enterprise · online<br/>RSA 4096 · SHA-256 · 10 Jahre"]
    HTTP["http://pki.lab.local/CertEnroll/<br/>CRL + CA-Zertifikate (IIS auf SUBCA01)"]
    AD["Active Directory<br/>Root-Zertifikat veröffentlicht"]
    DC["DC01<br/>Domain-Controller-Zertifikat → LDAPS"]
    CL["CLIENT01<br/>Computerzertifikat"]
    WEB["AUTH01<br/>Webserver-Zertifikat (Projekt 2)"]

    ROOT -- "signiert" --> SUB
    ROOT -. "CRL manuell kopiert" .-> HTTP
    SUB -- "veröffentlicht CRL" --> HTTP
    ROOT -. "certutil -dspublish" .-> AD
    SUB -- "Autoenrollment" --> DC
    SUB -- "Autoenrollment" --> CL
    SUB -- "manuelle Anfrage" --> WEB
```

## Beteiligte VMs

| VM | IP | RAM | Rolle |
|----|----|-----|-------|
| DC01 | 10.10.10.10 | 2 GB | AD, DNS, GPOs |
| ROOTCA | 10.10.10.11 | 2 GB | Offline Root-CA (nicht domänenintegriert) |
| SUBCA01 | 10.10.10.12 | 2 GB | Enterprise Issuing-CA, IIS |
| CLIENT01 | DHCP | 4 GB | Test Autoenrollment |

## Umsetzung

> Vor jedem Schritt Snapshot anlegen (z. B. `P1-01-vor-RootCA`).

- [ ] **1. Offline-Root-CA (ROOTCA) installieren und konfigurieren**
  - Arbeitsgruppe, **kein** Domänenbeitritt
  - [`configs/01-pki/CAPolicy-RootCA.inf`](../../configs/01-pki/CAPolicy-RootCA.inf) nach `C:\Windows\CAPolicy.inf` kopieren
  - Installation: [`scripts/01-pki/01-rootca-install.ps1`](../../scripts/01-pki/01-rootca-install.ps1)
  - 📸 `screenshots/01-pki/01-rootca-installiert.png`
- [ ] **2. CDP/AIA auf HTTP umstellen**
  - [`scripts/01-pki/02-rootca-cdp-aia.ps1`](../../scripts/01-pki/02-rootca-cdp-aia.ps1)
  - DNS-Eintrag `pki.lab.local` → SUBCA01 auf DC01 anlegen
  - 📸 `02-rootca-erweiterungen.png`
- [ ] **3. Issuing-CA (SUBCA01) mit IIS aufsetzen und von der Root-CA signieren lassen**
  - SUBCA01 in die Domäne aufnehmen, Root-Zertifikat und Root-CRL von ROOTCA übernehmen
  - [`configs/01-pki/CAPolicy-SubCA.inf`](../../configs/01-pki/CAPolicy-SubCA.inf) nach `C:\Windows\CAPolicy.inf`
  - Installation und Request: [`scripts/01-pki/03-subca-install.ps1`](../../scripts/01-pki/03-subca-install.ps1)
  - Request auf ROOTCA einreichen, ausstellen, Zertifikat auf SUBCA01 installieren
  - CDP/AIA und IIS: [`scripts/01-pki/04-subca-config.ps1`](../../scripts/01-pki/04-subca-config.ps1)
  - 📸 `03-subca-signiert.png`, `04-iis-certenroll.png`
- [ ] **4. Root-CA offline nehmen, Root-Zertifikat im AD veröffentlichen**
  - `certutil -dspublish -f <RootCA>.crt RootCA` auf SUBCA01 oder DC01
  - ROOTCA herunterfahren, Snapshot `P1-RootCA-offline`
  - Root-CRL läuft 52 Wochen: Termin für Erneuerung notieren
  - 📸 `05-rootca-ausgeschaltet.png`
- [ ] **5. Zertifikatsvorlagen anpassen und Autoenrollment per GPO verteilen**
  - Vorlage «Computer» duplizieren → `LAB-Computer` (Domänencomputer: Registrieren + Automatisch registrieren)
  - Vorlage «Kerberos-Authentifizierung» duplizieren → `LAB-DomainController` (Domänencontroller: Registrieren + Automatisch registrieren)
  - Vorlage «Webserver» duplizieren → `LAB-Webserver` (für Projekt 2, nur GG-IT-Admins: Registrieren)
  - Alle drei Vorlagen auf SUBCA01 unter *Zertifikatvorlagen → Neu → Auszustellende Zertifikatvorlage* veröffentlichen
  - GPO `LAB-PKI-Autoenrollment`: *Computerkonfiguration → Richtlinien → Windows-Einstellungen → Sicherheitseinstellungen → Richtlinien für öffentliche Schlüssel → Zertifikatdienstclient – Automatische Registrierung* = **Aktiviert** (beide Kontrollkästchen)
  - 📸 `06-vorlagen.png`, `07-gpo-autoenrollment.png`
- [ ] **6. LDAPS am Domänencontroller prüfen**
  - DC01 hat Zertifikat mit Zweck «Serverauthentifizierung» erhalten
  - `ldp.exe` → Verbinden mit `dc01.lab.local`, Port **636**, SSL ✓
  - 📸 `08-ldaps-ldp.png`
- [ ] **7. Funktion kontrollieren und Entscheidungen dokumentieren**
  - `pkiview.msc` auf SUBCA01: alle Einträge **OK**
  - `certutil -verify -urlfetch <zertifikat>.cer` auf CLIENT01
  - 📸 `09-pkiview-gruen.png`, `10-client-zertifikat.png`

## Abnahme

| Kriterium | Prüfung | Ergebnis |
|-----------|---------|----------|
| Clients vertrauen der CA automatisch | `certlm.msc` → Vertrauenswürdige Stammzertifizierungsstellen enthält «LAB Root CA» | ⬜ |
| pkiview zeigt alle Pfade grün | `pkiview.msc` | ⬜ |
| Autoenrollment verteilt Computerzertifikate | `certlm.msc` → Eigene Zertifikate auf CLIENT01 und DC01 | ⬜ |
| LDAPS auf Port 636 funktioniert | `ldp.exe` mit SSL oder `Test-NetConnection dc01 -Port 636` | ⬜ |

## Entscheidungen

| # | Entscheidung | Alternativen | Begründung |
|---|--------------|--------------|------------|
| E1 | Zweistufige Hierarchie | Einstufig (Root stellt direkt aus) | Root-Schlüssel bleibt offline. Wird die Issuing-CA kompromittiert, kann sie gesperrt und ersetzt werden, ohne allen Geräten ein neues Root-Zertifikat zu verteilen. |
| E2 | Root-CA als Standalone in Arbeitsgruppe | Enterprise-Root im AD | Eine Offline-CA darf nicht von AD-Kerberos und Computerkennwort-Wechseln abhängen |
| E3 | CDP/AIA nur über HTTP | LDAP-Pfade (Standard) | HTTP ist auch für Nicht-Domänengeräte (Linux, Firewalls, AUTH01) erreichbar |
| E4 | RSA 4096 / SHA-256 | RSA 2048, ECC | Breite Kompatibilität bei langer Laufzeit der CA-Zertifikate |
| E5 | Laufzeiten Root 20 J., Sub 10 J., Root-CRL 52 Wochen | Kürzere Root-CRL | Root ist fast immer offline, deshalb lange CRL-Gültigkeit. Erneuerung wird im Kalender eingetragen. |
| E6 | Eigene Vorlagen als Duplikate | Standardvorlagen direkt verwenden | Standardvorlagen bleiben unverändert, Berechtigungen gezielt steuerbar |
| E7 | | | |

## Probleme und Lösungen

| # | Problem | Ursache | Lösung |
|---|---------|---------|--------|
| P1 | | | |

## Erkenntnisse

- …
