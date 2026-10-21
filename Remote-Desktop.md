# Eingebettetes RDP und VNC

Unter **Remote Desktop** sind gespeicherte RDP- und VNC-Profile sichtbar. SSH-Terminals findest du unter **Server & Computer** und in der Seitenleiste. Ein Profil auswählen und **Verbinden** wählen. Die Sitzung öffnet einen eigenen Tab im Explorer-Arbeitsbereich. Eine bereits geöffnete Sitzung lässt sich auch in der Übersicht anzeigen; ein abgekoppeltes Fenster kann von dort wieder in den Vordergrund gebracht werden.

Beim Anlegen eines Profils hilft die [LAN-/WLAN-Netzwerksuche](Netzwerksuche), erreichbare RDP-/VNC-Dienste zu finden und ihre Adresse samt Port zu übernehmen.

## RDP unter Windows

ServerDesk startet einen eigenen RDP-Host mit Microsofts installiertem RDP-Steuerelement. Dessen echtes Bildschirmfenster wird in den Tab eingebettet. Beim Abkoppeln wird genau dieses Steuerelement in das neue Fenster umgesetzt; eine weitere RDP-Anmeldung wird dadurch nicht ausgelöst.

Benutzer, Domäne, Server und Port stammen aus dem Profil. Anmeldedaten werden über die lokale Prozessleitung übergeben; sie stehen nicht in der Prozess-Kommandozeile oder einer temporären `.rdp`-Datei. CredSSP ist aktiviert. Zertifikats- und Anmeldedialoge des Microsoft-Steuerelements können auftreten. Laufwerks-, Drucker-, Port- und Smartcard-Weiterleitung sind standardmäßig aus. Die Zwischenablage ist pro Profil wählbar.

Der Helfer liegt unter `rdp/Zumbyte.RdpHost.exe`. Die portable Ausgabe vollständig entpacken. Fehlt das Steuerelement oder der Helfer, zeigt der Tab einen Fehler. Auf dem Mac verwendet ServerDesk die unten beschriebene eigene Einbettung.

## RDP unter macOS

Ein nativer FreeRDP-Client stellt das Bild direkt im Tab dar. Tastatur, Maus und wählbare Textzwischenablage bleiben in dieser Oberfläche; dieselbe Sitzung kann abgekoppelt und wieder angedockt werden. Benutzer, Domäne und Passwort werden im Prozess an die native Bibliothek übergeben, ohne eine Passwort-Kommandozeile.

ServerDesk prüft das Serverzertifikat gegen den SHA256-Abdruck im verschlüsselten Arbeitsbereich. Bei einer ersten Verbindung oder einem geänderten Zertifikat muss dessen Identität bestätigt werden. Das Speichern benötigt die manuelle Masterpasswort-Freigabe. NLA/TLS sind aktiviert; klassische unverschlüsselte RDP-Sicherheit ist deaktiviert. Laufwerke, Drucker und Smartcards werden nicht weitergereicht.

## VNC

VNC wird über einen eingebauten RFB-Client dargestellt. Bildschirmaktualisierungen, Tastatur und Maus laufen innerhalb des Tabs. Der vorhandene Verbindungszustand bleibt beim Wechsel zwischen Haupt- und Zusatzfenster erhalten. Authentifizierung und unterstützte Sicherheitsverfahren hängen vom Server und der verwendeten VNC-Bibliothek ab.

Klassische VNC-Passwortverfahren verschlüsseln nicht automatisch den gesamten Bildschirmverkehr. Diese Beta richtet keinen SSH-Tunnel oder VPN ein. Den Server über das dafür vorgesehene sichere Netzwerk erreichen. Die App behauptet keine TLS-Unterstützung für jede beliebige VNC-Variante.

## Trennen und Neustarten

**Trennen** beendet die Netzwerkverbindung; **Verbinden** startet sie erneut. Ein Tabwechsel oder Andocken beendet die Sitzung nicht. Ein App-Update oder das Beenden der Anwendung trennt aktive Remotesitzungen. Der Arbeitsplatz des entfernten Rechners richtet sich anschließend nach dessen Sitzungsrichtlinien.

## Geprüfter Umfang

Ein echter lokaler VNC-Protokollserver prüft Handshake, Bilddaten sowie Maus-/Tastaturnachrichten. Das echte Microsoft-RDP-Steuerelement wurde als eingebettetes Fenster und mit unveränderter Fensteridentität beim Abkoppeln/Andocken geprüft. Auf macOS wurden zusätzlich ein echter lokaler TLS-RDP-Handshake, Zertifikatabdruck, Bildübertragung und Eingaben geprüft. Eine erfolgreiche NLA-Anmeldung an einem externen Unternehmensserver wurde mangels bereitgestelltem Testserver nicht beobachtet.

Weiter: [Tabs](Arbeitsbereiche-und-Tabs) · [Fehlerbehebung](Fehlerbehebung)
