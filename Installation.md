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

Ab Beta 11 stehen eigene Pakete für **Apple Silicon (osx-arm64)** und **Intel (osx-x64)** ab macOS 14 bereit. Beide enthalten ihre Laufzeiten und die native RDP-Komponente. Im Release die passende `.pkg`-Datei installieren oder die Mac-ZIP entpacken und die vollständige `.app` in **Programme** ablegen. Die Unterordner des App-Pakets gehören zusammen.

Die Beta-App ist lokal ad hoc signiert, aber noch nicht mit einem Developer-ID-Zertifikat signiert oder von Apple notarisiert. Gatekeeper kann daher eine zusätzliche Freigabe verlangen. Nur die offiziellen Downloads und deren Prüfsummen verwenden. Eine Apple-Notarisierung wird mit einer späteren Veröffentlichung ergänzt.

### Das passende Paket und die Apple-Warnung

**Apple-Chip (M1 und neuer): arm64. Intel-Prozessor: x64.** Die Intel-Ausgabe auf einem Apple-Silicon-Mac benötigt Rosetta; für diese Macs die native arm64-Ausgabe verwenden.

Bei der aktuellen Beta kann Apple die Herkunft und Notarisierung noch nicht bestätigen. Für eine bewusste Freigabe des offiziellen Downloads: Das passende Paket einmal starten und die Meldung schließen. Anschließend **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen** wählen und den Installationsstart bestätigen. Falls die installierte App ebenfalls blockiert wird, die Freigabe für ServerDesk wiederholen. [Apples Anleitung zur einzelnen Ausnahme](https://support.apple.com/de-de/102445).

Eine Installation ohne diese zusätzliche Freigabe erfordert eine Developer-ID-Signatur und Apple-Notarisierung; beides ist in dieser Beta noch nicht enthalten.

Die lokale Konfiguration liegt unter `~/Library/Application Support/Zumbyte/ServerDesk`. Optionale Gerätefreigaben liegen im macOS-Schlüsselbund; der Schlüsselbund muss für das angemeldete Benutzerkonto verfügbar sein. Ohne Gerätefreigabe lässt sich der Arbeitsbereich weiterhin per Masterpasswort öffnen. Beim Gerätewechsel das verschlüsselte Masterkey-/Speicherpaar importieren. Alte, ausschließlich mit Windows-DPAPI geschützte Zugänge zuerst unter Windows in einen verschlüsselten Arbeitsbereich migrieren.

Autostart wird unter **Einstellungen → Start & Sitzungen** aktiviert, nachdem die App in Programme liegt. Der eigenständige Editor steht als eingebettete **ServerDesk Editor.app** unter „Öffnen mit“ und über Finder-Dienste zur Verfügung. Finder-Dienste lassen sich bei Bedarf in den macOS-Tastatureinstellungen unter Kurzbefehle → Dienste aktivieren.

Weiter: [Explorer](Explorer) · [Zugangstresor](Zugangstresor) · [Updates](Updates-und-Rollback)
