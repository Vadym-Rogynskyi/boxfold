# Boxfold

Enter the size of anything and get a printable cut-and-fold box template at true scale, with a folding 3D preview.

**Live site:** https://vadym-rogynskyi.github.io/boxfold/

![Screenshot of Boxfold](cover.jpg)

## What it does

- Four box styles with correct glue tabs and flaps
- True-scale SVG download for printing or a cutting machine
- Folding preview that opens and closes the box
- Paper fit check for Letter, A4 and larger sheets
- Material thickness allowance

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
