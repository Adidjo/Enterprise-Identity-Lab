# Projekt 1 – Zweistufige PKI mit AD CS

## Ausgangslage
In einer Firma tauchen auf internen Webseiten ständig Zertifikatswarnungen auf, und die Leute klicken sie einfach weg. Mit einer eigenen PKI (Public Key Infrastructure) stellt die Firma ihre Zertifikate selbst aus. Alle Firmengeräte vertrauen diesen Zertifikaten automatisch, und die Warnungen verschwinden.

## Ziel
Eine zweistufige Zertifizierungsstelle (Offline-Root-CA plus Issuing-CA), die automatisch Zertifikate an Computer und Server verteilt.

## Architektur

<img width="3350" height="2900" alt="Netzwerkdiagramm-Grundinfrastruktur-PKI (1)" src="https://github.com/user-attachments/assets/7646632f-d305-484b-8edb-bdabfe3f847f" />




## Ablauf
1. **DHCP:** CLIENT01 erhält beim Start vom DHCP-Server auf DC01 eine IP-Adresse aus dem Bereich 10.10.10.100–200. Dazu bekommt er DC01 (10.10.10.10) als DNS-Server und die Domäne lab.local.
2. **DNS und Anmeldung:** CLIENT01 findet den Domänencontroller über DNS. Benutzer wie LAB\max.muster melden sich per Kerberos an DC01 an.
3. **Signierung der Issuing-CA:** SUBCA01 erzeugt eine Zertifikatsanforderung (.req). Sie wird per Transfer-Disk zur ausgeschalteten Root-CA gebracht, dort von «LAB Root CA» signiert und als .p7b zurück auf SUBCA01 installiert. Die Root-CA hat dabei keinen Netzwerkkontakt zu anderen Systemen.
4. **Vertrauen verteilen:** Das Root-Zertifikat ist im Active Directory veröffentlicht. Alle Domänengeräte übernehmen es automatisch in ihre vertrauenswürdigen Stammzertifizierungsstellen.
5. **Gruppenrichtlinie:** Die GPO «LAB-PKI-Autoenrollment» schaltet auf allen Domänencomputern die automatische Zertifikatsregistrierung ein.
6. **Zertifikatsantrag:** DC01 beantragt bei «LAB Issuing CA 01» automatisch ein Zertifikat der Vorlage LAB-DomainController, CLIENT01 und SUBCA01 eines der Vorlage LAB-Computer. Die CA stellt sie ohne manuellen Eingriff aus und erneuert sie vor Ablauf.
7. **Sperrprüfung:** Bevor ein Gerät einem Zertifikat vertraut, lädt es die Sperrlisten und CA-Zertifikate über HTTP von http://pki.lab.local/CertEnroll. Der Webserver IIS auf SUBCA01 stellt sie bereit.
8. **LDAPS:** Mit seinem Zertifikat nimmt DC01 verschlüsselte LDAP-Verbindungen auf dc01.lab.local:636 an. Diese Verbindung nutzt Authentik in Projekt 2, um Benutzer und Gruppen sicher abzufragen.
