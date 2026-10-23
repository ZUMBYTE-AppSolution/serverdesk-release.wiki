# Arbeitsbereich auf NAS oder Netzlaufwerk

Ab Beta 21 führt **Einstellungen → Arbeitsbereiche → NAS & Netzlaufwerk → SMB / Netzlaufwerk einrichten** durch die Einrichtung. Dort kann auch nach **SMB-/NFS-Servern im lokalen LAN oder WLAN** gesucht werden. Für einen gemeinsamen Workspace empfiehlt sich eine dauerhaft erreichbare SMB-Freigabe.

## Erstes Gerät einrichten

Ab Beta 22 fragt der Erststart vor dem Anlegen eines Arbeitsbereichs nach dem gewünschten Speicher: neuer Arbeitsbereich mit Speicherort, Import eines vorhandenen Masterkey-/Speicherpaars oder **Sync-Import von SMB / NFS / Netzlaufwerk**. Der Sync-Import bietet Netzwerksuche und das Verbinden einer SMB-Freigabe über das Betriebssystem an. Danach die zwei vorhandenen Dateien auswählen und deren Masterpasswort eingeben. Das Öffnen oder Abbrechen des Assistenten erzeugt kein leeres Dateipaar.

1. Auf dem NAS eine Freigabe mit einem Ordner wie `Zumbyte/Serverdesk` bereitstellen. Der verwendete Benutzer benötigt Lese-, Schreib-, Erstell- und Umbenennrechte. Der Server muss Dateisperren und atomare Umbenennungen unterstützen.
2. Die Freigabe zuerst im Betriebssystem verbinden. Unter Windows im Explorer `\\NAS\Freigabe` öffnen oder ein Netzlaufwerk mit Wiederverbindung bei der Anmeldung einrichten. Unter macOS im Finder **Gehe zu → Mit Server verbinden** (`⌘K`) und `smb://NAS/Freigabe` verwenden. Die Anmeldung kann im jeweiligen System gespeichert werden.
3. In ServerDesk den vorhandenen Arbeitsbereich entsperren. Im Assistenten **Auf Netzlaufwerk verlagern** wählen und den verbundenen Zielordner auswählen.
4. **Diesen Speicherort künftig für den Arbeitsbereich verwenden** aktiviert lassen. Eine bisherige direkte Cloudverknüpfung kann dabei entfernt werden, wenn künftig ausschließlich die Freigabe verwendet werden soll.
5. ServerDesk legt einen Unterordner mit der Arbeitsbereichskennung an. Darin liegen `Masterkey.zmasterkey` und `Workspace.zstorage`. Beide Dateien bleiben durch das Masterpasswort geschützt.

Das Verschieben des Workspace-Speichers verändert keine lokalen Dateien oder Serverdateien. Tabs und Fensteranordnung bleiben gerätespezifisch; Verbindungen, Zugänge, Gruppen und deren Reihenfolge stammen aus dem gemeinsamen geschützten Speicher.

## Automatisch verbinden auf macOS

Ab **Beta 23** verbindet ServerDesk ein bekanntes SMB-Netzlaufwerk **vor dem Entsperren des Arbeitsbereichs und vor dem Lesen seiner synchronisierten Dateien**. Hintergrundprüfungen stellen eine verlorene Einbindung ebenfalls zuerst wieder her. Die Anmeldung erfolgt über macOS und dessen gespeicherte Anmeldung; beim Öffnen kann macOS nötigenfalls nach dem Freigabezugang fragen. Der gesperrte Workspace kann seine eigenen Tresorzugänge zu diesem Zeitpunkt noch nicht bereitstellen.

Beim ersten Start nach dem Update wird eine ältere Zuordnung ohne Serveradresse aus der vorhandenen Einbindung übernommen und auf diesem Gerät gespeichert. Ist die Freigabe dabei nicht verbunden und ihre Adresse unbekannt, **Netzlaufwerk verbinden / prüfen** verwenden und anschließend erneut prüfen. ServerDesk errät den Server nicht aus dem Namen des `/Volumes`-Ordners.

Der tatsächliche Einhängepfad darf sich ändern, zum Beispiel von `/Volumes/Daten` zu `/Volumes/Daten-1`. Masterkey- und Speicherpfad werden gemeinsam auf die geprüfte Einbindung umgestellt. Liegen die beiden Dateien auf unterschiedlichen Freigaben, werden deren Zuordnungen getrennt gespeichert. Bis alle benötigten Quellen verbunden und erfolgreich gelesen sind, bleibt der Start gegen Schreibzugriffe geschützt.

