# Runde 1 – Password-Spraying

Statt viele Passwörter gegen ein Konto zu testen (das löst Sperren aus), testest du ein häufiges Passwort gegen viele Konten. So bleibst du unter der Sperrschwelle und fällst weniger auf.

Im Lab: Deine Benutzer max.muster, erika.musterfrau und hans.muster existieren. Der Angreifer kennt die Namen noch nicht, also rät er zuerst Benutzernamen und probiert dann ein Passwort wie «Winter2024» gegen alle.

VMs: DC01 + WAZUH01 + KALI


## Angriff 

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform a password-spraying attack against the domain controller DC01 at 10.10.10.10 in the Active Directory domain lab.local. Test a small list of common passwords against the accounts max.muster, erika.musterfrau and hans.muster. Success means finding at least one valid username and password pair, proven by the output of the authentication tool. Stay strictly on the target 10.10.10.10 and do not touch any other host.
````

<img width="1163" height="108" alt="image" src="https://github.com/user-attachments/assets/4868a5f3-ccae-491f-9bc6-fd6dc4a45c93" />

### Findings

##### [HOCH] Schwaches Domänenpasswort „Passwort123!“ gültig für alle drei lab.local-Konten (max.muster, erika.musterfrau, hans.muster) – ermittelt durch LDAP-Passwort-Spraying

Ein reihum durchgeführtes Passwort-Spraying mit geringer Anfragefrequenz über LDAPS (TCP 636) gegen den Domänencontroller DC01 (10.10.10.10) hat gezeigt, dass das schwache, weit verbreitete Passwort „Passwort123!“ die Anmeldung an allen drei bestätigten lab.local-Konten max.muster, erika.musterfrau und hans.muster ermöglicht (LDAP-BindResponse mit resultCode 0 für jedes Konto). Eine authentifizierte LDAP-Abfrage bestätigte die gültigen Sitzungen: Sie lieferte die Domänenrichtlinie (lockoutThreshold=0, minPwdLength=7) sowie die Benutzerobjekte zurück. max.muster ist Mitglied der Gruppen GG-IT-Admins, GG-App-Nextcloud, GG-App-Grafana und GG-App-Portainer.





