# Home Assistant

A library of Home Assistant blueprints, custom components, and example
configs.

This repo is not a live Home Assistant config directory. Items are copied
or symlinked into a running instance as needed.

## Layout

- `blueprints/automation/` — automation blueprints
- `blueprints/script/` — script blueprints
- `custom_components/` — custom integrations
- `packages/` — example Home Assistant packages/config snippets

## Adding custom components via HACS

HACS does not support private repositories, so this repo must stay public
for custom components here to be added as a
[HACS custom repository](https://hacs.xyz/docs/faq/custom_repositories).

## Contributing

This repo is public. Do not commit PII, local network details, device/
entity IDs tied to a real household, or secrets of any kind. Use
placeholder values in example configs and blueprints.
