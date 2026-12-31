# NIVO — Gelateria artigianale

Sito vetrina statico, minimale e senza dipendenze per una gelateria artigianale.

## Caratteristiche

- Solo HTML, CSS e JavaScript: nessun framework, nessuna build, nessuna richiesta esterna.
- Font di sistema, SVG inline, animazioni solo su `transform`/`opacity` per una resa immediata.
- Responsive, accessibile (skip link, focus visibile, `prefers-reduced-motion`, menu con ARIA).
- Contenuti, gusti, orari, indirizzo e contatti sono segnaposto: modificabili in `index.html`.

## Struttura

- `index.html` — contenuti e sezioni
- `styles.css` — stile e variabili colore in `:root`
- `app.js` — menu mobile, reveal allo scroll, anno nel footer
- `favicon.svg` — icona

## Sviluppo

Aprire `index.html` nel browser oppure servire la cartella:

```powershell
npx serve .
```

## Pubblicazione

Il sito è pronto per GitHub Pages: Settings → Pages → Deploy from branch → `main` / `/ (root)`.
