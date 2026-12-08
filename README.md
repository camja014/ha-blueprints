# ha-blueprints

A library of Home Assistant automation and script blueprints.

This repo is not a live Home Assistant config directory. Blueprints are
imported into a running instance as needed.

## Layout

- `blueprints/automation/` — automation blueprints
- `blueprints/script/` — script blueprints

## Using a blueprint

Home Assistant imports blueprints directly from a URL — no HACS required.
In Home Assistant, go to **Settings → Automations & Scenes → Blueprints →
Import Blueprint**, and paste the raw GitHub URL to the blueprint's YAML
file (e.g. `https://raw.githubusercontent.com/camja014/ha-blueprints/main/blueprints/automation/sunrise_alarm.yaml`).

## Contributing

This repo is public. Do not commit PII, local network details, device/
entity IDs tied to a real household, or secrets of any kind. Use
placeholder values (via blueprint inputs) in all blueprints.