NFS bleibt an den Betriebssystem-Client gebunden: Den Export auf jedem Gerät einbinden, bevor ServerDesk ihn prüft. Die App führt keine privilegierten NFS-Mounts aus. Bei nicht erreichbarem Speicher bleibt die App mit Wiederholungs-, Verbindungs- und Zuordnungsaktionen geöffnet.

## Weitere Geräte hinzufügen

Auf jedem weiteren Computer dieselbe Freigabe zuerst verbinden und anschließend **Arbeitsbereich importieren** wählen. Das **vorhandene Dateipaar** aus demselben Unterordner auswählen und mit demselben Masterpasswort entsperren. Keinen neuen Workspace im bestehenden Speicherordner erzeugen.

Die Pfade dürfen sich unterscheiden: Unter Windows etwa `Z:\Zumbyte\Serverdesk\…`, unter macOS `/Volumes/Freigabe/Zumbyte/Serverdesk/…`. Entscheidend sind dieselben Dateien und dieselbe Arbeitsbereichskennung. Alle Geräte sollten dieselbe aktuelle ServerDesk-Version verwenden. Erweiterte Sperroptionen benötigen mindestens Beta 21.

Die SMB-Anmeldung erfolgt vor dem Entsperren des Workspace. Dessen Zugangstresor kann die Freigabe, auf der sein eigener Masterkey liegt, nicht selbstständig anmelden.

Unter **Einstellungen → Arbeitsbereiche → NAS & Netzlaufwerk** zeigt ServerDesk ab Beta 22 die tatsächliche Zuordnung: SMB/NFS, Server/Freigabe, zugehörige Verbindung soweit vorhanden, beide auswähl- und kopierbaren Dateipfade, Überwachungsstatus sowie letzte erfolgreiche Prüfung und Übernahme. Eine als Verbindung gespeicherte Freigabe allein bedeutet noch nicht, dass der Arbeitsbereich dort gespeichert wird. Insbesondere sind eine lokale Nextcloud-Kopie und ein Dateipaar direkt auf dem NAS zwei unterschiedliche Quellen.

Ab Beta 23 bleiben SMB-/NFS-Profile auch ohne eingebundene Freigabe ausschließlich unter **Speicher → Netzlaufwerke** sichtbar. Die Verwaltung liegt unter **Einstellungen → Speicher & Cloud**, einschließlich Rechtsklickmenü für Öffnen, Bearbeiten, automatisches Verbinden und Entfernen. In den Server-/Computer-Verbindungen erscheinen sie nicht zusätzlich. Geteilte SMB-Adressen verwenden `smb://Server/Freigabe`; Laufwerksbuchstaben und macOS-Mountpfade bleiben gerätespezifisch. Unter macOS verwendet eine neu aufzubauende Dateiverbindung den ausgewählten Tresorzugang oder die Sitzungsanmeldung. **Vorhandene Windows-Anmeldung verwenden** bezieht sich ausschließlich auf Windows. Bereits vom Betriebssystem eingebundene Freigaben werden wiederverwendet.

### Geräteübergreifende Freigaben ab Beta 23

Das gemeinsame Verbindungsprofil enthält den Server, die Freigabe beziehungsweise den NFS-Export und den gewünschten Unterordner. Der lokale Zugriffspfad wird auf jedem Gerät separat ermittelt und gespeichert:

| Gemeinsames Profil | Windows | macOS |
| --- | --- | --- |
| `smb://NAS/Daten/Projekte` | `\\NAS\Daten\Projekte` oder eine vorhandene Laufwerkszuordnung | tatsächlicher Einhängepunkt, etwa `/Volumes/Daten/Projekte` oder `/Volumes/Daten-1/Projekte` |
| `nfs://NAS/exports/team/Projekte` | vom Windows-NFS-Client zugeordnetes Laufwerk | tatsächlich eingebundener Export, auch außerhalb von `/Volumes` |

Ein bereits verbundenes Windows-Laufwerk kann beim Speichern beziehungsweise Öffnen des Profils in seine gemeinsame Serveradresse übernommen werden. Das muss auf dem Gerät geschehen, auf dem die Zuordnung bekannt ist. Ein nackter Laufwerksbuchstabe von einem anderen Computer enthält keine Information über dessen Server oder Freigabe. Auf beiden Geräten erreichbare DNS-Namen oder die Server-IP verwenden.

Eine macOS-SMB-Einbindung unter einem abweichenden Bonjour-Namen wird über die Server-IP der vorhandenen SMB-Sitzung zugeordnet. Ein gleicher Freigabename allein genügt nicht. Fehler **17** bedeutet, dass die Freigabe oder ihr Einhängepunkt bereits vorhanden ist. ServerDesk prüft die aktiven Einbindungen erneut und verwendet nur die passende Freigabe desselben Servers. Ein belegter Ordner wird nicht gelöscht; eine vom Betriebssystem eingerichtete Einbindung wird beim Trennen des ServerDesk-Profils nicht ausgeworfen.

