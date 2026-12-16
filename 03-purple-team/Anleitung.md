# Schritte
| Schritt | Inhalt |
|:-------:|--------|
| 1 | Netz vollständig isolieren  |
| 2 | Wazuh (SIEM) aufsetzen, Agents plus Sysmon auf die Windows-VMs ausrollen |
| 3 | Absichtlich zwei Schwachstellen einbauen: ein schwaches Dienstkonto plus eine verwundbare Zertifikatsvorlage (ESC1) |
| 4 | Runde 1 – Password-Spraying: angreifen → in Wazuh erkennen → härten |
| 5 | Runde 2 – Kerberoasting: angreifen → erkennen → härten |
| 6 | Runde 3 – AD CS ESC1: angreifen → erkennen → härten |
| 7 | Abschluss-Härtung (LAPS, Protected Users, Tiering), alle Angriffe wiederholen |



# Schritt 1
> Wir stellen sicher, dass keine der Lab-VMs eine Verbindung nach draussen hat, und wir laden die zwei Images (Wazuh plus Kali) herunter, solange wir noch dürfen. Dein Lab-Netz VMnet2 ist schon seit der Grundinfrastruktur host-only. Wir prüfen das jetzt noch einmal gründlich, weil ab Schritt 4 echte Angriffswerkzeuge laufen.


Nun VMnet2 im Virtual Network Editor prüfen

VMware Workstation öffnen → Menü Edit → Virtual Network Editor
Falls die Schaltfläche Change Settings unten erscheint: darauf klicken (Administratorrechte)
In der Liste VMnet2 anklicken. Unten muss stehen:

<img width="603" height="530" alt="image" src="https://github.com/user-attachments/assets/c1b81073-9a5b-4ca1-98e3-185daa791de7" />

Nun Netzwerkadapter aller VMs prüfen
VM in der Bibliothek anklicken (nicht starten) → Rechtsklick → Settings
Links Network Adapter anklicken
Rechts muss Custom: VMnet2 gewählt sein. Steht dort NAT, Bridged oder ein anderes VMnet, stellst du es auf VMnet2 um.
Gibt es in der Liste links einen zweiten Network Adapter: diesen anklicken → Remove.
OK

Nun Images auf dem Laptop herunterladen
https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html
https://www.kali.org/get-kali/#kali-virtual-machines


# Schritt 2
> Wir machen aus dem heruntergeladenen Wazuh-Image die VM WAZUH01, geben ihr die feste Adresse 10.10.10.30, und öffnen zum ersten Mal das Wazuh-Dashboard. Wazuh ist unser SIEM: Es sammelt die Logs von den Windows-VMs, und erkennt daran später die Angriffe.

VMware Workstation → Menü File → Open
Die heruntergeladene Wazuh-OVA-Datei auswählen → Open
Im Import-Fenster:
Name: WAZUH01
Storage path: dein VM-Ordner (wie bei den anderen VMs)
Import klicken. Erscheint eine Meldung über «failed compliance / retry», klickst du auf Retry.
Nach dem Import die VM nicht starten. Rechtsklick auf WAZUH01 → Settings
Memory: auf 6144 MB stellen
Processors: auf 2 stellen
Network Adapter: auf Custom: VMnet2 stellen. Einen zweiten Adapter, falls vorhanden → Remove.
OK

Nun Tastatur auf Schweiz stellen und feste IP 10.10.10.30 setzen
WAZUH01 starten und warten, bis der Anmeldetext erscheint
Benutzer: wazuh-user
Passwort: wazuh

Gib diesen Befehl ein:
sudo localectl set-keymap ch

Damit das Layout sofort gilt:
sudo loadkeys ch

In VMware Rechtsklick auf WAZUH01 → Settings → Network Adapter → unten rechts Advanced…
Bei MAC Address steht eine Adresse wie 00:0C:29:7C:19:D9. Kopiere die Adresse
Cancel → Cancel (nichts ändern)

(DC01) Server-Manager → Tools → DHCP
dc01.lab.local → IPv4 aufklappen → Rechtsklick auf Bereich [10.10.10.0] LAB-Clients → Eigenschaften
Registerkarte Allgemein → Start-IP-Adresse: 10.10.10.30 → OK
Unter dem Bereich Rechtsklick auf Adresspool → Neuer Ausschlussbereich…
Start-IP-Adresse: 10.10.10.31 · End-IP-Adresse: 10.10.10.99 → Hinzufügen → Schliessen


