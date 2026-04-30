# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static website for the fictional **Waldbühne Silberbach** open-air theater, published via GitHub Pages. No build step —
the site is plain HTML + CSS served directly from the repository root.

## Deployment

GitHub Pages serves `index.html` from the `main` branch root. To publish: *Settings → Pages → Source: Deploy from a
branch → main / (root)*.

## Web Component: Radroutenplaner

The "Anfahrt" section embeds the Radroutenplaner Deutschland as a web component. The integration requires three things:

1. **Stylesheet** loaded in `<head>`:
   ```html
   <link rel="stylesheet" href="https://radroutenplaner.qa.roads.software/route-planner/rrpd-widget.css">
   ```

   Load this after the host page stylesheet to reduce CSS override issues from broad global selectors.

2. **Widget script** loaded in `<head>`:
   ```html
   <script src="https://radroutenplaner.qa.roads.software/route-planner/rrpd-widget.js"></script>
   ```

3. **Custom element** placed in the HTML:
   ```html
   <rrpd-routenplaner-widget
     height="650px"
     start="7.8419,47.9978"
     destination="7.9623,48.0911"
     routing-profile="d-route"
     sync-url-params="false"
     lang="de"
   ></rrpd-routenplaner-widget>
   ```

`asset-base-url` and `api-base-url` are no longer part of the public widget API. The widget resolves both asset base and
API base from the loaded script URL.

`routing-profile` supports only `d-route` and `avoid-steep-slopes`. Omitting it keeps normal routing.
