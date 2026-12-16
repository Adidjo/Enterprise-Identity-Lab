# Schritte
| Schritt | Inhalt |
|:-------:|--------|
| 1 | Netz vollständig isolieren ← **jetzt** |
| 2 | Wazuh (SIEM) aufsetzen, Agents plus Sysmon auf die Windows-VMs ausrollen |
| 3 | Absichtlich zwei Schwachstellen einbauen: ein schwaches Dienstkonto plus eine verwundbare Zertifikatsvorlage (ESC1) |
| 4 | Runde 1 – Password-Spraying: angreifen → in Wazuh erkennen → härten |
| 5 | Runde 2 – Kerberoasting: angreifen → erkennen → härten |
| 6 | Runde 3 – AD CS ESC1: angreifen → erkennen → härten |
| 7 | Abschluss-Härtung (LAPS, Protected Users, Tiering), alle Angriffe wiederholen |



# Schritt 1