Reservierung anlegen (DC01)
Unter dem Bereich Rechtsklick auf Reservierungen → Neue Reservierung…
Ausfüllen:
Feld	Wert
Reservierungsname	WAZUH01
IP-Adresse	10.10.10.30
MAC-Adresse	deine MAC aus Punkt 8, ohne Doppelpunkte, z. B. 000C29ABCDEF
Beschreibung	Wazuh SIEM
Unterstützte Typen	Beide
Hinzufügen → Schliessen

(DC01) DHCP-Konsole → dc01.lab.local → IPv4 → Bereich [10.10.10.0] → Adressleases
In der Liste die Zeile mit 10.10.10.104 suchen (Name wazuh oder ähnlich)
Rechtsklick → Löschen → Ja
Kontrolle unter Reservierungen: Dort steht [10.10.10.30] WAZUH01.

Nun auf WAZUH01
sudo reboot


Wenn es immernoch nicht funktioniert:
Die echte ID von WAZUH01 ablesen

(DC01) DHCP → IPv4 → Bereich [10.10.10.0] → Adressleases
Zieh das Fenster breiter, bis die Spalte Eindeutige ID zu sehen ist.
Doppelklick auf die Zeile 10.10.10.103 (oder halt auf die aktuelle Reservierung) wazuh.lab.local. Falls sich nichts öffnet, liest du die ID direkt in der Spalte Eindeutige ID ab.
Schreib diese ID genau ab. Sie ist deutlich länger als die MAC-Adresse.

Reservierung korrigieren
Unter Reservierungen → Rechtsklick auf [10.10.10.30] WAZUH01 → Eigenschaften
Im Feld MAC-Adresse die alte Adresse löschen und die lange ID aus Punkt 4 ohne Bindestriche eintragen
OK


nun auf WAZUH01
sudo reboot

jetzt 
ip -br a
> Jetzt sollte man die IP 10.10.10.30 haben


Nun Dashboard öffnen und DNS-Eintrag prüfen
(DC01) DNS-Manager → DC01 → Forward-Lookupzonen → lab.local
Rechtsklick in die Liste → Neuer Host (A oder AAAA)… → Name wazuh → IP 10.10.10.30 → Haken bei Verknüpften PTR-Eintrag erstellen → Host hinzufügen → Fertig
Gibt es zwei Einträge «wazuh» mit verschiedenen IPs, löschst du den falschen mit Rechtsklick → Löschen.

CLIENT01 starten und als LAB\max.muster anmelden
Startmenü → cmd → Eingabeaufforderung öffnen

ipconfig /flushdns

> Damit vergisst CLIENT01 alte Namensantworten.

nslookup wazuh.lab.local

> Unter Name muss wazuh.lab.local stehen und unter Address 10.10.10.30.


Nun Passwort anpassen von admin
sudo find / -name "wazuh-passwords-tool.sh" 2>/dev/null
> Pfad kopieren

sudo bash /usr/share/wazuh-indexer/tools/wazuh-passwords-tool.sh -u admin -p
> Pfad anpassen

Edge öffnen → https://wazuh.lab.local
Edge zeigt eine Zertifikatswarnung. Klick Erweitert → Weiter zu wazuh.lab.local (unsicher).
Wazuh bringt ein eigenes Zertifikat mit, das nicht von unserer PKI stammt. Wir binden es bewusst nicht an, weil das nicht zum Auftrag gehört.
Anmelden:
Benutzer: admin
Passwort: DeinPasswort

<img width="1029" height="781" alt="image" src="https://github.com/user-attachments/assets/fe262097-5377-47ea-bd5e-ec31c72877c8" />

Nun Vorbereitung für die Agents


Downloads (Laptop)
Leg auf dem Desktop den Ordner Lab-Install an. Darin legst du den Unterordner Sysmon an.
Öffne in Edge https://packages.wazuh.com/production/5.x/windows/wazuh-agent-5.0.0.msi und speichere die Datei in Lab-Install. Die Wazuh-Doku nennt genau diesen Link für wazuh-agent-5.0.0.msi. Der Agent muss die gleiche Version 5.0.0 haben wie dein Manager. documentation.wazuh.com
Öffne in Edge https://learn.microsoft.com/de-de/sysinternals/downloads/sysmon → Sysmon herunterladen → Sysmon.zip
Rechtsklick auf Sysmon.zip → Alle extrahieren… → Ziel Desktop\Lab-Install\Sysmon → Extrahieren
Öffne in Edge https://github.com/SwiftOnSecurity/sysmon-config → klick auf die Datei sysmonconfig-export.xml → oben rechts Download raw file → speichern in Lab-Install\Sysmon






