Für NFS auf jedem Gerät zuerst den Export mit dem Betriebssystem-Client verbinden. Danach ein **NFS-Profil** mit derselben `nfs://`-Adresse anlegen beziehungsweise aus dem gemeinsamen Arbeitsbereich übernehmen. ServerDesk verwendet den lokalen Einhängepfad und die Anmeldung des Betriebssystem-Clients; NFS-Exportpfade unterscheiden Groß- und Kleinschreibung. Die App installiert keinen NFS-Client und führt keine privilegierte NFS-Einbindung aus. Ist der Export nicht eingebunden, erscheint ein entsprechender Hinweis statt eines Zugriffs auf einen alten lokalen Ordner.

## Automatische Änderungen

Ein zentraler Ereignisverteiler innerhalb der App ordnet Dateisystemsignale den betroffenen Arbeitsbereichen und Fenstern zu. Fenster mit demselben Dateipaar teilen sich eine Überwachung. Kurze Ereignisfolgen werden zusammengefasst; temporäre und fremde Dateien lösen keine Workspace-Aktualisierung aus.

Wenn das Betriebssystem Änderungsereignisse für die Freigabe liefert, beginnt die Prüfung zeitnah. Zusätzlich läuft etwa alle **10 Sekunden** eine Hintergrundprüfung. Diese ist notwendig, weil SMB-/NFS-Server, Betriebssysteme und Netzunterbrechungen die Zustellung von Ereignissen beeinflussen können. Ein eigener ServerDesk-Dienst auf dem NAS ist nicht erforderlich. `inotify` gehört zu Linux; unter Windows und macOS nutzt die App die dortige Dateisystemüberwachung.

Gültige Änderungen werden automatisch eingelesen: Profile kommen hinzu oder werden entfernt. Unveränderte Sitzungen bleiben bestehen. Änderungen an betroffenen Verbindungen warten auf laufende Dateiaktionen. Ein geänderter Masterkey erfordert erneut das Masterpasswort. Langsame Hintergrund-Lesezugriffe halten die interne Tresorsperre nicht während des Netzwerkzugriffs fest.

## Ausfälle, gleichzeitige Änderungen und Sicherungen

Bei unterbrochener Freigabe bleibt der geladene Stand erhalten. ServerDesk wiederholt die Prüfung und verhindert ein ungesichertes Überschreiben. Nach Wiederherstellung der Verbindung werden gültige Änderungen weiter verarbeitet. Die Freigabe muss beim nächsten App-Start wieder erreichbar sein, damit der Workspace entsperrt werden kann.

Ab Beta 22 bleibt die App bei Startfehlern mit einer Wiederherstellungsansicht geöffnet. **Erneut prüfen**, **Netzlaufwerk verbinden / prüfen** oder **Masterkey und Speicher neu zuordnen** verwenden. Die Ladeansicht nennt Status und Quelle. Bis das vorhandene Dateipaar vollständig geprüft und eingelesen ist, sind Änderungen am gemeinsamen Speicher gesperrt; ein fehlendes Laufwerk erzeugt keinen leeren Ersatzstand. Eine gespeicherte Gerätefreigabe wird durch einen vorübergehenden Netzausfall nicht gelöscht. Das Masterpasswort bleibt bei aktivierter Auto-Lock-Startprüfung erforderlich.

Sync-Prüfungen, Übernahmen und Fehler erscheinen unter **Aktivitäten**. Meldungen auswählen und mit Strg+C beziehungsweise Cmd+C kopieren oder das Kontextmenü für ausgewählte beziehungsweise alle Meldungen verwenden. Zum Vergleich zwischen Geräten immer die hier angezeigten Quellen prüfen.

Gleichzeitige Bearbeitungen können Konflikte erzeugen. Vor dem Speichern prüft ServerDesk den erwarteten Dateistand. Der Server muss die verwendeten Dateisperren tatsächlich durchsetzen; beliebige NAS- und NFS-Konfigurationen lassen sich dadurch nicht pauschal als konfliktfrei garantieren. Für die erste Einrichtung eine Profiländerung auf beiden Geräten ausprobieren und nacheinander bearbeiten.

Akzeptierte geladene und lokal gespeicherte Stände werden zusätzlich als **verschlüsselte lokale Dateipaare** gesichert. Unter **Einstellungen → Arbeitsbereiche → Sicherungen wiederherstellen** stehen sie auch ohne direkte Cloudverknüpfung zur Verfügung. Zur Wiederherstellung werden eine manuelle Sicherheitsfreigabe und das Masterpasswort der gewählten Sicherung verlangt. Ohne Masterpasswort ist keine Wiederherstellung möglich.

