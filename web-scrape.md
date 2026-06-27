# /web-scrape

Analysiere eine Website vollständig und baue ein modernes responsives Redesign als lokale HTML/CSS-Dateien.

## Ablauf

### 0. URL erfragen
Falls keine URL als Argument übergeben wurde, frage den Nutzer zuerst:
> „Bitte gib die URL der Website ein, die analysiert werden soll."
Warte auf die Antwort, bevor du weitermachst.

### 1. Projektverzeichnis anlegen
Leite aus der Domain einen Verzeichnisnamen ab (z. B. `canicavalli` aus `canicavalli-tierphysio.de`). Erstelle das Verzeichnis plattformübergreifend über das Bash-Tool mit `mkdir -p <name>` — das funktioniert auf macOS/Linux direkt und auf Windows über Git Bash. Alle nachfolgenden Dateien werden mit absoluten Pfaden in dieses Verzeichnis geschrieben (Write/Edit-Tools statt Shell-Redirection).

### 2. Navigationsstruktur ermitteln
Fetch die URL. Extrahiere alle `href`-Links aus dem Navigationsmenü – insbesondere die exakten Pfade (z. B. `./html/leistungen.html`). Nicht raten – die Links aus dem HTML-Quelltext lesen.

### 3. Alle Unterseiten fetchen (parallel)
Fetch alle relevanten Unterseiten parallel:
- Hauptseite (Willkommen / Intro)
- Leistungen / Services
- Preisliste / Pricing
- Kontakt / Adresse
- Impressum, Datenschutz (für Footer-Links)

Für jede Seite: **alle Texte verbatim extrahieren** – Überschriften, Fließtext, Listen, Tabellen, Kontaktdaten, Preise, Öffnungszeiten.

### 4. CLAUDE.md schreiben
Schreibe `CLAUDE.md` im Projektverzeichnis mit:
- Live-URL
- Wer der Betreiber ist und was er anbietet
- Kontaktdaten
- Navigationsstruktur
- **Was zu tun ist** (keine Problemliste – nur Aufgaben formulieren)

### 5. Redesign bauen
Rufe `/frontend-design` auf, dann baue `index.html` und `styles.css` als eigenständige lokale Dateien:

- **Single-Page** mit Anker-Navigation (alle Inhalte in Sektionen)
- **Mobile-first**, vollständig responsive (Breakpoints: 960px, 640px)
- **Google Fonts** per `<link>` im `<head>` einbinden
- **Hamburger-Menü** für Mobile (reines JS, kein Framework)
- Alle originalen Inhalte und Texte übernehmen
- Kein table-Layout, keine spacer GIFs, kein Flash

Designentscheidungen direkt aus dem Sujet ableiten – nicht aus generischen Templates. Signaturelement wählen, das zur Identität des Betreibers passt.

## Eingabe

URL als Argument (optional — wird sonst interaktiv erfragt):
```
/web-scrape https://example.de/index.html
```

## Ausgabe

```
canicavalli/          ← aus Domain abgeleitet, per mkdir erstellt
├── index.html        ← komplette Single-Page-Site
├── styles.css        ← alle Styles
└── CLAUDE.md         ← Projektdokumentation
```

## Hinweise

- Unterseiten-URLs aus dem HTML lesen, nicht erraten (häufig in Unterordnern wie `/html/`)
- Ist eine Unterseite 404, andere URL-Muster versuchen
- Google+, veraltete Social-Buttons und QR-Codes auf defekte mobile Seiten weglassen
- `prefers-reduced-motion` für Animationen respektieren
- Verzeichnis immer per `mkdir -p` über das Bash-Tool anlegen — niemals per PowerShell `New-Item` oder Shell-Redirection, damit der Skill auf beiden Plattformen läuft
- Dateipfade beim Schreiben immer absolut angeben (aktuelles Arbeitsverzeichnis + Projektordner + Dateiname)
