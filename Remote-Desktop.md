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

## Bildgröße, Auflösung und Eingabe

Die Werkzeugleiste über dem Bild bietet **An Fenster anpassen** (Standard), **An Breite anpassen** und **25–300 % Zoom**. Bei fester Vergrößerung erscheinen bei Bedarf Scrollleisten. 100 % bedeutet ein Remote-Pixel pro physischem Bildschirmpixel. Die lokale Skalierung verändert die Auflösung des Servers nicht.

Im zweiten Dropdown eine Remote-Auflösung wählen: automatisch anhand der Fenstergröße, gängige Größen bis 3840 × 2160 oder **Eigene Auflösung** (gerade Breite, 320–8192 × 200–8192 Pixel). VNC behält standardmäßig die Serverauflösung bei. Dynamische Änderungen erfordern die entsprechende Serverfreigabe. Wenn diese fehlt, bleibt die lokale Skalierung verfügbar; RDP verwendet die angefragte Auflösung beim nächsten Verbinden. Die Aktualisieren-Aktion wiederholt eine Anfrage. Automatische Anfragen werden nach einer Ablehnung unterbrochen, bis die Auflösung erneut manuell gewählt wird.

**Anzeige und Eingabe** öffnet die weiteren Einstellungen:

| Option | Wirkung |
| --- | --- |
| Bildglättung | Interpolation für das skalierte VNC-/Mac-RDP-Bild |
| Nur ansehen | Unterdrückt Maus- und Tastatureingaben |
| Zwischenablage | Freigabe für die Remotesitzung, nach erneutem Verbinden ausgehandelt |
| Vollbild | Öffnet denselben Tab in einem abgekoppelten Vollbildfenster; über das Vollbildsymbol wieder zurück |
| RDP-Qualität und Farbtiefe | Langsame Verbindung, ausgewogen oder hohe Qualität; 16, 24 oder 32 Bit beim nächsten Verbinden |
| Remote-DPI | Größe von Text und Apps auf dem RDP-Rechner; 100–300 %, soweit vom Server unterstützt |
| VNC-Bildübertragung | JPEG-Qualität, Kompressionsstufe, maximale Bildabfragen pro Sekunde und Shared Session beim nächsten Verbinden |

Die Server bestimmen die tatsächlich ausgehandelte Farbtiefe, Bildrate und Auflösung. Bildabfragen pro Sekunde sind keine Zusage der erreichbaren Bildrate. Über das Tastatursymbol lassen sich beispielsweise Strg+Alt+Entf oder Alt+Tab an die Remotesitzung senden. Im Nur-Ansehen-Modus ist das gesperrt.

Die App merkt sich die Anzeigeeinstellungen des Tabs auch beim Abkoppeln. **Als Standard für diese Verbindung speichern** schreibt die Optionen nach Masterpasswort-Freigabe in den verschlüsselten Arbeitsbereich. Neue Tabs verwenden diesen Standard. Ohne gespeicherten Standard wird ein großer Desktop eingepasst.

## Anmeldedaten auswählen

Fehlt ein zugewiesener Zugang, erscheint die gemeinsame Anmeldung mit Tresorauswahl oder Passwortfeld. Die Checkbox erlaubt verschlüsseltes Speichern; ohne sie gilt die Eingabe nur im aktuell entsperrten Arbeitsbereich. Über das Schlüsselsymbol können die Anmeldedaten für eine erneute Verbindung gewechselt werden. Siehe [Zugangstresor](Zugangstresor).

## Trennen und Neustarten

**Trennen** beendet die Netzwerkverbindung; **Verbinden** startet sie erneut. Ein Tabwechsel oder Andocken beendet die Sitzung nicht. Ein App-Update oder das Beenden der Anwendung trennt aktive Remotesitzungen. Der Arbeitsplatz des entfernten Rechners richtet sich anschließend nach dessen Sitzungsrichtlinien.

## Geprüfter Umfang

Ein echter lokaler VNC-Protokollserver prüft Handshake, Bilddaten sowie Maus-/Tastaturnachrichten. Das echte Microsoft-RDP-Steuerelement wurde als eingebettetes Fenster und mit unveränderter Fensteridentität beim Abkoppeln/Andocken geprüft. Auf macOS wurden zusätzlich ein echter lokaler TLS-RDP-Handshake, Zertifikatabdruck, Bildübertragung und Eingaben geprüft. Eine erfolgreiche NLA-Anmeldung an einem externen Unternehmensserver wurde mangels bereitgestelltem Testserver nicht beobachtet.

Weiter: [Tabs](Arbeitsbereiche-und-Tabs) · [Fehlerbehebung](Fehlerbehebung)

## Reaktionsfähige VNC-Steuerung ab Beta 20

Beim Steuern eines Macs oder eines anderen VNC-Servers überträgt ServerDesk bei schnellen Mausbewegungen die jeweils aktuelle Position. Klicks, Loslassen, Ziehen, Scrollen und Tasten behalten ihre Reihenfolge. Veraltete Bewegungen sammeln sich nicht mehr vor Klicks oder Tastatureingaben an. Jede VNC-Sitzung verarbeitet ihre Eingaben unabhängig. Bei Fokusverlust und beim Aktivieren von **Nur ansehen** gibt ServerDesk gehaltene Maustasten frei.

Die Verbesserung wird automatisch aktiv. **Anzeige und Eingabe** enthält weiterhin JPEG-Qualität, Kompression und Bildabfragen pro Sekunde. **An Fenster anpassen** skaliert die Anzeige lokal; die tatsächliche Auflösung eines Retina-Bildschirms bleibt dabei erhalten. Eine Änderung der Serverauflösung erfordert die Unterstützung des jeweiligen VNC-Servers. Netzwerkgeschwindigkeit und Bildübertragung beeinflussen weiterhin die sichtbare Reaktionszeit.