## SMB-/NFS-Suche

Unter **Einstellungen → Speicher & Cloud → SMB / NFS suchen** oder im Workspace-Assistenten den LAN-/WLAN-Adapter und den lokalen IPv4-Bereich wählen. Die Suche beginnt erst mit **Suche starten** und lässt sich abbrechen. Standardmäßig wird höchstens der eigene `/24`-Abschnitt verwendet; maximal sind 1024 Adressen pro Suche möglich.

Die App prüft SMB über TCP 445 durch eine SMB-2/3-Protokollverhandlung und NFS v3/v4 über TCP 2049 durch RPC-NULL-Anfragen. Es werden keine Passwörter ausprobiert und keine Dateien gelesen. Nur ein offener TCP-Port reicht nicht als Treffer. Firewalls, andere Ports, IPv6-only-Geräte oder ausschließlich UDP verwendende NFS-Dienste können eine Erkennung verhindern.

Für SMB einen Freigabenamen angeben und das vorausgefüllte Verbindungsformular ergänzen. Alternativ den Server im Betriebssystem öffnen. Ein Gerät kann mehrere SMB-Freigaben besitzen.

Unter Windows nutzt das SMB-Verbindungsprofil den gewählten Tresorzugang oder eine nur für die Sitzung eingegebene Anmeldung. Bei Bedarf die **Domäne** ergänzen; bereits vollständige Benutzernamen wie `NAS\Benutzer` oder `benutzer@domain` bleiben erhalten. Ist die Freigabe bereits mit dem richtigen Konto in Windows verbunden, im Profil **Vorhandene Windows-Anmeldung verwenden** aktivieren. Diese Wahl verwendet keine abweichenden Zugangsdaten aus dem Tresor.

Windows erlaubt nicht für alle Freigaben desselben Servers gleichzeitig unterschiedliche Konten. Fehler **1219** weist auf einen solchen Konflikt hin. Den bereits angemeldeten Zugang verwenden oder die Anmeldung außerhalb von ServerDesk in Windows gezielt wechseln. ServerDesk trennt dafür keine vorhandenen Netzlaufwerke. Für einen auf dieser Freigabe liegenden Workspace muss die Betriebssystem-Anmeldung weiterhin schon vor dessen Entsperren bestehen.

NFS wird als Dienst erkannt; Exportlisten werden nicht automatisch ausgelesen. Den benötigten Export im Betriebssystem einbinden und anschließend **Eingebundenen Ordner öffnen** wählen. Windows benötigt einen geeigneten NFS-Client; macOS besitzt NFS-Unterstützung. Für einen gemeinsamen Workspace über NFS zuvor Sperrverhalten, Zugriffsrechte und Umbenennen auf dem eigenen Server prüfen.

NFS verwendet die Identität und Anmeldeart des Betriebssystem-Mounts, etwa passende UID/GID-Zuordnung oder Kerberos. Eine SMB-Passwortanmeldung wird nicht auf NFS übertragen. Server/Export und der jeweilige lokale Mountpfad werden in der Workspace-Zuordnung getrennt dargestellt und auf dem Gerät gespeichert.

Weiter: [Arbeitsbereiche & Tabs](Arbeitsbereiche-und-Tabs) · [Zugangstresor](Zugangstresor) · [Cloud & Netzwerk](Cloud-und-Netzwerk)

Technische Grundlagen: [Dateisystemüberwachung](https://learn.microsoft.com/en-us/dotnet/api/system.io.filesystemwatcher?view=net-10.0), [SMB auf dem Mac verbinden](https://support.apple.com/guide/mac-help/connect-to-a-windows-computer-from-a-mac-mchlp1660/mac), [SMB-Verhandlung](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/e14db7ff-763a-4263-8b10-0c3944f52fc5), [RPC](https://www.rfc-editor.org/rfc/rfc5531.html).

Ab Beta 23 werden SMB-/NFS-Netzlaufwerke ausschließlich unter **Speicher → Netzlaufwerke** und unter **Einstellungen → Speicher & Cloud → Netzlaufwerke** angezeigt. Zugehörige Betriebssystem-Laufwerke werden mit dem gespeicherten Profil zusammengeführt. Rechtsklick bietet Öffnen, Zugriff trennen, Bearbeiten, automatisches Verbinden, Adresse kopieren und Entfernen. Eine reine Systemeinbindung lässt sich dort als verwaltetes Netzlaufwerk einrichten.
