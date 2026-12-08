# CLAUDE.md

## Repository purpose

This repo (`ha-blueprints`) is a public library of Home Assistant automation
and script blueprints. It is **not** a live Home Assistant config directory
— nothing here is pulled directly into a running instance. Blueprints are
imported into Home Assistant by URL as needed (Settings → Automations &
Scenes → Blueprints → Import Blueprint). HACS is not used here: HACS has no
blueprint category, so blueprints are never installed through it.

## Public repo — content rules

This repository is public. Do not add, commit, or suggest adding any of the
following:

- PII (names, addresses, phone numbers, photos of people, etc.)
- Local network details (IP addresses, hostnames, device/entity IDs tied to
  a real household, Wi-Fi SSIDs, MAC addresses, GPS coordinates)
- Secrets of any kind (API keys, tokens, passwords, `secrets.yaml` values,
  long-lived credentials)
- Any other context specific to a particular person's home or installation

Blueprints must expose anything specific to a real installation (entity
IDs, locations, etc.) as a blueprint `input` rather than hardcoding it, and
any example values in descriptions/defaults must be generic placeholders
(e.g. `Living Room`) rather than real values. When reviewing or writing
files in this repo, flag anything that looks like it leaked from a real,
local Home Assistant instance.

## Layout

- `blueprints/automation/` — automation blueprints
- `blueprints/script/` — script blueprints
