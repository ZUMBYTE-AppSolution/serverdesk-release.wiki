# Aktuelle Beta-Grenzen

Diese Liste grenzt vorhandene Funktionen von geplanten Erweiterungen ab. Sie ist kein Versprechen, dass jeder Server und jede Betriebssystemkonfiguration bereits geprüft ist.

| Bereich | Aktueller Stand |
| --- | --- |
| Windows | Native x64-Ausgabe mit selbst enthaltenen .NET-Laufzeiten |
| macOS | Gemeinsame Basis und ICNS vorbereitet; kein geprüftes signiertes Paket |
| RDP | Echtes Microsoft-Steuerelement unter Windows eingebettet; externe Serveranmeldung noch nicht beobachtet |
| VNC | Echter lokaler RFB-Handshake, Bild und Eingaben geprüft; serverabhängige Sicherheitsverfahren |
| Netzwerksuche | Aktive LAN-/WLAN-Adapter, lokale IPv4-Netze mit höchstens 1024 Adressen je Suche; RDP 3389, VNC 5900–5905; keine IPv6-, Internet- oder beliebigen Portscans |
| Tabs | Explorer-/Verbindungstab pro Zusatzfenster; Editor bündelt mehrere Dateitabs im eigenen Fenster; untere Bereiche auch separat. Vorhandene Live-Ansichten bleiben erhalten |
| Terminal | Lokale ConPTY-PowerShell und interaktive SSH-PTY mit verwalteter VT-Emulation; Kompatibilität komplexer TUI-Programme ist programmabhängig |
| Transfers | Aufklappbare Ordner mit Gesamtgröße, Fortschritt, Tempo/Restzeit und Pause/Fortsetzen/Stoppen je Datei/Ordner; keine Wiederaufnahme nach App-Neustart |
| Dateidrops | Direkte Zielübertragung und Windows-Dateistreams ohne vollständige TEMP-Zwischenkopie; andere Zielanwendungen können vom Windows-Explorer abweichen |
| Archive | Lokal ZIP/TAR/TAR.GZ/GZ; kein RAR/7z, keine verschlüsselten Archive |
| Cloud | Direkte rclone-Konten für OneDrive/Google Drive/Dropbox und iCloud mit 2FA; Nextcloud Browser-Login V2 und HTTPS-WebDAV; externe Kontoanmeldungen noch nicht praktisch geprüft, kein S3 |
| SMB | Betriebssystemfreigaben und Systemanmeldung; keine separate SMB-Anmeldung durch den Tresor |
| Editor | Eigenes Fenster mit Dateitabs, Schriftwahl, Encoding, Regex, Faltung, Vergleich, Dateiüberwachung und begrenzter lokaler Dateisuche; Parserabdeckung je Sprache unterschiedlich, keine Makros und keine vollständige IDE |
| Rechte | SFTP, serverabhängig; keine vollständige Windows-ACL-Verwaltung |
| Arbeitsbereichssync | Verschlüsseltes Masterkey-/Speicherpaar mit Verbindungen und Zugängen, laufende Überwachung und Konfliktschutz; keine atomaren Transaktionen zwischen Rechnern oder automatische Konfliktzusammenführung |
| Updates | Installer, Release/Beta und versionierte Vollpakete; aktuelle Binärdateien unsigniert |

Die automatischen Prüfungen verwenden isolierte Profile und synthetische Daten. Sie prüfen echte lokale Dateioperationen, Verschlüsselung, Editor-Konflikte, UI-Handler und Remoteprotokoll-/Fensterintegration. Sie greifen nicht auf persönliche Passwörter oder unbekannte Produktivserver zu.

Für ein konkretes Problem [Fehlerbehebung](Fehlerbehebung) lesen und einen bereinigten Fehlerbericht erstellen. Ein erfolgreicher Build, ein GitHub-Release und ein beobachteter Betrieb mit einem bestimmten Server sind unterschiedliche Nachweise.
