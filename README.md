# Regionen & Kantone – Unterseite für besttaxiservice.ch

Statische Seite, gebaut auf dem Design-System der bestehenden Website.
Ziel-Datei im Live-System: `/regionen/` (also `https://besttaxiservice.ch/regionen/`).

## Inhalt des Ordners

```
index.html              die ganze Seite (CSS und JS inline, keine Build-Tools)
assets/brand/Logo.png   Logo, direkt von der Website geladen
assets/img/*.webp       alle Bilder, bereits für Web optimiert
```

`index.html` lässt sich lokal doppelklicken und im Browser öffnen.
Die Navigation zeigt auf absolute Pfade (`/#services`, `/preise-flughafentransfer/` usw.),
deshalb funktionieren diese Links erst, wenn die Seite auf der Domain liegt.

## Design-System: woher die Werte kommen

Alle Werte sind aus dem Live-CSS der Website (`/assets/index-DpzrvZ6U.css`) und den
React-Komponenten (Header, Footer, Sticky-Icons) übernommen, nicht geschätzt:

| Token | Wert |
|---|---|
| Hintergrund | `#050505`, Karten `#121212`, Sekundär `#0d0d0d` |
| Gold | `#C9A227`, hell `#F4D06F`, Verlauf `linear-gradient(90deg,#C9A227,#F4D06F)` |
| Linien | `rgba(255,255,255,.10)` und `.055` |
| Schriften | Cormorant Garamond (Serif), Plus Jakarta Sans (Text), Space Grotesk (Zahlen) |
| Container | max. 1280 px, seitlich 16 / 24 / 32 px |
| Buttons | eckig, Grossbuchstaben, 10–11 px, Letter-Spacing, Goldverlauf |

Header, Sticky-Icons (Telefon + WhatsApp unten rechts) und Footer sind Nachbauten der
bestehenden Komponenten, inklusive Scroll-Zustand des Headers, Mobile-Menü und
Sprachumschalter DE/EN.

## Was auf der Seite passiert

1. **Hero** – Ganzbild, Claim «Die Schweiz, Region für Region.», vier Kennzahlen, Laufband mit Orten.
2. **Acht Regionen** – Zeilenliste mit Nummer, Kanton, Orten und Festpreis; auf dem Desktop
   fährt beim Überfahren ein Bild mit (Desktop ab 1024 px, auf Touch-Geräten nicht).
3. **Drei Korridore** – Flughafen → Stadt, Luzern, St. Moritz, als Karten mit Fahrzeit und Preis.
   Auf dem Handy horizontal wischbar.
4. **Kanton für Kanton** – alle 26 Kantone; fünf mit täglichem Service markiert.
5. **Orte & Preise** – 24 echte Festpreise ab Flughafen Zürich.
6. **Abschluss + Footer** – Footer identisch zur Website, mit neuem Link «REGIONEN».

Bewegung: Reveal beim Scrollen, Bildzoom bei Hover, Marquee, Zähler-Balken. Alles respektiert
`prefers-reduced-motion`.

## Preise

Alle Preise stammen aus den Tarifdaten der Website (Flughafentransfer ab ZRH, Taxi bis
3 Personen). Knonaueramt hat auf der Website keinen veröffentlichten Preis, dort steht
deshalb «auf Anfrage». Vor dem Livegang bitte gegen die aktuelle Preisliste prüfen.

## Bilder

- **Unsplash** (Unsplash License, kommerziell frei, keine Namensnennung nötig):
  Hero, Zürich, Luzern, St. Moritz/Engadin, Zug, Davos, Flughafen-Interieur.
- **Wikimedia Commons** (CC BY-SA, Namensnennung nötig): Winterthur, Glattbrugg/Opfikon,
  Pfäffikon/Seedamm, Affoltern am Albis.

Vor dem Livegang entweder die vier Commons-Bilder durch eigene oder lizenzierte Fotos
ersetzen oder die Urheber korrekt in einem Bildnachweis nennen. Die Dateinamen der
Commons-Bilder stehen in `tools`-Notizen beim Erstellen; im Zweifel neu lizenzieren.

## Einbau in die bestehende React-App

1. Seite als Route `/regionen` anlegen (React Router) oder `index.html` als statische
   Datei nach `public/regionen/index.html` legen. Die zweite Variante braucht keinen
   Eingriff in den Build.
2. Header/Footer der App rendern bereits global; für die statische Variante sind sie
   in `index.html` enthalten. Für die React-Variante den Inhalt von `<main>` übernehmen
   und `<header>`, `<footer>` und `.sticky` weglassen.
3. Footer-Link ergänzen: in `Footer-DGl7L4Kq.js` bzw. der Footer-Komponente in der
   Quellcode-Version einen Link `Regionen → /regionen/` in die untere Zeile aufnehmen
   (zwischen «Preise» und «Alle Orte A–Z»).
4. `sitemap.xml` und interne Verlinkung ergänzen.
