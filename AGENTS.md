# Repository guide

This is a Hugo site. Run `hugo server` for local development and `hugo` for a production build. Do not edit generated pages under `public/`; change the Hugo content, layouts, assets, or configuration that generate them.

## Site structure

- `content/`: pages, articles, projects and the German finance introduction.
- `layouts/`: Hugo templates and shared partials; `layouts/finance-intro/` contains the finance layouts.
- `assets/css/base.css`: shared theme tokens, typography, navigation and footer.
- `assets/css/main.css`: homepage, archives, articles, projects and reference tables.
- `assets/css/finance.css`: finance-specific layouts; use shared design tokens rather than redefining them.
- `assets/js/`: site JavaScript.
- `layouts/partials/icon.html`: shared inline icons.
- `static/`: files copied to the site unchanged, including favicon artwork and raster exports.

## Design and asset conventions

Keep the existing design system: locally hosted Instrument Serif for homepage and main page titles, system sans-serif for body text and section headings, neutral surfaces, rounded cards, and automatic light/dark modes. There are no frontend build dependencies.

`static/icon.svg` is the favicon and personal-site header mark. Its letterform is outlined from Instrument Serif; colors follow light and dark preferences. When replacing the artwork, regenerate the PNG and ICO exports and update the `v=2` icon URL revision in the header, head links, and web manifest so browsers fetch the new artwork. The Apple touch icon needs an opaque dark background. Regenerate exports with ImageMagick:

```sh
magick -background none -density 1536 static/icon.svg -resize 1024x1024 \
  -depth 8 -strip /tmp/riesinger-icon-master.png
for size in 16 32; do
  magick /tmp/riesinger-icon-master.png -resize "${size}x${size}" "static/favicon-${size}x${size}.png"
done
for size in 192 512; do
  magick /tmp/riesinger-icon-master.png -resize "${size}x${size}" "static/android-chrome-${size}x${size}.png"
done
magick /tmp/riesinger-icon-master.png -resize 180x180 -background '#171717' \
  -alpha remove -alpha off static/apple-touch-icon.png
magick /tmp/riesinger-icon-master.png -define icon:auto-resize=48,32,16 static/favicon.ico
```

The tag filter progressively enhances the main archive; keep all entries visible without JavaScript. Wide reference pages use `wide: true` in front matter.

## Page transitions

Same-origin navigation uses native CSS View Transitions from `assets/css/base.css`. The header stays steady while page content fades. Writing, project and investment titles marked `data-transition-title` move into the destination `main h1` over 320 ms; remaining content fades in over 180 ms.

`assets/js/page-transitions.js` pairs the selected title through native `pageswap` and `pagereveal` events. It must remain a classic script loaded in the document head before first render: do not add `async`, `defer` or `type="module"`. It passes an ephemeral source/destination URL pair through session storage, consumes it on arrival, then clears temporary transition names. Keep new card title markers inside their destination links. Respect reduced-motion preferences. Navigation must continue to work without JavaScript, browser APIs or session storage; same-page anchors and links opened in a new tab retain native behavior.

## Finance introduction

The German learning area starts at `/finance-intro/` and does not require JavaScript. Layouts are in `layouts/finance-intro/`; content is in `content/finance-intro/`.

Each investment page defines `category` (`classic` or `market`), `weight`, `label`, `summary`, `benefit`, and `drawback` for the overview; `benefits` and `drawbacks` supply the detail lists. Concise `risk` and `expectedReturn` values appear in both views. `riskDetail` and `returnDetail` explain assumptions and limitations on the detail page. The overview cards and related-topic links are generated from the content pages. The glossary uses `category: glossary` and its explicit heading anchors to generate the term navigation.

Keep explanations concise, cite authoritative sources, and link unfamiliar terms to their explicit anchors in `glossar.md`. Clearly label return examples and projections. State the source and observation date for market rates, and give the calculation basis when one return figure would mislead. These figures are estimates, not guarantees.
