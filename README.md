# Hue Lighting Manager

Hue Lighting Manager contains the Home Hue Scene Monitor custom integration for Home Assistant.

The integration observes Philips Hue V2 scene recall metadata from the existing Home Assistant Hue integration and exposes the latest recall for configured lighting zones. It is intentionally observation-only and does not command Hue lights.

## Home Assistant integration

Domain: `home_hue_scene_monitor`

Install through HACS as a custom integration repository, then restart Home Assistant and add **Home Hue Scene Monitor** from **Settings → Devices & services**.

The repository name is Hue Lighting Manager; the Home Assistant integration domain remains `home_hue_scene_monitor` for compatibility with existing installations.

## Requirements

- Home Assistant
- Philips Hue integration using the Hue V2 API

## Safety

No Hue application key is stored in this repository. The integration reads the existing Home Assistant Hue config entry at runtime.
