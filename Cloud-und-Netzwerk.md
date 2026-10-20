# Netzlaufwerke und Cloudspeicher

ServerDesk kann lokale und entfernte Speicher nebeneinander anzeigen. Eine Cloudkarte bedeutet dabei nicht automatisch eine direkte API-Anmeldung beim Anbieter.

## Einordnung in der Seitenleiste

Cloudspeicher gehören immer unter **Speicher**. WebDAV/Nextcloud und SMB-Netzlaufwerke werden dort automatisch angezeigt, auch wenn das Profil bereits vor Beta 5 angelegt wurde. Sie erscheinen nicht in den Hostgruppen unter **Verbindungen** oder in der Serverliste. Die Einordnung verändert weder Profil-ID noch Zugangsdaten.

Bei SFTP, FTP und FTPS im Profil **Bereich in der Seitenleiste → Speicher · Cloud / Netzlaufwerk** wählen, wenn der Zugang als Cloudspeicher dient. Normale Serverzugänge bleiben unter **Verbindungen**. Ein Cloudspeicher und ein Serverzugang desselben Hosts werden getrennt in ihren jeweiligen Bereichen angezeigt. Profilgruppen und Namen ändern diese Einordnung nicht.

Unter **Speicher → Netzwerk & Cloud** stehen die gespeicherten Speicherprofile mit **Öffnen**, **Bearbeiten** und **Entfernen** bereit. Dieselben Profilaktionen sind per Kontextmenü am Eintrag in der Seitenleiste erreichbar. **Entfernen** löscht das Profil nach Rückfrage, keine Dateien auf dem Speicher. Ein vorhandener oder konfigurierter iCloud-Drive-Ordner bekommt einen eigenen Eintrag unter **Speicher**; bei einem nicht verfügbaren Ordner öffnet er die Einrichtung.

## iCloud Drive

Die App sucht nach einem lokalen iCloud-Drive-Ordner. Wird er nicht gefunden, unter **Netzwerk & Cloud → iCloud Drive → Ordner auswählen** den synchronisierten Ordner wählen. **Durchsuchen** öffnet ihn in einem Dateitab. Über das Einstellungsicon lässt sich die Auswahl ändern.

Anmeldung, Synchronisierung, Platzhalter und Dateidownloads übernimmt iCloud für Windows beziehungsweise iCloud Drive unter macOS. ServerDesk führt keine Apple-Anmeldung durch und ersetzt keinen Sync-Client. Noch nicht heruntergeladene Dateien benötigen den verfügbaren Anbieter und eine Netzwerkverbindung. Das macOS-App-Paket ist weiterhin in Vorbereitung.

Das Masterkey-/Speicherpaar eines Arbeitsbereichs kann in diesem Ordner liegen. Beim Einrichten den Sync-Ordner wählen oder über **Exportieren / Speicherort** dorthin wechseln. Auf weiteren Systemen das passende Paar importieren. Siehe [Konflikte und Masterpasswort](Zugangstresor).

## Andere lokale Sync-Ordner

OneDrive, Dropbox und Google Drive lassen sich über ihre vorhandenen lokalen Ordner öffnen. Dasselbe gilt für bereits eingebundene Laufwerke. Direkte OAuth-Anmeldung, eigene Sync-Engines und S3-Objektspeicher sind noch nicht enthalten.

## SMB / NAS

Eine Windows-Freigabe per UNC-Pfad wie `\\nas\daten` oder als bereits verbundenes Laufwerk öffnen. Ein SMB-Profil gruppiert und speichert diesen Pfad. Die Anmeldung übernimmt das Betriebssystem. Der ServerDesk-Tresor richtet aktuell keine eigene SMB-Sitzung mit beliebigen Zugangsdaten ein.

## WebDAV / Nextcloud

Ein WebDAV-Profil mit HTTPS-Endpunkt, Benutzer und passendem Zugang anlegen. Der Server muss Verzeichnislisten und benötigte Dateioperationen erlauben. Die genaue URL und eventuell nötige App-Passwörter stammen vom Anbieter. Ein Browser-Login-Link ist häufig nicht identisch mit dem DAV-Endpunkt. TLS-Zertifikatsprüfungen bleiben aktiv.

Weiter: [Verbindungen](Verbindungen) · [Fehlerbehebung](Fehlerbehebung)
