# Projekt 1 – Zweistufige PKI mit AD CS

## Ausgangslage
In einer Firma tauchen auf internen Webseiten ständig Zertifikatswarnungen auf, und die Leute klicken sie einfach weg. Mit einer eigenen PKI (Public Key Infrastructure) stellt die Firma ihre Zertifikate selbst aus. Alle Firmengeräte vertrauen diesen Zertifikaten automatisch, und die Warnungen verschwinden.

## Ziel
Eine zweistufige Zertifizierungsstelle (Offline-Root-CA plus Issuing-CA), die automatisch Zertifikate an Computer und Server verteilt.

## Begriff Bedeutung
| Begriff | Bedeutung |
|---------|-----------|
| **Zertifikat** | Ein digitaler Ausweis für einen Server, Computer oder Benutzer. Er bestätigt: «Ich bin wirklich `dc01.lab.local`.» |
| **CA (Zertifizierungsstelle)** | Die «Passbehörde». Sie stellt Zertifikate aus und unterschreibt sie. |
| **Root-CA** | Die oberste CA. Ihr vertrauen alle Geräte. Sie unterschreibt nur die Issuing-CA. |
| **Issuing-CA** | Die CA, die im Alltag die Zertifikate an Computer und Server ausstellt. |

## Warum zwei Stufen und warum die Root-CA offline ist

Wer den Schlüssel der Root-CA stiehlt, kann Zertifikate fälschen, denen alle Geräte der Firma vertrauen. Darum ist die Root-CA fast immer ausgeschaltet und hängt nicht am Netz. Die eigentliche Arbeit erledigt die Issuing-CA. Wird sie einmal gehackt, sperrt man sie und lässt von der Root-CA eine neue unterschreiben. Die Root-CA selbst bleibt dabei unberührt.

```text
LAB Root CA (ROOTCA)          ← offline, unterschreibt nur die Issuing-CA
        │
LAB Issuing CA 01 (SUBCA01)   ← online, stellt im Alltag Zertifikate aus
        │
DC01 · CLIENT01 · später AUTH01
```














