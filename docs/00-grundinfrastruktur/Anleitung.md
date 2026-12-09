## VMware Netz einrichten
Gehe in VMware Workstation auf Edit dann auf virtual network Editor 
Klicke auf Add Network…
Wähle im kleinen Fenster VMnet2 aus und klicke OK. VMnet2 erscheint jetzt in der Liste.
Klicke in der Liste auf VMnet2, damit die Zeile markiert ist.
Wähle unten Host-only (connect VMs internally in a private network).
Lass Connect a host virtual adapter to this network angehakt. Damit kann dein Laptop die VMs erreichen, das Internet bleibt trotzdem draussen.
Entferne den Haken bei Use local DHCP service to distribute IP address to VMs.
Trage bei Subnet IP 10.10.10.0 ein.
Trage bei Subnet mask 255.255.255.0 ein.
Klicke auf Apply und danach auf OK.

<img width="601" height="531" alt="image" src="https://github.com/user-attachments/assets/8ea426ca-59e0-47e4-8f22-5abdb542c36d" />

## Windows Server einrichten (DC01)
Lade Windows Server 2025 Evaluation als ISO herunter. Du findest es im Microsoft Evaluation Center. Die Testversion ist gratis und läuft 180 Tage.
Klicke in VMware auf File → New Virtual Machine…
Wähle Typical (recommended) → Next.
Wähle I will install the operating system later → Next.
(So installierst du Windows selbst Schritt für Schritt und VMware macht nichts automatisch.)
Wähle bei Guest operating system Microsoft Windows und als Version Windows Server 2025 → Next.
Gib als Virtual machine name DC01 ein → Next.
Stelle die Maximum disk size auf 60 GB und wähle Store virtual disk as a single file → Next.
Klicke auf Customize Hardware… und stelle Folgendes ein:
Memory: 2048 MB
Processors: 2
New CD/DVD: wähle Use ISO image file und dann die heruntergeladene Windows-Server-ISO
Network Adapter: wähle Custom: Specific virtual network und dann VMnet2
Close → Finish.
Wähle DC01 aus und klicke auf Power on this virtual machine.
Erscheint «Press any key to boot from CD or DVD», klicke sofort ins VM-Fenster und drück eine Taste.
Wähle Sprache und Tastatur Deutsch (Schweiz) → Weiter.
Wähle Windows Server installieren und bestätige die Hinweise mit Weiter.
Wähle als Edition Windows Server 2025 Standard Evaluation (Desktopdarstellung) → Weiter.
Lizenzbedingungen → Akzeptieren.
Wähle Laufwerk 0 – Nicht zugewiesener Speicherplatz → Weiter → Installieren.
Warte, bis die VM neu startet. Das dauert ungefähr 10 bis 15 Minuten.
Setze ein Administrator-Passwort und speichere es in deinem Passwort-Manager. Es kommt nicht ins Repo.
Melde dich an. In der VM drückst du dafür in VMware Ctrl+Alt+Insert statt Ctrl+Alt+Del.
Klicke in VMware auf VM → Install VMware Tools…
Öffne in der VM den Explorer → DVD-Laufwerk und starte setup64.exe.
Wähle Typical, klicke Install und starte danach neu.
VM → Snapshot → Take Snapshot… → Name: DC01-01-Windows-installiert





