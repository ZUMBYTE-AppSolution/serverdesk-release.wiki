# Installation und erster Start

## Windows

Die aktuelle Ausgabe richtet sich an Windows 10/11, x64. App und RDP-Host enthalten ihre benötigten .NET-Laufzeiten. Für den Anwender sind weder Visual Studio noch das .NET SDK nötig. Das RDP-Steuerelement muss in Windows vorhanden sein; fehlt es, zeigt der Verbindungstab den Fehler an.

1. Die gewünschte Beta aus den [GitHub Releases](https://github.com/ZUMBYTE-AppSolution/serverdesk-release/releases) herunterladen.
2. Für integrierte Updates die `Setup.exe` verwenden.
3. Für eine portable Nutzung die `Portable.zip` vollständig entpacken und `Zumbyte - ServerDesk.exe` im Hauptordner starten. Die Unterordner `current` und `current/rdp` gehören zum Paket.
4. Nach dem ersten Start erscheint das Changelog. Anschließend die beiden Dateibereiche auf die gewünschten Ordner einstellen.

Die Pakete sind derzeit unsigniert. `SHA256SUMS.txt` enthält die Prüfsummen der Release-Dateien. Unter PowerShell lässt sich eine Datei mit `Get-FileHash -Algorithm SHA256 <Datei>` prüfen. Ein Hash aus derselben Downloadquelle ersetzt keine Herausgebersignatur.

## Konfiguration und Migration

ServerDesk speichert seine Konfiguration unter `%LOCALAPPDATA%\Zumbyte\ServerDesk`. Beim ersten Start wird eine vorhandene `%LOCALAPPDATA%\Zumbyte\Explorer\workspaces.json` übernommen, sofern noch keine ServerDesk-Konfiguration existiert. Das Original bleibt erhalten. Beim ersten Start ab Beta 6 richtet die App einmalig für jeden Arbeitsbereich einen eigenen Masterkey ein. Bestehende lokale und portable Zugänge werden nach Passwortvergabe übernommen; die vorherige Konfiguration wird verschlüsselt gesichert.

Die portable Ausgabe verwendet ebenfalls das Benutzerprofil; „portabel“ beschreibt hier die ausführbare Anwendung. Für Gerätewechsel das verschlüsselte Masterkey-/Speicherpaar im Zugangstresor exportieren und auf dem Zielsystem mit seinem Passwort importieren. Die optionale Gerätefreigabe bleibt lokal.

## macOS

Die gemeinsame Codebasis und das portable Tresorformat sind für mehrere Betriebssysteme ausgelegt. Ein geprüftes, signiertes oder notarisiertes macOS-Paket und eine macOS-RDP-Implementierung gehören noch nicht zu dieser Beta. Eine Windows-EXE lässt sich auf macOS nicht direkt starten.

Weiter: [Explorer](Explorer) · [Zugangstresor](Zugangstresor) · [Updates](Updates-und-Rollback)
