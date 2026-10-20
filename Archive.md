# Archive erstellen und entpacken

Archivaktionen stehen im Dateikontextmenü zur Verfügung. Sie werden in dieser Beta lokal ausgeführt. Entfernte Dateien zuerst in einen lokalen Bereich übertragen; das Ergebnis anschließend bei Bedarf wieder hochladen.

## Erstellen

Dateien oder Ordner markieren und **Archiv erstellen** wählen:

| Format | Inhalt |
| --- | --- |
| ZIP | Mehrere Dateien und Verzeichnisse, komprimiert |
| TAR | Mehrere Dateien und Verzeichnisse, ohne zusätzliche Kompression |
| TAR.GZ | TAR mit GZip-Kompression |
| GZ | Genau eine Datei |

Einen neuen Archivnamen wählen. Bestehende Dateien werden nicht überschrieben. Das Archiv darf nicht innerhalb seines eigenen Quellordners entstehen. Leere Verzeichnisse werden bei ZIP/TAR erhalten. Symbolische Links werden nicht in Archive aufgenommen.

GZip allein ist kein Mehrdatei-Container. Für einen Ordner TAR.GZ oder ZIP wählen. RAR, 7z und verschlüsselte Archive sind aktuell nicht implementiert.

## Entpacken

Ein Archiv markieren und **Hier in neuen Ordner entpacken …** wählen. Unterstützt sind ZIP, TAR, TAR.GZ, TGZ und GZ. Einen neuen Zielordner angeben. Die App entpackt zunächst in einen eigenen temporären Unterordner und gibt das Ergebnis erst nach erfolgreichem Abschluss unter dem Zielnamen frei.

Pfadtraversalen, absolute Pfade, symbolische Links und nicht unterstützte Spezialdateien werden zurückgewiesen. Bestehende Zielordner werden nicht zusammengeführt. Ein kurzzeitiger Windows-Dateizugriff durch Scanner wird bei der abschließenden Ordnerfreigabe begrenzt erneut versucht. Dauerhafte Fehler bleiben sichtbar.

Die Größe des entpackten Inhalts kann deutlich über der Archivgröße liegen. Für die Beta gibt es noch keinen Fortschrittsdialog mit frei konfigurierbaren Größen-/Eintragsgrenzen. Aktivitätsanzeige und Fehlerdialog geben den Status aus. Bei vertraulichen Serverdateien auch lokale Kopien und Caches berücksichtigen.
