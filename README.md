# heise online Plugin für CrossPoint Reader

Dieses Plugin bringt den **heise online Newsticker** und Fachmagazine (**Security**, **c't**, **iX**) direkt auf deinen CrossPoint E-Reader.

Artikel werden ohne Werbung, Tracker oder störende Navigationselemente als saubere **Markdown-Dateien (`.md`)** abgespeichert und können offline gelesen werden.

---

## Features

* **Zero Setup für Nutzer:** Kein Login, kein API-Schlüssel und kein eigener Server nötig – die Artikellisten werden fertig über das öffentliche Gateway `digitalpatrick.de` bezogen.
* **On-Reader Katalog (`device.json`):** Direktes Stöbern und Herunterladen auf dem E-Ink-Bildschirm.
* **Formatierte Markdown-Texte:** Überschriften, Hervorhebungen und Absätze bleiben erhalten und werden vom CrossPoint-Reader nativ gerendert.
* **Werbe- & Boilerplate-Filter:** Automatische Extraktion des eigentlichen Artikelinhalts via Jina Reader (`r.jina.ai`).
* **5 Kategorien zur Auswahl:**
  * Top-News
  * Alle News (Newsticker)
  * Security (heise Security)
  * c't Magazin
  * iX Magazin
* **Paywall-Hinweis:** Artikel mit Bezahlschranke sind im Titel durch `heise+ |` gekennzeichnet.

---

## Installation

### Manuell via MicroSD-Karte (Lokales Testen)

1. Kopiere den gesamten Ordner `heise.crosspoint-plugin` auf deine MicroSD-Karte nach:
   ```text
   /.crosspoint/plugins/heise/
   ```
   *(alternativ nach `/plugins/heise/`)*
2. Starte den Reader neu oder trenne die USB-Verbindung.
3. Öffne auf dem Reader: **Home > Plugins > heise online**.

### Automatisch via CrossPoint Plugin Hub

Sobald dieses Repository auf GitHub veröffentlicht ist:
1. Setze das GitHub-Repository-Topic: `crosspoint-plugin`
2. Erstelle ein GitHub-Release mit dem Tag `v1.0.4` (passend zu `manifest.json -> version` und `device.json -> version`).
3. Der Plugin-Hub-Crawler entdeckt das Repository automatisch und nimmt es in den Community-Katalog auf.

---

## Ordnerstruktur

```text
reader-plugin/
├── README.md                      # Diese Entwickler-Dokumentation
├── LICENSE                        # MIT-Lizenz
├── .gitignore
└── heise.crosspoint-plugin/       # Der installierbare CrossPoint-Payload
    ├── manifest.json              # Metadaten & Dateiliste für CrossPoint
    ├── device.json                # On-Reader Katalog & Download-Regeln
    ├── README.md                  # Kompaktes Text-Manual für den E-Reader
    └── DETAILS.md                 # Detailseite für das Plugin Hub
```

---

## Datenschutz & verwendete Dienste

* **Artikellisten:** Werden über das eigene Gateway auf `digitalpatrick.de` aus den offiziellen Heise-Atom-Feeds (`heise.de/rss/...`) bezogen und für 5 Minuten zwischengespeichert.
* **Artikel-Volltext:** Beim Tippen auf einen Artikel wird die Artikel-URL an `r.jina.ai` gesendet. Der Dienst parst das HTML, entfernt Navigations- und Werbeelemente und liefert sauberes Markdown zurück.

---

## Lizenz

MIT License
