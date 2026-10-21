# Fehlerbehebung

## Kopieren oder Einfügen tut nichts

In die Dateiliste klicken und mindestens ein Element markieren. In einer Adress- oder Suchzeile bearbeiten `Strg+C/X/V` den Text. Nach dem Kopieren den Zielbereich aktivieren. Das Kontextmenü bietet dieselben Dateiaktionen. Bei Remote-Dateien kann zunächst ein Download nötig sein. Die Aktivitätsanzeige und etwaige Fehlerdialoge prüfen.

Nach dem Ausschneiden einer Serverdatei innerhalb derselben App einfügen. Für einen externen Dateimanager **Kopieren** benutzen. Die Beta verspricht keine vollständige externe Verschiebe-Transaktion für jeden fremden Dateimanager.

## Pfad lässt sich nicht eingeben

`Alt+D`, `Strg+L`, `F4` oder Doppelklick auf die Breadcrumb-Leiste öffnet die Eingabe. Enter navigiert, Escape beendet sie. Lokale Verzeichnisse müssen existieren. Bei einem entfernten Profil einen Serverpfad statt eines Windows-Pfads verwenden.

## Profil gespeichert, Verbindung noch nicht geöffnet

Ein gespeichertes Profil startet nicht von selbst. **Verbinden** oder **Dateien/Sitzung öffnen** wählen. Den jeweiligen Arbeitsbereich zuerst mit seinem Masterpasswort entsperren. Autostart von App und Verbindungen sind getrennte Einstellungen.

## SSH-Schlüssel hat sich geändert

Nicht ungeprüft vertrauen. Fingerabdruck unabhängig mit dem Administrator vergleichen. Ein Neuaufsetzen des Servers und eine Umleitung des Verkehrs können beide einen anderen Schlüssel ergeben; die App kann diese Ursachen nicht selbst unterscheiden.

## RDP-Fenster bleibt leer oder Helfer fehlt

Die portable ZIP einschließlich `rdp` vollständig entpacken. Windows und das Microsoft-RDP-Steuerelement müssen verfügbar sein. Serveradresse, Port, Benutzer/Domäne sowie Serverrichtlinien prüfen. Zertifikats- oder Anmeldefenster können separat erscheinen. Die Beta enthält keine macOS-RDP-Implementierung.

## VNC-Anmeldung oder Darstellung schlägt fehl

Host und Port sowie das Authentifizierungsverfahren des Servers prüfen. Nicht jede herstellerspezifische VNC-Erweiterung ist unterstützt. Eine abgelehnte Verbindung durch Netzwerk oder Server lässt sich nicht durch erneutes Andocken reparieren; dafür **Trennen/Verbinden** verwenden.

## Tresor meldet externe Änderung

Auf beiden Geräten die Synchronisierung abschließen lassen, dann **Aktuellen Stand laden** wählen oder das Dateipaar erneut entsperren. Bei geändertem Masterkey ist das Passwort erneut erforderlich. Eine aktuelle Fassung und eine Cloud-Konfliktkopie zunächst getrennt sichern. Die App führt diese nicht automatisch zusammen. Ein vergessenes Masterpasswort kann der Entwickler nicht zurücksetzen.

## Upload bleibt ausstehend

Nicht nur auf „lokal gespeichert“ achten. Ein anderer Prozess kann die Serverdatei verändert haben, Rechte können fehlen oder ein Umbenennen kann scheitern. Beide Stände vergleichen. Lokaler Cache und vorhandene `.zumbyte-backup-…`-Dateien dienen der Wiederherstellung; sie sind kein Beleg für eine vollständig abgeschlossene Übertragung.

## Kein Update gefunden

Den Kanal prüfen. Release kann zunächst leer sein, während Beta bereits veröffentlicht ist. Ein Git-Commit ist kein Updatepaket. Bei GitHub-Anfragelimit bis zum angezeigten Zeitpunkt warten. Integrierte Installation benötigt die installierte Ausgabe.

## Fehler melden

Unter [GitHub Issues](https://github.com/ZUMBYTE-AppSolution/serverdesk-release/issues) Version, Windows-Version, betroffene Funktion, Schritte und bereinigte Fehlermeldung nennen. Passwörter, Masterpasswörter, private Schlüssel, interne Hosts und vertrauliche Dateiinhalte aus Screenshots und Protokollen entfernen.

## Download nicht am gewünschten Ort

Ab Beta 9 schreiben Downloads direkt in den gewählten Zielordner. In der Transferliste zeigt der Tooltip den vollständigen Zielpfad; bei lokalen Transfers im Kontextmenü **Zielordner öffnen** wählen. Beim Ablegen im Windows-Explorer bestimmt dessen Zielordner den Speicherort.

Ältere Versionen haben ausgehende Remote-Dateien vor dem Ablegen unter `%TEMP%\ZumbyteExplorer-Downloads` bereitgestellt. Falls ein solcher Drop abgebrochen wurde, kann die bereits geladene Kopie dort liegen. Prüfe Namen und Vollständigkeit, bevor du sie an den gewünschten Ort verschiebst. ServerDesk entfernt diese vorhandenen Dateien nicht automatisch.
