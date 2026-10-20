# Terminal, Transfers und Aktivität

Unter den zwei Dateibereichen befinden sich **Transfers**, **Terminal** und **Aktivität**. Die Trennlinie oberhalb des Bereichs lässt sich ziehen, um seine Höhe anzupassen. Die zuletzt gewählte Registerkarte und Höhe werden gespeichert.

## Vergrößern und herauslösen

Den sichtbaren Griff oberhalb ziehen, um die Höhe des unteren Bereichs zu ändern. Über das Fenstersymbol den gesamten Bereich oder über das Kontextmenü eines Tabs nur Transfers, Terminal oder Aktivität herauslösen. Die Tabs lassen sich auch herausziehen. Im Werkzeugfenster über **Zurück in die App** oder durch Ziehen wieder andocken. Auch das Schließen eines Werkzeugfensters dockt es zurück.

Die vorhandene Terminalinstanz und laufende Transfers bleiben beim Abkoppeln erhalten. Höhe, abgekoppelte Bereiche sowie Position/Größe und maximierter Zustand ihrer Fenster werden gespeichert und nach dem Entsperren wiederhergestellt. Aktivitätszeilen haben die Höhe ihres Textes mit je 0,5 Pixel Abstand oben und unten.

## Transfers

**Server zu Server:** Eine Datei im Quell-SFTP-/FTP-/FTPS-/WebDAV-Tab kopieren und im Zieltab einfügen oder zwischen den Bereichen ziehen. Dies funktioniert auch zwischen vollständigen App-Fenstern. Die Übertragung läuft über einen lokalen Zwischenspeicher. Ausschneiden lädt zunächst hoch, prüft die unveränderte Quelle und entfernt sie erst nach erfolgreichem Abschluss. Fehler lassen die Quelle bestehen. Lokale Dateien verwenden denselben Ablauf zum Hochladen; Serverdateien lassen sich auf den Desktop herunterladen. Vorhandene Ziele werden nicht ungefragt überschrieben.

Die Tabelle zeigt echte Dateioperationen: Dateiname, Quelle und Ziel, übertragene Bytes, Gesamtgröße soweit bekannt, Prozentwert, Durchschnittsgeschwindigkeit und Ergebnis. Vollständige Pfade und Fehlermeldungen sind als Tooltip verfügbar. Lokale Kopien und Verschiebeaktionen sowie SFTP-/FTP-/FTPS-/WebDAV-Downloads und -Uploads werden erfasst. Dazu gehören auch Dateien, die für den Editor heruntergeladen oder nach dem Speichern zurückgeladen werden.

Bei unbekannter Größe erscheint zunächst ein unbestimmter Fortschritt. Ein schnelles serverseitiges Umbenennen oder Verschieben benötigt keinen fortlaufenden Byte-Transfer. Die Liste zeigt erst nach erfolgreichem Abschluss **Abgeschlossen**; Fehler bleiben sichtbar. Der Papierkorb rechts löscht abgeschlossene Listeneinträge. Er löscht keine übertragenen Dateien. Der Verlauf bleibt für die laufende App-Sitzung bestehen. Pausieren, Fortsetzen und automatisches Wiederaufnehmen sind noch nicht enthalten.

## Lokales Terminal

**Terminal** startet beim ersten Öffnen eine lokale PowerShell über Windows-ConPTY. Eingaben gehen direkt an die laufende Shell. ANSI-Farben, Cursorbewegungen, Pfeiltasten, Tab, Strg+C und Scrollback werden vom Terminal verarbeitet. **Strg+C** kopiert markierten Text; ohne Auswahl sendet es das Unterbrechungszeichen an die Shell. **Strg+V** fügt Text ein. Alternativ stehen Strg+Umschalt+C/V, Kopieren-/Einfügen-Buttons und das Kontextmenü zur Verfügung. Die Terminal-Sitzung bleibt beim Wechsel zu Einstellungen oder anderen Seiten erhalten. **Beenden** beendet die Shell; **Starten** öffnet eine neue.

Die Schriftgröße lässt sich über das Zahlen-Dropdown in der Werkzeugleiste, unter **Einstellungen → Terminal** und mit **Strg+Mausrad** von 8 bis 36 ändern. Sie wird für alle lokalen und SSH-Terminals gespeichert. Laufende Prozesse bleiben erhalten. Auf Systemen mit Command-Taste unterstützen die Terminal-Zwischenablage und die Größenänderung auch diese Taste; die Windows-Ausgabe ist derzeit die geprüfte Plattform.

Befehle laufen mit den Rechten deines Windows-Kontos. Nach dem Schließen der App werden Terminalprozesse beendet. Shells werden beim nächsten App-Start nicht automatisch wieder ausgeführt.

## SSH-Terminal

Ab Beta 8 senden linkes und rechtes Shift im Windows-Konsolenmodus reine Modifier-Ereignisse ohne Text. Die Taste allein darf kein `@` einfügen. Großschreibung und AltGr-Zeichen werden über die zugehörige Zeichentaste verarbeitet. Die Korrektur wurde mit tatsächlichen Tastaturereignissen und PowerShell-Eingabe geprüft.

Ein **SSH-Verbindungsprofil** öffnet einen eigenen Verbindungstab. ServerDesk prüft den SSH-Hostschlüssel und verwendet die zugeordneten Zugangsdaten aus dem Tresor. Die Shell läuft dauerhaft über eine PTY mit `xterm-256color`; Terminalgrößen werden an den Server übertragen. Auch interaktive Eingaben und Steuerzeichen werden weitergereicht. Der Server muss Shell-/PTY-Zugriff erlauben; ein auf SFTP beschränktes Konto reicht dafür nicht aus.

SSH-Tabs lassen sich wie Datei- und Remote-Desktop-Tabs abkoppeln und wieder andocken. Die laufende Sitzung bleibt erhalten. Beim Schließen des Tabs oder der App wird die SSH-Verbindung beendet. Eine separate SFTP-Verbindung desselben Hosts bleibt beim Schließen des SSH-Tabs bestehen. Das Schließen eines Zusatzfensters dockt den Tab wieder an und beendet ihn nicht. Eine getrennte Sitzung startet über **Verbinden** neu; Programme werden dabei nicht automatisch wiederhergestellt. Komplexe Vollbildprogramme können zusätzliche oder abweichende Terminalfunktionen verlangen.

## Aktivität

**Aktivität** zeigt zeitgestempelte App-Meldungen, abgeschlossene Aktionen und Fehler. Die Liste umfasst bis zu 300 Meldungen. Der Papierkorb leert die Anzeige. Geheimnisse aus dem Zugangstresor werden dort nicht ausgegeben. Terminalausgaben gehören zum jeweiligen Terminal und werden nicht als vollständiges Befehlsprotokoll in die Aktivität geschrieben.
