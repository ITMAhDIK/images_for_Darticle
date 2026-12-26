# Darticle brand assets

- logos/primary: the main logo (the symbol is the D).
- logos/horizontal: horizontal lockup (same artwork as primary) and plain-D wordmark.
- logos/vertical, logos/symbol: stacked lockup and Quoted D.
- logos/monochrome: solid black and solid white.
- `light-bg` / `dark-bg` name the background the file goes ON. Logo files are transparent.
- guidelines/logo-usage.pdf: rules. EPS and PDF files are vector, RGB (no CMYK or Pantone values yet).

Colours: #0B1120 navy, #6D28D9 violet, #8B5CF6 iris (dark grounds), #F6F4EF paper, #FFFFFF, #000000.

## Favicons (copy the files in favicon/ to your site root)

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```
favicon.* have rounded transparent corners; Apple and Android icons are opaque by design.
favicon/transparent holds the symbol with no tile.

## Loader

```html
<img src="/loaders/loader.svg" width="48" height="48" alt="Loading">
```
Use loader-dark.svg on dark grounds. Reduced motion is handled inside the SVG.
loader.gif and loader-preview.mp4 are on Paper (not transparent). The GIF ignores reduced-motion settings; swap in loader-static.svg.

## v2
The quote over the i is centred on the i stem (x=282 in logo units). Replace all v1 files. guidelines/brand-presentation.pdf is the updated presentation.
