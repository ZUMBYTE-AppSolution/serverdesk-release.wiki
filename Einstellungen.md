# Einstellungen und Autostart

## Sicherheit & Auto-Lock

Auto-Lock mit zweimal eingegebener sechsstelliger PIN aktivieren und die Inaktivitätszeit wählen: 1, 5, 10, 15, 20, 30 oder 60 Minuten. Alle App-Fenster werden gesperrt und Verbindungen getrennt. Die korrekte PIN entsperrt automatisch und stellt zuvor aktive Sitzungen wieder her. Bei aktiviertem Auto-Lock erfordert jeder App-Neustart das Masterpasswort, auch bei gespeicherter Gerätefreigabe. Sensible Änderungen benötigen eine zehn Minuten gültige manuelle Masterpasswort-Freigabe. Vollständige Beschreibung: [Auto-Lock](Auto-Lock).

## Sprache, Region und Uhr

Zwischen Deutsch und English sofort umschalten. Das Gebietsschema ist unabhängig wählbar, etwa Deutschland, Österreich, Schweiz, Großbritannien oder USA. Systemstandard übernimmt die Region des Betriebssystems. Oben rechts erscheint die größere Uhrzeit mit Datum darunter; Datums-/Zahlenformat folgen der gewählten Region. Benutzerdefinierte Namen und Dateiinhalte werden nicht übersetzt.

## Fenster und Sitzungen

Hauptfenster, zusätzliche App-Fenster, Codeeditor, abgekoppelte Verbindungstabs und untere Werkzeugfenster merken Größe, Position und maximierten Zustand. Nach einem Monitorwechsel werden nicht mehr erreichbare Fenster auf einen vorhandenen Bildschirm verschoben.

Beim regulären Beenden mit aktiven Verbindungen fragt die App nach deren Wiederherstellung beim nächsten Start. **Nicht mehr fragen** speichert sowohl Ja als auch Nein. Unter **Fenster & Sitzungen → Beim Beenden** später ändern. Die App speichert Profil- und Tabkennungen sowie Zielprüfsummen. Die Wiederverbindung beginnt nach der erforderlichen Tresorentsperrung; Remoteprogramme und laufende Transfers werden nicht fortgesetzt. Zusätzliche Fenster können eigene Entsperrungen erfordern.

## Darstellung

Dark und Light Mode lassen sich über das Symbol oben rechts oder die Einstellungen wechseln. Die kompakte Oberfläche verwendet die native Schriftfamilie Segoe UI beziehungsweise verfügbare Fallbacks. Favoritenfarben werden separat per Kontextmenü gesetzt. Spaltenkonfiguration und Sortierung werden über die Dateiansicht verwaltet.

**Versteckte Dateien anzeigen** betrifft die lokalen Verzeichnislisten. Die Suche im Dateibereich filtert weiterhin das aktuell geöffnete Verzeichnis.

Editor und Terminal haben unabhängige Schriftgrößen von 8 bis 36. Die jeweilige Werkzeugleiste mit Zahlen-Dropdown und Strg+Mausrad ändern sie auch direkt in der Ansicht. Die Terminal-Einstellung gilt für lokale und SSH-Sitzungen, ohne laufende Prozesse neu zu starten.

## Startverhalten

**ServerDesk bei der Windows-Anmeldung starten** registriert die aktuelle ausführbare Anwendung für den Benutzer. Es ist standardmäßig aus. Bei einer portablen Ausgabe den Ordner anschließend nicht verschieben, ohne die Registrierung neu zu setzen. Ein neu installiertes Paket sollte die Registrierung mit seinem aktuellen Pfad verwenden.

Jedes Verbindungsprofil besitzt eine eigene Option **beim App-Start automatisch öffnen**. Die Liste in den Einstellungen erlaubt dieselbe Auswahl zentral. Auch diese Option ist standardmäßig aus. Sie öffnet die zugehörigen Tabs und versucht die Verbindung. Erst nach der Masterpasswort-Abfrage des Arbeitsbereichs werden Verbindungen geöffnet. Fehlende Schlüssel oder ein nicht erreichbarer Server können die Anmeldung verhindern.

Die Option **Passwort auf diesem Gerät speichern** hinterlegt unter Windows eine geschützte Gerätefreigabe für diesen Arbeitsbereich. Ohne diese Option ist auch beim Autostart das Masterpasswort erforderlich. Das eigentliche Passwort wird nicht gespeichert.

## Arbeitsbereiche

Die Einstellungen zeigen vorhandene Arbeitsbereiche und deren Tabs. Öffnen, umbenennen oder einen neuen Arbeitsbereich erstellen. Ein Arbeitsbereich speichert Fensterzustände und Pfade, keine Kopie der darin bearbeiteten Dateien. Änderungen an Dateien bleiben auch nach dem Wechsel bestehen.

## Editor und Updates

Programmpfad für einen externen Editor, externe Standardöffnung und automatischen Rückupload separat wählen. Für Details zu Konflikten siehe [Editor](Editor). **Updates & Rollback** öffnet die Kanal- und Versionsverwaltung. Keine Änderung dieser Optionen führt ohne Bestätigung eine Updateinstallation aus.

## Datenordner

**Datenordner öffnen** zeigt `%LOCALAPPDATA%\Zumbyte\ServerDesk`. Vor manuellen Änderungen die App beenden und eine Sicherung anlegen. Ein externes Masterkey-/Speicherpaar liegt gegebenenfalls außerhalb dieses Ordners. Mehr dazu unter [Daten und Sicherheit](Daten-und-Sicherheit).
