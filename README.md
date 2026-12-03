# Frost Folder

Put any artwork inside a frosted plastic folder and download it as a PNG, JPG or WebP mockup.

- Upload, drop or paste an image; drag the preview to move it.
- Pick the plastic colour, frost, density, edge light and grain.
- Optional cover text and a logo printed sharp on top.
- Export at 1×, 2× or 3×, with an optional transparent background.

Everything renders in the browser on a `<canvas>`; images never leave the visitor's computer.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `lightmap.png` | The light that glows through the plastic, sampled from the reference photo |

## Run it locally

The light map has to be served over http (browsers block canvas reads from `file://`):

```bash
npx serve .
```

Then open the address it prints.

## Deploy

It's a static site with no build step. On Vercel, import the repository and keep the defaults
(Framework preset: **Other**, no build command, output directory: the repository root).
