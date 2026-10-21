# Zugangstresor, Masterkey und Synchronisierung

**Ab Beta 7:** [Auto-Lock und App-PIN](Auto-Lock) ergänzen den Tresor. Aktives Auto-Lock erzwingt die Masterpasswort-Abfrage beim App-Neustart auch bei gespeicherter Gerätefreigabe. Das Anzeigen von Passwörtern und sensible Änderungen benötigen eine manuelle Freigabe, die nach zehn Minuten abläuft.

Jeder Arbeitsbereich besitzt eigene Verbindungen, Zugangsdaten, einen unabhängigen zufälligen Masterkey und ein eigenes Masterpasswort. Zugangsdaten können innerhalb dieses Arbeitsbereichs mehreren Profilen zugeordnet werden. Das Starten der App und jeder Wechsel des Arbeitsbereichs erfordern dessen Passwort, sofern keine Gerätefreigabe gespeichert wurde.

## Einrichten und Migrieren

Beim ersten Start ab Beta 6 wird für jeden vorhandenen Arbeitsbereich ein Masterpasswort mit mindestens 12 Zeichen verlangt. Name, Tabzustände und Profilkennungen bleiben erhalten. Die zuvor globalen Verbindungen und Zugänge werden zur Bestandserhaltung in jeden vorhandenen Arbeitsbereich kopiert. Anschließend sind Änderungen unabhängig.

Bei einem bisherigen portablen `.zvault` zuerst das alte Passwort eingeben. Verfügbare private SSH-Schlüssel werden in den neuen Speicher eingebettet. Die ursprünglichen Schlüsseldateien bleiben unverändert. Eine unterbrochene Einrichtung lässt sich mit den bereits festgelegten Passwörtern fortsetzen. Ohne vollständige Einrichtung startet keine Verbindung.

## Zwei Dateien pro Arbeitsbereich

| Datei | Inhalt |
| --- | --- |
| `Masterkey.zmasterkey` | Mit Masterpasswort verschlüsselter, zufälliger 256-Bit-Datenschlüssel |
| `Workspace.zstorage` | Mit diesem Schlüssel verschlüsselte Verbindungen, Zugangsdaten und private SSH-Schlüsselinhalte |

Bei der Einrichtung einen lokalen Ordner, externen Datenträger oder synchronisierten Cloudordner auswählen. Ohne Auswahl liegt das Paar unter `%LOCALAPPDATA%\Zumbyte\ServerDesk\workspaces\<Kennung>`. Beide Dateien zusammen sichern; ohne Passwort und passendes Dateipaar gibt es keine Wiederherstellung durch Zumbyte.

**Exportieren / Speicherort** kopiert das verschlüsselte Paar in einen neuen Unterordner. Die Option **Diesen Speicherort künftig … verwenden** bindet den Arbeitsbereich an die exportierten Dateien. Ursprüngliche Dateien bleiben bestehen. Bestehende Zieldateien werden nicht überschrieben.

**Importieren** fragt Masterkey, passende Speicherdatei und Passwort ab. Die Dateien bleiben an ihrem ausgewählten Ort. Ein bereits bekannter Masterkey wird dem vorhandenen Arbeitsbereich zugeordnet; die Kennungen der Verbindungen und Zugänge bleiben gleich. Lokale Tabs und Fensterpositionen werden nicht über das Speicherpaar synchronisiert.

## Passwort auf diesem Gerät speichern

Standardmäßig ausgeschaltet. Unter Windows speichert diese Option eine mit DPAPI für das aktuelle Benutzerkonto geschützte Gerätefreigabe. Das eigentliche Passwort wird nicht gespeichert. Die Freigabe liegt nur lokal in `device-unlock.json`, ist an Masterkey-Datei und Speicherort gebunden und darf nicht zwischen Rechnern kopiert werden. Andere Personen mit Zugriff auf dasselbe entsperrte Windows-Konto können diesen Arbeitsbereich dann ebenfalls automatisch öffnen.

Im Zugangstresor die Option deaktivieren, um die Freigabe zu entfernen. **Sperren** trennt die Sitzungen dieses Arbeitsbereichs und entfernt entschlüsselte Zugangsdaten aus der aktiven Verwaltung. Offene Bearbeitungen zuvor sichern; bei einer von außen erzwungenen Sperre bleiben ungespeicherte Editorpuffer bis zum erneuten Entsperren erhalten. Eine macOS-Gerätefreigabe ist noch nicht integriert.

## Gemeinsam zwischen Systemen arbeiten

1. Das Dateipaar in einem Cloud-Sync-Ordner ablegen und diesen Speicherort verwenden.
2. Synchronisierung beider Dateien auf dem anderen System abwarten.
3. Dort **Importieren** wählen und das Paar mit demselben Masterpasswort öffnen.
4. Änderungen an Verbindungen und Zugangsdaten werden im gemeinsamen Speicher gespeichert.

Die aktive Datei wird laufend überwacht: Dateiwächter mit regelmäßiger Prüfung, auch bei verpassten Ereignissen. Änderungen werden authentifiziert. Im Leerlauf lädt die App neue Daten; bei offenen Dialogen, Bearbeitungen oder Transfers erscheint **Aktuellen Stand laden**. Geänderte Anmeldedaten trennen betroffene Sitzungen. Ein geänderter Masterkey sperrt den Arbeitsbereich und hebt die bisherige Gerätefreigabe auf.

Vor jedem Speichern werden die eingelesenen Dateihashes verglichen. Veraltete Schreibversuche werden blockiert. Gleichzeitige Änderungen benötigen eine ausdrückliche Entscheidung; eine automatische Zusammenführung gibt es nicht. Cloudanbieter können verzögert synchronisieren oder eigene Konfliktkopien erzeugen. Die App ist keine verteilte Datenbank und garantiert keine atomaren Schreibvorgänge zwischen mehreren Rechnern. Bei Konflikten zuerst alle Fassungen sichern und die gewünschte Datei auswählen.

`.bak` und `.history/*.zstorage` enthalten verschlüsselte Sicherungen. Die Migration legt eine zusätzliche verschlüsselte `.zbackup` mit der bisherigen lokalen Konfiguration an, geschützt durch den Masterkey des damals aktiven Arbeitsbereichs. Ursprüngliche externe Backups bleiben bestehen.

## Private SSH-Schlüssel

Im Zugang **Durchsuchen…** wählen. OpenSSH-/PEM-Dateien oder Dateien ohne Endung wie `id_ed25519` lassen sich auswählen. Der Inhalt wird gemeinsam verschlüsselt gespeichert und bleibt ohne ursprüngliche Datei verwendbar. Bei der Migration fehlende Dateien können nachträglich neu zugeordnet werden. Maximale Schlüsseldateigröße: 4 MB.

Weiter: [Arbeitsbereiche](Arbeitsbereiche-und-Tabs) · [Cloudspeicher](Cloud-und-Netzwerk) · [Daten und Sicherheit](Daten-und-Sicherheit)
