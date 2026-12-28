# Bibliothek · Design-Regale

Ein ruhiges, persönliches Bücherregal im Design bekannter **Design-Klassiker** für alle Bücher, die du gelesen hast – ganz ohne Leseziele, Minuten-Tracker, Streaks oder Bewertungen.

**Live Web-App:** https://k1n95m4n.github.io/usm-bibliothek/

---

## Was die App kann

- **5 Design-Regale mit Galerie-Vorschau:** Wähle getrennt für Hauptregal und Merkliste zwischen **USM Haller** (8 RAL-Farben), **Tylko** (Birken-Multiplex-Kanten & 7 Mattlacke), **Nils Holger Moormann FNP** (offene Rückwand & Alu-Flachschienen), **Vitsœ Regalsystem 606** (schwebende Wandmontage mit Alu-E-Profilen) und **stocubo** (gestapelte Einzelwürfel mit Doppelfuge) – inkl. interaktiver Vorschaukarten und gemerkter Lieblings-Ausführung je System.
- **6 Architektur-Wandfarben:** *Galerieweiß*, *Warmgrau*, *Sichtbeton*, *Atelier-Salbei*, *Sandstein* und *Dunkler Salon* – bei dunkler Wand passen sich Header, Kontraste und Fach-Überschriften offener Regale automatisch an.
- **Buchrücken & Frontal-Präsentation:** Bücher stehen standardmäßig mit realistischen Buchrücken (Höhe & Dicke nach Seitenzahl, Rückenfarbe automatisch aus dem Cover abgeleitet) im Fach. Lieblingsbücher oder besonders schöne Ausgaben lassen sich mit einem Klick **frontal mit Cover** ins Regal stellen.
- **Gelesen & Merkliste:** Über den dezenten Reiter im Header wechselst du zwischen deiner gelesenen Bibliothek und einem separaten, kompakten Beistell-Regal für Bücher, die du noch lesen möchtest – mit eigenem Regalsystem, eigenem Finish und 1-Klick-Übernahme („Als gelesen übernehmen“) direkt ins passende Genre-Fach.
- **Automatische Buch- & Genre-Erkennung:** Suche nach Titel, Autor:in oder ISBN (über **lobid.org / Deutsche Nationalbibliothek**, Google Books & Open Library inkl. DNB-Buchcovern und **Smartphone-ISBN-Barcode-Scanner**) sowie automatische Zuordnung in kuratierte deutsche Genres.
- **Drei Regal-Ansichten:** Automatisch nach **Genre** in eigenen Fächern, **Chronologisch** nach Lesejahr oder als **Freies Regal** (inkl. Drag & Drop).
- **100 % lokal & privat:** Läuft als einzelne eigenständige `index.html`. Deine Bücher und Regal-Einstellungen werden ausschließlich lokal im Browser (`IndexedDB`) gespeichert – kein Account, kein Server, kein Tracking. Über **JSON-Export & -Import** kannst du deine Bibliothek jederzeit sichern oder übertragen (vollständig rückwärtskompatibel mit älteren Backups).

## Als Web-App speichern

- **iPhone / iPad (Safari):** Live-URL öffnen → Teilen-Symbol → *„Zum Home-Bildschirm“*.
- **Android (Chrome):** Live-URL öffnen → Menü → *„App installieren“* / *„Zum Startbildschirm hinzufügen“*.
- **Lokal offline:** Einfach die [`index.html`](./index.html) herunterladen und direkt im Browser öffnen. *(Hinweis: Für den Kamera-ISBN-Scanner ist HTTPS über GitHub Pages erforderlich.)*
