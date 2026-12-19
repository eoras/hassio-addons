# Changelog

## 4.1.2

- :star: The MQTT broker is now set up automatically: with the Mosquitto
  broker app installed, leave the MQTT options empty, Home Assistant hands
  its address and credentials to the app. Options you already filled in
  keep working and take precedence
- :star: The **Watchdog** now also restarts the app when it is stuck (Tydom
  or MQTT lost for too long), not only when it crashes
- :fire: The health check is always on, so the app no longer stays stuck in
  `startup`. The `HEALTH_ENABLED` and `HEALTH_PORT` options are gone (the
  port lives in the app's own network and cannot clash); Home Assistant may
  warn once about these old options, which is harmless
- :memo: New **Documentation** tab, with every option explained
- :fire: If the Mosquitto broker is not ready yet when the app starts (for
  example while Home Assistant restarts), the app keeps retrying instead of
  running without MQTT
- :fire: A command sent while the Tydom connection is being re-established
  is dropped with a clear warning
- :lock: The alarm PIN is no longer written to the log when an alarm
  command fails
- :lock: The gateway password fetched from your Delta Dore account is no
  longer written to the log in DEBUG mode
- Clearer error logs (with tracebacks) and a code cleanup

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
