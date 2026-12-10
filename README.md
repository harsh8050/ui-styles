# UI Styles

A collection of UI design styles, each as a standalone HTML/CSS page you can open in a browser — no build step, no framework.

Reference: the style demos on [uistyleguide.com](https://www.uistyleguide.com/#styles).

## Structure

```
ui-styles/
├── index.html                 # gallery of every style (live previews)
├── shared/
│   └── base.css               # reset + defaults shared by all styles
└── styles/
    ├── 01-minimalism-swiss-style/
    │   ├── index.html         # the full demo page
    │   └── style.css          # only the CSS this style needs
    ├── 02-neumorphism/
    └── 03-glassmorphism/
```

Each style folder is self-contained apart from `shared/base.css`. Folders are numbered in the same order as the reference site.

## Styles

| # | Style | Category | Page |
|---|-------|----------|------|
| 01 | Minimalism & Swiss Style | Modern SaaS | [open](styles/01-minimalism-swiss-style/index.html) |
| 02 | Neumorphism | Modern SaaS | [open](styles/02-neumorphism/index.html) |
| 03 | Glassmorphism | Modern SaaS | [open](styles/03-glassmorphism/index.html) |

## View locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

With GitHub Pages enabled on the repo, the gallery is available at `https://<user>.github.io/ui-styles/`.
