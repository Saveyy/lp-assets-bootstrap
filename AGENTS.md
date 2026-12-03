# lp-assets-bootstrap

This repository provides starter templates, styles and options for Aptoma DrEdition LayoutPreview.


## Working here

- Start at [config.yml](config.yml) for Asset Builder settings and the YAML files it imports. Edit component markup and styles under [templates/components/](templates/components/) and reusable Sass mixins and their options under [tools/](tools/).
- [stylesheets/styles.scss](stylesheets/styles.scss) assembles the base layout, themes and components. Keep base selectors low-specificity and keep option definitions aligned with the styles that consume them.
- Use `npm run build` and `npm run live-reload` with the DrEdition CLI's `broadcast` configuration. See [README.md](README.md) for the CSS hierarchy and font setup.
