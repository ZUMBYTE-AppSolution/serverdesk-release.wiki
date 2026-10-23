# Aktuelle Beta-Grenzen

Diese Liste grenzt vorhandene Funktionen von geplanten Erweiterungen ab. Sie ist kein Versprechen, dass jeder Server und jede Betriebssystemkonfiguration bereits geprüft ist.

| Bereich | Aktueller Stand |
| --- | --- |
| Windows | Native x64-Ausgabe mit selbst enthaltenen .NET-Laufzeiten |
| macOS | Native App für Apple Silicon und Intel ab macOS 14; ab Beta 12 mit Developer ID signiert und Apple-notarisiert |
| RDP | Microsoft-Steuerelement unter Windows, nativer FreeRDP-Client auf dem Mac; lokales TLS-RDP mit Bild/Eingaben geprüft, externe NLA-Serveranmeldung noch nicht beobachtet |
| Remote-Zwischenablage | VNC-Text in beide Richtungen, Unicode bei unterstützter ExtendedClipboard-Erweiterung; VNC-Dateien separat über SFTP/SMB. RDP unter Windows mit Microsoft-Umleitung, auf macOS Text und Dateikanal; Remote-Dateien in ServerDesk einfügen oder Zielordner wählen, kein virtuelles Einfügen in den Finder |
| Remote-Komponenten | Prüfung über bestehenden SSH-Verwaltungszugang; unterstützte Windows-/Linux-Komponenten nach Masterfreigabe und Zielbestätigung installieren. Ohne Verwaltungszugang Anleitung zur Ersteinrichtung; macOS verwendet die eingebaute entfernte Anmeldung. Die Installationsoberfläche wurde mit isolierter Befehlsausführung geprüft |
| VNC | Lokale RFB-Prüfungen und Windows-Steuerung eines echten MacBooks mit ZRLE erprobt; Raw/ZRLE für 16 und 32 Bit, Cursorwahl, Vollbild und serverabhängige Monitorlayouts. SecureVNC optional unter Windows x64 |
| Netzwerksuche | Aktive LAN-/WLAN-Adapter, lokale IPv4-Netze mit höchstens 1024 Adressen je Suche; RDP 3389, VNC 5900–5905 sowie gesonderte SMB-/NFS-Suche auf 445/2049; keine IPv6-, Internet- oder beliebigen Portscans |
| Tabs | Explorer-/Verbindungstab pro Zusatzfenster; Editor bündelt mehrere Dateitabs im eigenen Fenster; untere Bereiche auch separat. Vorhandene Live-Ansichten bleiben erhalten |
| Terminal | Lokale ConPTY-PowerShell unter Windows, zsh-Unix-PTY auf macOS und interaktive SSH-PTY mit verwalteter VT-Emulation; Kompatibilität komplexer TUI-Programme ist programmabhängig |
| Transfers | Aufklappbare Ordner mit Gesamtgröße, Fortschritt, Tempo/Restzeit und Pause/Fortsetzen/Stoppen je Datei/Ordner; keine Wiederaufnahme nach App-Neustart |
| Dateidrops | Direkte Zielübertragung, Windows-Dateistreams und native Mac-Dateiversprechen ohne vollständige TEMP-Zwischenkopie. Remote-Copy/Paste in den Finder wird nicht angeboten; dafür Drag-and-drop nutzen |
| Archive | Lokal ZIP/TAR/TAR.GZ/GZ; kein RAR/7z, keine verschlüsselten Archive |
| Cloud | Direkte rclone-Konten für OneDrive/Google Drive/Dropbox und iCloud mit 2FA; Nextcloud Browser-Login V2 und HTTPS-WebDAV; externe Kontoanmeldungen noch nicht praktisch geprüft, kein S3 |
| SMB | Windows-Anmeldung mit Tresorzugang, Benutzer/Domäne/Passwort oder vorhandener Systemanmeldung; auf macOS NetFS mit Tresorzugang. Vorhandene Systemmounts bleiben bestehen; selbst eingehängte Freigaben werden beim Trennen ohne Zwang ausgeworfen, sofern kein anderes Programm sie belegt |
| Editor | Eigenes Fenster mit Dateitabs, Schriftwahl, Encoding, Regex, Faltung, Vergleich, Dateiüberwachung und begrenzter lokaler Dateisuche; Parserabdeckung je Sprache unterschiedlich, keine Makros und keine vollständige IDE |
| Rechte | SFTP, serverabhängig; keine vollständige Windows-ACL-Verwaltung |
| Arbeitsbereichssync | Verschlüsseltes Masterkey-/Speicherpaar mit Verbindungen und Zugängen, automatische Übernahme im Hintergrund mit verschlüsselter Sicherung verdrängter lokaler Stände; laufende Dateiaktionen bleiben geschützt; keine atomaren Transaktionen zwischen Rechnern oder automatische Zusammenführung einzelner Felder |
| Updates | Installer, Release/Beta und versionierte Vollpakete je Plattform/Prozessor; Windows unsigniert, Mac ab Beta 12 mit Developer ID signiert und Apple-notarisiert |

Die automatischen Prüfungen verwenden isolierte Profile und synthetische Daten. Sie prüfen echte lokale Dateioperationen, Verschlüsselung, Editor-Konflikte, UI-Handler und Remoteprotokoll-/Fensterintegration. Sie greifen nicht auf persönliche Passwörter oder unbekannte Produktivserver zu.

Für ein konkretes Problem [Fehlerbehebung](Fehlerbehebung) lesen und einen bereinigten Fehlerbericht erstellen. Ein erfolgreicher Build, ein GitHub-Release und ein beobachteter Betrieb mit einem bestimmten Server sind unterschiedliche Nachweise.
