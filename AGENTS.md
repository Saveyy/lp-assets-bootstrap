# lp-assets-bootstrap

This repository provides starter templates, styles and options for Aptoma DrEdition LayoutPreview.

## Where changes belong

| Change | Repository |
| --- | --- |
| Print folios, running headers and section markers | [folio-nordjyske](https://github.com/aptoma-ext/folio-nordjyske) |
| Generic LayoutPreview starter components, tools and options | This repository |
| Nordjyske print article templates, bylines, typography and layout rules | [lp-assets-nordjyske](https://github.com/aptoma-ext/lp-assets-nordjyske) |
| Print front-page mastheads, edition details and section or publication styles | [pfp-assets-nordjyske](https://github.com/aptoma-ext/pfp-assets-nordjyske) |
| Sphynx digital front-page teasers, typography and responsive layout | [front-page-assets-nordjyske](https://github.com/aptoma-ext/front-page-assets-nordjyske) |

## Working here

- Start at [config.yml](config.yml) for Asset Builder settings and the YAML files it imports. Edit component markup and styles under [templates/components/](templates/components/) and reusable Sass mixins and their options under [tools/](tools/).
- [stylesheets/styles.scss](stylesheets/styles.scss) assembles the base layout, themes and components. Keep base selectors low-specificity and keep option definitions aligned with the styles that consume them.
- Use `npm run build` and `npm run live-reload` with the DrEdition CLI's `broadcast` configuration. See [README.md](README.md) for the CSS hierarchy and font setup.
