# Netzlaufwerke und Cloudspeicher

Ab Beta 21: [SMB-/NFS-Suche und Workspace auf NAS / Netzlaufwerk einrichten](Workspace-auf-NAS-und-Netzlaufwerk).

Unter **Speicher → Netzwerk & Cloud** direkte Konten verbinden oder lokale Sync-Ordner öffnen. Alle Cloudprofile bleiben ausschließlich unter **Speicher**. WebDAV und SMB werden automatisch zugeordnet; bei SFTP/FTP/FTPS im Profil **Speicher · Cloud / Netzlaufwerk** wählen.

## OneDrive, Google Drive und Dropbox

Beim Anbieter **Konto verbinden** wählen, einen Namen vergeben und **Im Browser anmelden** öffnen. Das Masterpasswort kann zur Freigabe angefordert werden. Anmeldung und 2FA finden beim Anbieter statt. Danach gegebenenfalls Laufwerk oder Konto auswählen und **Cloudkonto speichern** wählen.

Diese Beta verwendet einen mitgelieferten, verkleinerten rclone-Kern. Da für Zumbyte noch keine eigenen OAuth-App-Registrierungen vorhanden sind, nennt die Zustimmungsseite **rclone**. Die Freigabe lässt sich später beim Anbieter widerrufen. Konto- oder Organisationsrichtlinien können die Zustimmung verhindern.

Tokens und weitere Sitzungsdaten liegen verschlüsselt im Arbeitsbereichstresor. Der Cloud-Helfer verwendet eine nur lokal erreichbare, zufällig authentifizierte Schnittstelle und keine dauerhafte Klartext-Konfiguration. Trennen, Sperren oder Beenden beendet den Helfer. Automatisches Verbinden kann pro Profil aktiviert werden; das entsperrt keinen gesperrten Tresor.

## iCloud Drive direkt

Bei **iCloud Drive · direkt** Apple Account, dessen reguläres Passwort und 2FA eingeben. Für diesen Drive-Zugang funktionieren **keine app-spezifischen Passwörter**. Der initiale Code-Schritt unterstützt `sms`, um eine SMS anzufordern. Sitzungen können ablaufen und eine erneute Anmeldung verlangen.

Bei erweitertem Datenschutz kann Apple die Freigabe des Webzugriffs auf einem vertrauenswürdigen Gerät verlangen. Details stehen in der [rclone-iCloud-Dokumentation](https://rclone.org/iclouddrive/). Ein erfolgreicher lokaler Test ersetzt keine Anmeldung mit dem konkreten Konto.

## Lokale iCloud- und andere Sync-Ordner

Ein gefundener lokaler iCloud-Drive-Ordner wird **nicht automatisch** eingebunden. Beim normalen App-Start fragt ServerDesk nach: **Einbinden** oder **Nicht einbinden**. Die Entscheidung bleibt auf diesem Gerät gespeichert; Schließen der Rückfrage verschiebt die Entscheidung. Bereits früher selbst ausgewählte Ordner bleiben erhalten. Entfernen über den Sidebar-Rechtsklick; später wieder über **Ordner auswählen** einbinden. Die lokale iCloud-Karte bleibt als Alternative verfügbar. **Ordner auswählen** beziehungsweise das Einstellungsicon wählt den vorhandenen Ordner; **Durchsuchen** öffnet ihn als Dateitab. Anmeldung, Platzhalter, Hintergrundsync und Nachladen übernimmt hier iCloud für Windows beziehungsweise das Betriebssystem. Auch vorhandene OneDrive-, Dropbox- oder Google-Drive-Ordner lassen sich lokal öffnen.

Ein Arbeitsbereichs-Masterkey-/Speicherpaar kann in einem synchronisierten lokalen Ordner liegen und auf weiteren Systemen importiert werden. Direkte Cloudprofile sind Dateizugänge, kein Hintergrund-Sync-Client für diesen Tresor. Siehe [Zugangstresor](Zugangstresor).

## Nextcloud und WebDAV

**Bei Nextcloud anmelden** verwendet eine HTTPS-Serveradresse und Browser-Login V2. Anmeldung, 2FA oder SSO erfolgen bei der eigenen Nextcloud. Nach der Freigabe erhält ServerDesk ein widerrufbares App-Passwort und legt ein WebDAV-Profil an. Die Anmeldung läuft nach spätestens 20 Minuten ab; Abbrechen beendet die Abfrage. Anmelde- und Antwortadressen müssen zum angegebenen Server gehören.

Alternativ ein WebDAV-Profil mit HTTPS-DAV-Endpunkt, Benutzer und einem vom Anbieter vorgesehenen App-Passwort anlegen. Ein Browser-Link ist häufig kein DAV-Endpunkt. TLS-Zertifikatsprüfungen bleiben aktiv.

## SMB / NAS

Eine Windows-Freigabe per UNC-Pfad wie `\\nas\daten` oder als verbundenes Laufwerk öffnen. Die Anmeldung übernimmt das Betriebssystem. Der Tresor richtet derzeit keine separate SMB-Anmeldung ein. Der neue Cloud-Kern enthält kein SMB-Backend.

## Dateien und Profile

Profile bieten **Öffnen**, **Bearbeiten** und **Entfernen**, ebenso das Sidebar-Kontextmenü. Dateien über die beiden Explorer-Bereiche und Transferfunktionen verwalten. Vorhandene Ziele werden nicht still überschrieben. Anbieterberechtigungen, API-Limits und Netzwerkfehler können Aktionen verhindern. Entfernen eines Profils löscht keine Cloud-Dateien und widerruft nicht automatisch die Anbieterfreigabe.

Ab Beta 9 korrigiert der mitgelieferte iCloud-Kern einen stillen Lösch-Erfolg bei fehlender optionaler Dateikennung. Löschungen zeigen **Lösche …** und werden anschließend auf tatsächliches Verschwinden geprüft. Bei verzögerter Bestätigung bleibt eine klare Meldung; ein bestehender Eintrag wird nicht vorschnell ausgeblendet. Ein langsamer Anbieter kann weiterhin Wartezeit oder erneute Anmeldung erfordern.

Echte externe Cloudkonten wurden in der automatischen Prüfung noch nicht angemeldet. Geprüft sind lokale Roundtrips über den tatsächlichen Cloud-Kern sowie Nextcloud-Protokollantworten in einer isolierten Testumgebung. Ein Mac-Paket und S3 stehen noch aus.

Weiter: [Verbindungen](Verbindungen) · [Lizenzen](Lizenzen) · [Fehlerbehebung](Fehlerbehebung)
