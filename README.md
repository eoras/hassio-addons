# Eoras Home Assistant apps

Home Assistant apps (add-ons) repository.

[![Add the repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Feoras%2Fhassio-addons)

Or by hand: **Settings → Apps → Install app → ⋮ → Repositories**, and add
`https://github.com/eoras/hassio-addons`.

## Apps

| App | Description |
| --- | --- |
| [tydom2mqtt](tydom2mqtt/README.md) | Delta Dore Tydom to MQTT bridge |

## Releasing a new tydom2mqtt version

1. Tag `eoras/tydom2mqtt` (e.g. `4.1.1`) and wait for the **Docker** workflow
   to publish `ghcr.io/eoras/tydom2mqtt:4.1.1`.
2. Here, bump `version` in `tydom2mqtt/config.yaml` to the same value and add
   a `CHANGELOG.md` entry.
3. Home Assistant offers the update after its next store refresh (or
   **Check for updates**).

## License

[MIT](LICENSE)
