# CLAUDE.md

## Repository purpose

This repo is a public library of Home Assistant assets: blueprints, custom
components, and example/reference configs. It is **not** a live Home
Assistant config directory — nothing here is pulled directly into a running
instance. Items are copied or symlinked into a live config as needed.

## Public repo — content rules

This repository is public. Do not add, commit, or suggest adding any of the
following:

- PII (names, addresses, phone numbers, photos of people, etc.)
- Local network details (IP addresses, hostnames, device/entity IDs tied to
  a real household, Wi-Fi SSIDs, MAC addresses, GPS coordinates)
- Secrets of any kind (API keys, tokens, passwords, `secrets.yaml` values,
  long-lived credentials)
- Any other context specific to a particular person's home or installation

Example configs and blueprints must use placeholder values (e.g.
`!secret example_token`, `192.0.2.1`, `Living Room` as a generic example
name) rather than real values. When reviewing or writing files in this repo,
flag anything that looks like it leaked from a real, local Home Assistant
instance.

## Layout

- `blueprints/` — automation and script blueprints
- `custom_components/` — custom integrations (HACS-style layout)
- `packages/` — example Home Assistant packages/config snippets
