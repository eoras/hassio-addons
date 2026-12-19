# Changelog

## 4.1.1

- :star: New optional `TYDOM_PASSWORD` option, for hubs whose button never
  opens the pairing window (seen on a Tywell Pro with the December 2026
  firmware: the log keeps saying `Hub still locked`). Leave it empty
  otherwise, pairing with the button works as before.

## 4.1.0

First release from [eoras/tydom2mqtt](https://github.com/eoras/tydom2mqtt),
based on koleos6 4.0.0.

- :fire: Local connections stay up with the December 2026 firmware: the hub
  closes a session after 60 s without a request, a `GET /ping` is now sent
  every 30 s
- :fire: The add-on reconnects on its own after any connection failure (5 s,
  then up to 2 min between attempts). Before, a TLS error while reconnecting
  left it "started" but no longer receiving anything
- :fire: The periodic refresh no longer stops after its first error
- :fire: Automatic re-pairing on HTTP 401 works again
- Only `aarch64` and `amd64` are offered: Home Assistant deprecated 32-bit
  systems
- `TYDOM_ALARM_PIN` is now masked in the configuration UI

**Moving over from the koleos6 add-on:** this is a separate add-on, so its
stored data starts empty. Copy your options, stop the old add-on, start this
one and press the Tydom hub's button once when the log asks for it.

## 4.0.0 and earlier

See the [koleos6 changelog](https://github.com/koleos6/hassio-addons/blob/main/tydom2mqtt/CHANGELOG.md).
