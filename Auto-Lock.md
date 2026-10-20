# Auto-Lock und Sicherheitsfreigabe

## App-PIN einrichten

Unter **Einstellungen → Sicherheit & Auto-Lock** aktivieren. Eine sechsstellige numerische App-PIN zweimal identisch eingeben. Danach **1, 5, 10, 15, 20, 30 oder 60 Minuten** Inaktivität wählen. Zum Ändern oder Ausschalten ist die manuelle Masterpasswort-Freigabe erforderlich. Die PIN-Prüfdaten liegen verschlüsselt im Speicher des Arbeitsbereichs; die PIN wird nicht im Klartext gespeichert.

## Automatisch sperren und wieder verbinden

Nach Ablauf der Zeit trennt ServerDesk die geöffneten Verbindungen, einschließlich abgekoppelter Sitzungen. Alle Fenster derselben laufenden App sperren sich. Die Oberfläche wird weichgezeichnet und zeigt **Wegen Auto-Lock abgemeldet**. Ungespeicherte Editorinhalte bleiben im laufenden Prozess erhalten.

Die richtige PIN entsperrt unmittelbar nach der sechsten Ziffer. Es gibt keinen Bestätigungsbutton. Falsche Eingaben lösen eine zunehmende Wartezeit aus. Zuvor aktive Verbindungen werden sofort wiederhergestellt; erreichbare Server und gültige Zugangsdaten sind dafür erforderlich. Geänderte Verbindungsziele müssen manuell geöffnet werden. Es werden keine zusätzlichen Autostartprofile geöffnet.

Zusätzliche Fenster derselben laufenden App entsperren mit, auch wenn dort ein anderer Arbeitsbereich geöffnet ist. Die PIN des auslösenden Auto-Lock schützt diese gemeinsame Sperre. Ein dabei mitgesperrter Arbeitsbereich verlangt beim nächsten App-Start ebenfalls das Masterpasswort; seine eigene PIN-Konfiguration wird nicht ersetzt. Bei verlorenem oder verändertem Masterkey ist das Masterpasswort erforderlich. **Mit Masterpasswort entsperren** ist auch direkt auf dem Sperrbildschirm erreichbar.

## Neustart und gespeicherte Gerätefreigabe

Solange Auto-Lock aktiv ist, verlangt ein neuer App-Start das Masterpasswort des Arbeitsbereichs, auch wenn **Passwort auf diesem Gerät speichern** aktiv war. Die verschlüsselte Sicherheitsrichtlinie wird ebenfalls geprüft. Eine PIN ersetzt beim App-Neustart das Masterpasswort nicht.

## Zehn Minuten für sensible Aktionen

Masterkey-/Speicherexport und Import, Gerätefreigaben, Verbindungs- und Zugangsdatenänderungen, Löschen, Hostschlüssel speichern und das Anzeigen gespeicherter Passwörter erfordern die manuelle Eingabe des Masterpassworts. Eine erfolgreiche Freigabe gilt zehn Minuten für den geöffneten Arbeitsbereich. Aktivität verlängert diese Frist nicht. Danach fragt die nächste sensible Aktion erneut. Angezeigte Passwörter werden wieder verdeckt. PIN-Entsperren erteilt diese Freigabe nicht; Sperren und Arbeitsbereichswechsel heben sie auf.

## Grenzen

Auto-Lock schützt die laufende App-Oberfläche und trennt Sitzungen. Es sperrt weder das Betriebssystem noch andere Programme. Bereits heruntergeladene Dateien, Editorcache und die Betriebssystem-Zwischenablage gehören nicht zum verschlüsselten Tresor. Vor dem Beenden ungespeicherte Bearbeitungen sichern. Details: [Daten und Sicherheit](Daten-und-Sicherheit).

Weiter: [Zugangstresor](Zugangstresor) · [Einstellungen](Einstellungen) · [Arbeitsbereiche und Tabs](Arbeitsbereiche-und-Tabs)
