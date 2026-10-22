# Auto-Lock, QuickLock und Sicherheitsfreigabe

## Sperrmethode einrichten

Unter **Einstellungen → Sicherheit & Auto-Lock** zwischen **vierstelliger PIN**, **sechsstelliger PIN** und **Masterpasswort** wählen. Eine neue PIN zweimal identisch eingeben. PIN-Prüfdaten und Sicherheitsrichtlinie liegen verschlüsselt im Arbeitsbereich; die PIN wird nicht im Klartext gespeichert. Änderungen benötigen die manuelle Masterpasswort-Freigabe.

Für Auto-Lock **1, 5, 10, 15, 20, 30 oder 60 Minuten** Inaktivität wählen. Mit **Verbindungen bestehen lassen** entscheidest du, ob die Sitzungen bei der Sperre erhalten bleiben oder getrennt werden.

## Sperren und entsperren

Nach Ablauf der Zeit sperren sich alle Fenster derselben laufenden App, einschließlich abgekoppelter Ansichten. Die Oberfläche wird weichgezeichnet und zeigt den Auto-Lock-Hinweis. Ungespeicherte Editorinhalte bleiben im laufenden Prozess erhalten. Manuell sperren über das **Schloss** oder **Strg+Alt+L**, am Mac **Cmd+Alt+L**.

Eine korrekte PIN entsperrt unmittelbar nach der vierten beziehungsweise sechsten Ziffer, ohne Bestätigungsbutton. Bei **Masterpasswort** die Eingabe ausdrücklich über **Freischalten** bestätigen. Falsche Eingaben führen zu zunehmenden Wartezeiten.

Wurden Sitzungen beim Sperren getrennt, werden die zuvor aktiven unveränderten Verbindungen nach erfolgreichem Entsperren wiederhergestellt. Erreichbare Server und gültige Anmeldedaten bleiben Voraussetzung. Geänderte Verbindungsziele müssen manuell geöffnet werden; zusätzliche Autostartprofile werden dabei nicht geöffnet. Bestehen gelassene Sitzungen bleiben im Hintergrund aktiv.

Zusätzliche Fenster derselben laufenden App entsperren mit, auch wenn dort ein anderer Arbeitsbereich geöffnet ist. Die Sperrmethode des auslösenden Arbeitsbereichs schützt diese gemeinsame Sperre. Seine Freigabe ersetzt nicht die eigenen Sicherheitsdaten anderer Arbeitsbereiche. **Mit Masterpasswort entsperren** bleibt auf dem Sperrbildschirm verfügbar.

## Neustart und Gerätefreigabe

Bei aktivem Auto-Lock verlangt ein neuer App-Start das Masterpasswort, auch bei gespeicherter Gerätefreigabe. Nach einer manuellen QuickLock-Sperre wird die erforderliche Masterpasswort-Abfrage ebenfalls im geschützten Zustand festgehalten. Eine PIN ersetzt beim App-Neustart das Masterpasswort nicht.

Die erweiterten Sperroptionen verwenden ein authentifiziertes Speicherformat, das ältere Ausgaben nicht öffnen können. **Alle Geräte mit demselben Arbeitsbereich müssen Beta 21 oder neuer verwenden.** Ein Rollback setzt die Tresordateien nicht auf einen älteren Stand zurück.

## Zehn Minuten für sensible Aktionen

Masterkey-/Speicherexport und Import, Gerätefreigaben, Verbindungs- und Zugangsdatenänderungen, Löschen, Hostschlüssel speichern und das Anzeigen gespeicherter Passwörter erfordern die manuelle Eingabe des Masterpassworts. Eine erfolgreiche Freigabe gilt zehn Minuten für den geöffneten Arbeitsbereich; Aktivität verlängert sie nicht. Danach fragt die nächste sensible Aktion erneut. PIN-Entsperren erteilt diese Freigabe nicht. Sperren und Arbeitsbereichswechsel heben sie auf.

## Grenzen

Die Sperre schützt die laufende App-Oberfläche. Sie sperrt weder das Betriebssystem noch andere Programme. Heruntergeladene Dateien, Editorcache und Betriebssystem-Zwischenablage gehören nicht zum verschlüsselten Tresor. Bestehen gelassene Verbindungen können weiterhin Daten empfangen. Details: [Daten und Sicherheit](Daten-und-Sicherheit).

Weiter: [Zugangstresor](Zugangstresor) · [Einstellungen](Einstellungen) · [Arbeitsbereiche und Tabs](Arbeitsbereiche-und-Tabs)
