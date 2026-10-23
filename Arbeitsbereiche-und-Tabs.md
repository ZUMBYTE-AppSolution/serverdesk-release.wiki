# Tabs, Fenster und Arbeitsbereiche

## Erster Start und bestehende Sync-Daten

Ab Beta 22 wird vor dem Anlegen eines Arbeitsbereichs zwischen **Neuen Arbeitsbereich und Speicherort wählen**, **Vorhandenen Masterkey und Speicher importieren** und **Sync-Import von SMB / NFS / Netzlaufwerk** gewählt. Zum Übernehmen eines vorhandenen Stands immer dessen zwei Dateien importieren; die Einrichtung erzeugt zuvor keinen leeren Arbeitsbereich im gemeinsamen Speicher.

Beim Start zeigt die App Quelle und Fortschritt der Prüfung. Die Hauptansicht wird erst nach erfolgreichem Einlesen freigegeben. Bei einem Ausfall bleibt ServerDesk geöffnet und bietet erneutes Prüfen, Verbinden der Freigabe und Neuzuordnen der vorhandenen Dateien an. Bis dahin bleiben Schreibzugriffe auf den gemeinsamen Speicher gesperrt. Siehe [NAS & Netzlaufwerk](Workspace-auf-NAS-und-Netzlaufwerk).

## Weitere vollständige App-Fenster

Das Fenstersymbol oben rechts öffnet **Neues Fenster**. Dort lassen sich eigene Tabs und andere Verbindungen öffnen. Das zusätzliche Fenster verwendet zunächst denselben verschlüsselten Arbeitsbereichsspeicher, besitzt aber unabhängige Tab- und Ansichtsmodelle. Änderungen an gemeinsamen Verbindungen werden wie andere Speicheränderungen überwacht. Auto-Lock sperrt alle Fenster derselben App. Ein Update prüft offene Bearbeitungen und beendet alle zugehörigen Fenster.

Dateien lassen sich auch fensterübergreifend per Drag-and-drop oder Strg+C/X/V übertragen. Für Verbindungen anderer Arbeitsbereiche zuerst dort entsperren; deren Zugangsdaten bleiben getrennt. Beim fensterübergreifenden Ausschneiden wird die Quelle erst nach erfolgreicher Übertragung und Inhaltsprüfung entfernt.

Ein Arbeitsbereich bündelt Dateipfade, Tabs, deren Position links/rechts und abgekoppelte Fenster. Er eignet sich etwa für ein Kundenprojekt, Entwicklung oder Serverwartung. Oben wird der aktuelle Arbeitsbereich ausgewählt. Neue Arbeitsbereiche entstehen über **Neuen Arbeitsbereich erstellen** am Ende des Arbeitsbereich-Dropdowns, `Strg+N` beziehungsweise `⌘N` auf dem Mac oder die Einstellungen. Umbenennen erfolgt unter Einstellungen.

## Arbeitsbereiche löschen

Unter **Einstellungen → Arbeitsbereiche** entfernt das Papierkorbsymbol den jeweiligen Arbeitsbereich aus dieser App. Das gilt auch für den ursprünglichen Standard-Arbeitsbereich und den letzten verbleibenden Arbeitsbereich. Für einen anderen Arbeitsbereich zuerst mit dessen Masterpasswort entsperren; das Löschen verwendet die zehnminütige Sicherheitsfreigabe dieses Arbeitsbereichs und verlangt eine eigene Bestätigung.

Die App beendet dessen Verbindungen und abgekoppelte Fenster in allen geöffneten App-Fenstern und entfernt gespeicherte Gerätefreigaben. Laufende Dateiaktionen müssen zuerst abgeschlossen werden. Ungespeicherte Editoränderungen lassen sich speichern, bewusst verwerfen oder durch Abbrechen erhalten. Andere Arbeitsbereiche und deren Sitzungen bleiben bestehen.

**Masterkey und verschlüsselte Speicherdatei bleiben am bisherigen Speicherort erhalten.** Das Entfernen aus dieser App löscht keine synchronisierten Dateien auf anderen Geräten. Das erhaltene Dateipaar kann mit dem Masterpasswort erneut importiert werden. Lokale Dateien und Serverdateien werden ebenfalls nicht gelöscht.

Nach dem Löschen des letzten Arbeitsbereichs zeigt ServerDesk die Startansicht **Keine Arbeitsbereiche vorhanden** mit Erstellen und Importieren. Auch beim nächsten Start wird kein Standard-Arbeitsbereich automatisch neu angelegt.

## Tabs lösen und andocken

Explorer-, Editor-, SSH-, RDP- und VNC-Tabs verwenden dasselbe Fenstermodell. Den Tabkopf gedrückt halten und aus dem Tab-Bereich ziehen, um ein zusätzliches Desktopfenster zu öffnen. Alternativ im Tab-Kontextmenü **In eigenem Fenster öffnen** wählen. In jedem Tab bleibt nur der Schließen-Button; den Hinweis zum Ziehen findest du unten in der Statusleiste.

Im Zusatzfenster den Tabkopf auf einen Bereich des Hauptfensters ziehen. Dabei kann der Tab auch die Seite wechseln. **Zurück in die App** dockt ihn ohne Ziehen an. Das Schließen des Zusatzfensters gibt den Tab ebenfalls an das Hauptfenster zurück. Es beendet den enthaltenen Tab nicht.

Ein Zusatzfenster enthält aktuell einen Tab. Der Tab und seine vorhandene Ansicht werden beim Andocken weiterverwendet. Ungespeicherter Editorinhalt und laufende Remotesitzungen bleiben erhalten. Ein App-Neustart beendet hingegen aktive Netzwerkverbindungen; das Speichern eines Arbeitsbereichs speichert keine laufende Betriebssystemsitzung.

## Fenster bedienen

Die freie Titelleiste des Hauptfensters kann überall zum Verschieben gegriffen werden. Die drei Fensterbuttons minimieren, maximieren/wiederherstellen und schließen. Ein Doppelklick auf eine freie Stelle maximiert bzw. stellt wieder her. Buttons bleiben separat bedienbar.

Beim Wiederherstellen abgekoppelter Fenster werden Position und Größe verwendet. Liegt ein Fenster nach einem Monitorwechsel außerhalb aller erreichbaren Bildschirme, wird es in einen sichtbaren Bereich gesetzt.

## Wechsel und Start

Jeder Arbeitsbereich besitzt einen eigenen Masterkey, verschlüsselten Speicher und eigene Verbindungen. Beim Start und jedem Wechsel wird das Masterpasswort abgefragt, sofern die optionale Gerätefreigabe nicht gespeichert wurde. Falsches Passwort oder Abbrechen belässt den bisherigen Arbeitsbereich. Der Wechsel erhält die jeweiligen Tabzustände und beendet dessen laufende Sitzungen. Offene Bearbeitungen zuerst sichern; laufende Dateiaktionen abschließen. Automatische Verbindungen sind pro Profil optional und standardmäßig aus. Ein gespeichertes Profil allein löst keine Verbindung aus. Automatische Verbindungen beginnen erst nach dem Entsperren des gewünschten Arbeitsbereichs. Änderungen an Servern und lokalen Dateien wirken unabhängig vom gerade sichtbaren Arbeitsbereich.

Masterkey, Import und Synchronisierung: [Zugangstresor](Zugangstresor). Für gemeinsam verwendete SMB-/NAS-Ordner: [Workspace auf NAS / Netzlaufwerk](Workspace-auf-NAS-und-Netzlaufwerk).

Weiter: [Editor](Editor) · [Remote Desktop](Remote-Desktop) · [Einstellungen](Einstellungen)
