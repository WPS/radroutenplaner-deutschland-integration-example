# Radroutenplaner-Deutschland Beispielintegration

Statische Website einer fiktiven Waldbühne, die als Beispiel für die Einbindung des **Radroutenplaner Deutschland** als
Web Component dient.

## Lokale Entwicklung

```bash
npm start
```

Die Seite ist anschließend unter `http://localhost:3000` erreichbar.

## Veröffentlichung via GitHub Pages

*Settings → Pages → Source: Deploy from a branch → `main` / (root)*

---

## Web Component: Radroutenplaner Deutschland

Zum Einbinden werden nur Stylesheet, Widget-Script und das Custom Element benoetigt:

```html

<link rel="stylesheet" href="https://radroutenplaner-deutschland.de/route-planner/rrpd-widget.css">
<script src="https://radroutenplaner-deutschland.de/route-planner/rrpd-widget.js"></script>

<rrpd-routenplaner-widget
        height="650px"
        start="7.8419,47.9978"
        destination="7.9623,48.0911"
        routing-profile="d-route"
        sync-url-params="false"
        lang="de"
></rrpd-routenplaner-widget>
```

### Attribute

| Attribut          | Pflicht | Beschreibung                                                                                           |
|-------------------|---------|--------------------------------------------------------------------------------------------------------|
| `height`          | nein    | Höhe des Widgets als CSS-Wert (z.B. `650px` oder `70vh`)                                               |
| `start`           | nein    | Startpunkt als Freitext (z.B. `Freiburg Hauptbahnhof`) oder als `lon,lat`-Koordinate                   |
| `destination`     | nein    | Zielpunkt als Freitext oder als `lon,lat`-Koordinate                                                   |
| `routing-profile` | nein    | Routing-Profil. Aktuell unterstuetzt: `d-route`, `avoid-steep-slopes` (ohne Angabe: normales Routing). |
| `sync-url-params` | nein    | URL-Synchronisierung aktivieren/deaktivieren. Für stabile Host-URLs auf `false` setzen                 |
| `lang`            | nein    | Sprache der Benutzeroberfläche. Aktuell unterstützt: `de`                                              |
