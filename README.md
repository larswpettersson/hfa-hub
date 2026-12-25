# HFA Hub

Start page for the HFA tools (Human Factors Analysis): one page that lists the tools and opens them.

| Tool | Opens |
|---|---|
| HTA | `../hfa-hta/HTA.html` · one-file version `../hfa-hta/hta_offline.html` |
| Bowtie | `../hfa-bowtie/Bowtie.html` · one-file version `../hfa-bowtie/Bowtie_offline.html` |
| STPA Workbench | `../hfa-stpa/workbench/index.html` · one-file version `../hfa-stpa/workbench/stpa_offline.html` |
| FETA | `../hfa-feta/FETA.html` · one-file version `../hfa-feta/FETA_offline.html` |
| RBD | Listed, not runnable yet |

## Run it

Open `index.html` in a browser. There is nothing to install or build, and the page makes no requests to the network.

The links are relative, so they work in two places:

- **GitHub Pages:** `https://larswpettersson.github.io/hfa-hub/` next to the tools' own Pages sites.
- **Locally and air-gapped (`file://`):** with the tool repositories in folders next to this one (`hfa-hub/`, `hfa-hta/`, `hfa-bowtie/`, `hfa-stpa/`, `hfa-feta/`).

## Design

The page follows the design principles of the HFA family, [hfa-ds/docs/designprinciper.md](https://github.com/larswpettersson/hfa-ds/blob/main/docs/designprinciper.md) ([English](https://github.com/larswpettersson/hfa-ds/blob/main/docs/design-principles.md)):

The hub's own design, and its planned extension with projects and a source library, are in [hfa-ds/docs/design-hub.md](https://github.com/larswpettersson/hfa-ds/blob/main/docs/design-hub.md) ([English](https://github.com/larswpettersson/hfa-ds/blob/main/docs/design-hub.en.md)).

| Principle | In the hub |
|---|---|
| 1.2 Simple, one file, no build step | `index.html` holds the markup, the CSS and a few lines of script for the theme. |
| 2 Typography | `"Open Sans", Arial, sans-serif` by name only; sizes 12, 14, 16 and 20 px; weights 400 and 700; no italics or underlines. |
| 3.3 Surface layers | The page is `background.base`; the title bar and the tool cards are `background.elevated` with a 1 px border. |
| 4.9 Pill | The status of each tool is a Pill, and its text says the same as its colour. |
| 4.10 Title bar | The app name with a square in `brand.primary` at the left, the Theme switch (44 × 24, `role="switch"`, *Dark theme*) at the far right. |
| 5.3 Indication | A card under the mouse gets `shadow.hovered`; a card with keyboard focus gets `shadow.selected`. |

**Deviation from 4.10:** the title bar has no *New*, *Open…*, *Save…*, *Undo*, *Settings…* or *?*. The hub has no document to create, open, save or undo, so the buttons would do nothing (1.2, point 1: every function must justify its place).

The colours are copies of `tokens.json` in [hfa-ds](https://github.com/larswpettersson/hfa-ds), entered by hand in `:root` as in the other tools. When a token changes there, change it here too.

The only thing the page stores is the chosen theme (`localStorage`, key `hfa-hub:theme`).

## Tests

The shared Playwright tests live in hfa-ds (`npm test` there), which opens this page from `file://` as `hfa-hub/index.html` in the workspace.

## Licence

See [LICENSE](LICENSE).
