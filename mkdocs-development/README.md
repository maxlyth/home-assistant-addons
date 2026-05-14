# MkDocs — Development

A pre-pointed instance of the [mkdocs](../mkdocs/) addon scoped to
`/homeassistant/documentation/development`. Renders that sub-vault as its
own HA sidebar panel.

Same image as the base mkdocs addon; only the addon's `vault_path` option
default differs. Install both side-by-side to get two sidebar entries: one
for the full vault, one for the development section.

To add more sub-section panels, copy this directory, change `slug`, `name`,
`panel_title`, `panel_icon`, and `options.vault_path`.
