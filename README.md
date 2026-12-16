# Homepage Schmal Unternehmensberatung

Website von [schmal-unternehmensberatung.de](https://schmal-unternehmensberatung.de), gebaut mit
[Astro](https://astro.build). Dieses Repo ist öffentlich und enthält nur Website-Code.
Das Design-System steht in `DESIGN.md`.

## Lokal starten

```bash
npm install
npm run dev      # Entwicklung auf http://localhost:4321
npm run build    # statische Seite nach dist/
```

## Inhalte pflegen

| Was | Wo |
|---|---|
| Firmendaten und Links (Formulare, Terminbuchung, Profile) | `src/config/site.ts` |
| Texte der Startseite (je Sektion) | `src/components/sections/*.astro` |
| FAQ | `src/content/faq/*.md` (eine Datei pro Frage) |
| Blogartikel | `src/content/blog/*.md`, Vorlage in `README.txt` |
| Google-Bewertungen | `src/data/bewertungen.ts` (leer = Sektion ausgeblendet) |
| Impressum, Datenschutz | `src/content/rechtliches/*.md` |
| Fotos | `assets/` (werden beim Build als AVIF/WebP optimiert) |
| Infos für KI-Suchmaschinen | `public/llms.txt` |

Die Anfrage-Buttons führen auf eigene Seiten mit eingebettetem Jotform-Formular
(Vorlage `src/layouts/Formular.astro`). URL-Parameter wie `?quelle=linkedin` werden an das
Formular durchgereicht.

## Veröffentlichen

`.github/workflows/deploy.yml` baut die Seite bei jedem Push auf `main`, veröffentlicht sie über
GitHub Pages (Settings → Pages → Source: **GitHub Actions**) und meldet danach alle URLs aus der
Sitemap über IndexNow an Bing.

Ohne eigene Domain liegt die Seite unter
`https://esunternehmensberatung.github.io/schmal-unternehmensberatung-homepage/`, der Workflow
setzt die Pfade automatisch passend. Mit der Domain `schmal-unternehmensberatung.de`
(Settings → Pages → Custom domain) stimmen die Pfade beim nächsten Deploy automatisch.
