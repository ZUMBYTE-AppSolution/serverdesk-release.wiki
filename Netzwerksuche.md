# RDP und VNC im LAN / WLAN finden

Unter **Neue Verbindung → Im LAN / WLAN nach RDP und VNC suchen …** erreichbare Bildschirmdienste suchen. Auch beim Bearbeiten eines Profils ist die Suche verfügbar.

1. Einen aktiven **LAN-/WLAN-Adapter** wählen. Bei mehreren Netzen wird über dessen lokale IPv4-Adresse gesucht.
2. Den vorgeschlagenen **Adressbereich** prüfen. Bei großen Subnetzen wird der eigene /24-Abschnitt vorgeschlagen. Andere Abschnitte des ausgewählten Subnetzes lassen sich eingeben, bis zu 1024 Adressen pro Suche. Netzwerk- und Broadcastadressen werden bei üblichen Subnetzen ausgelassen.
3. **RDP (3389)** und/oder **VNC (5900)** auswählen. Optional werden VNC-Displays 1–5 auf 5901–5905 geprüft. Die Antwortzeit gilt je Dienstprüfung; maximal 32 Prüfungen laufen gleichzeitig.
4. **Suche starten** wählen. Fortschritt und Trefferzahl verfolgen. **Abbrechen** beendet die Suche; gefundene Treffer bleiben verfügbar.
5. Beim passenden Treffer **Übernehmen** wählen. Das Formular erhält Hostadresse, Protokoll, Port und bei leerem Namen einen Vorschlag. Benutzer, Zugang aus dem Tresor und weitere Optionen ergänzen, dann **Profil speichern**. Die Suche meldet sich nicht an und speichert oder verbindet nicht automatisch.

Ein identisches gespeichertes Profil (Host/IP, Protokoll und Port) wird mit **Profil vorhanden** markiert. Ein weiterer Dienst am selben Rechner, etwa VNC neben RDP oder ein anderer VNC-Port, lässt sich separat übernehmen. Wird ein Hostname per Reverse-DNS gefunden, wird er angezeigt; die erkannte IP-Adresse wird als Verbindungsziel übernommen. DNS-Aliase lassen sich nicht immer einem vorhandenen Profil zuordnen.

Die folgenden Ansichten stammen aus der nativen App mit synthetischen Adaptern und Treffern:

| Dark | Light |
| --- | --- |

## Erkennung und Grenzen

Ein offener TCP-Port allein reicht nicht. VNC muss das RFB-Protokollbanner senden, RDP auf eine X.224-Verbindungsanfrage antworten. ServerDesk sendet dabei keine Zugangsdaten und führt keine Anmeldung aus. Diese Erkennung bestätigt den Dienst, nicht die Identität des Servers oder eine spätere erfolgreiche Anmeldung.

Die Suche verwendet lokale IPv4-Netze der aktiven Ethernet-/WLAN-Adapter einschließlich lokaler Link- und CGN-Netze. IPv6, entfernte Internetadressen, VPN-Tunnel und beliebige Ports sind nicht Teil dieser Suche. Große Netze abschnittsweise durchsuchen. Nicht erkannte Dienste auf anderen Ports können weiterhin manuell angelegt werden.

Firewalls, WLAN-Clientisolierung, ausgeschaltete Geräte und langsame Antworten können Treffer verhindern. Ein negatives Suchergebnis beweist nicht, dass ein Server fehlt. Die Antwortzeit gegebenenfalls erhöhen oder Adresse und Port manuell eintragen. VNC-Authentifizierung und RDP-Anmeldung werden erst beim späteren Verbinden behandelt.

Die Protokollerkennung folgt dem Bannerformat aus [RFC 6143](https://www.rfc-editor.org/info/rfc6143/) und Microsofts [RDP-X.224-Verbindungsanfrage](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/18a27ef9-6f9a-4501-b000-94b1fe3c2c10).

Weiter: [Verbindungen](Verbindungen) · [Remote Desktop](Remote-Desktop) · [Fehlerbehebung](Fehlerbehebung)

## SMB- und NFS-Speicher finden

Die separate Speichersuche prüft SMB auf TCP 445 durch SMB2/3-Aushandlung und NFS auf TCP 2049 durch eine RPC-Protokollanfrage. Sie meldet sich nicht an und liest keine Freigabedateien. Gefundene SMB-Dienste gezielt als Freigabe einrichten; für NFS einen Betriebssystemmount verwenden. [Einrichtung und gemeinsame Arbeitsbereiche auf NAS](Workspace-auf-NAS-und-Netzlaufwerk).
