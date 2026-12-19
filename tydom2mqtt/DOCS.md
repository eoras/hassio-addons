# tydom2mqtt

Bridges a Delta Dore **Tydom** hub to MQTT, so its devices (shutters, lights,
alarm, heating, sensors…) show up in Home Assistant through MQTT discovery.

## Installation

1. Install and start the **Mosquitto broker** app, and add the **MQTT**
   integration if Home Assistant suggests it.
2. Install this app, then enable **Start on boot** and **Watchdog**.
3. In **Configuration**, set `TYDOM_MAC` and `TYDOM_IP` (see below). Leave
   the MQTT options empty: Home Assistant gives the app the Mosquitto
   broker's address and credentials.
4. Start the app and open its **Log**.
5. When the log says `PRESS THE BUTTON ON THE HUB NOW`, press the button on
   the Tydom hub once (a short press). You have 3 minutes. The password the
   hub hands out is stored, the button is not needed again.
6. The log shows `Connected to tydom`, then your devices appear in Home
   Assistant (**Settings > Devices & services > MQTT**).

### When the button does nothing

Some hubs no longer open their pairing window (seen on a Tywell Pro with the
December 2026 firmware): the log keeps saying `Hub still locked`. Enter the
hub's local password in `TYDOM_PASSWORD` and restart the app.

> Only ever use a **short** press. On a Tywell Pro, holding the button for
> 3 seconds switches the network to DHCP, and 30 seconds resets the hub to
> factory settings.

## Options

### Tydom hub

| Option | Description |
|---|---|
| `TYDOM_MAC` | The hub's MAC address, starting with `001A25` (printed under the hub and shown in the Tydom app). Example: `001A25123456` |
| `TYDOM_IP` | The hub's address on your network, for a local connection. Give the hub a fixed DHCP lease in your router. Example: `192.168.1.20`. Leave empty to go through the Delta Dore cloud relay instead |
| `TYDOM_PASSWORD` | The hub's local password. Leave empty: pairing with the button fills it in. Only for hubs whose button does nothing (see above). This is **not** your Delta Dore account password |
| `TYDOM_PAIRING_TIMEOUT` | How long to wait for the button at first start, in seconds. Default `180` |
| `TYDOM_POLLING_INTERVAL` | How often devices that need polling (such as Tywatt) are queried, in seconds. Default `300` |

### Alarm

| Option | Description |
|---|---|
| `TYDOM_ALARM_PIN` | The alarm code, needed to arm or disarm from Home Assistant |
| `TYDOM_ALARM_HOME_ZONE` | Zone armed by **Arm home**. Default `1` |
| `TYDOM_ALARM_NIGHT_ZONE` | Zone armed by **Arm night**. Default `2` |

### Heating

| Option | Description |
|---|---|
| `THERMOSTAT_CUSTOM_PRESETS` | Extra presets as `{ 'preset': 'temperature' }`. Example: `{ 'ECO': '17', 'COMFORT': '20' }` |
| `THERMOSTAT_HEAT_MODE_TEMP_DEFAULT` | Temperature set when switching to heating. Default `16` |
| `THERMOSTAT_COOL_MODE_TEMP_DEFAULT` | Temperature set when switching to cooling. Default `26` |

### MQTT

Leave these empty to use the Mosquitto broker app: the app then gets its
address and credentials from Home Assistant. Set `MQTT_HOST` only to use
another broker; the other MQTT options then apply.

| Option | Description |
|---|---|
| `MQTT_HOST` | Broker address. Example: `192.168.1.10` |
| `MQTT_PORT` | Broker port. Default `1883` |
| `MQTT_USER` / `MQTT_PASSWORD` | Broker credentials, if it requires them |
| `MQTT_SSL` | Connect with TLS. Default off |

### Delta Dore cloud relay

Only needed without `TYDOM_IP`, when the app goes through
`mediation.tydom.com`.

| Option | Description |
|---|---|
| `DELTADORE_LOGIN` | Your Delta Dore account email |
| `DELTADORE_PASSWORD` | Your Delta Dore account password |

### Other

| Option | Description |
|---|---|
| `LOG_LEVEL` | `DEBUG`, `INFO` (default), `WARNING` or `ERROR`. Use `DEBUG` when reporting a problem |

## Watchdog

The app reports its own health. With **Watchdog** on, Home Assistant restarts
it when it crashes, or when the Tydom hub or the MQTT broker has been out of
reach for more than 5 minutes. Shorter outages are handled by the app, which
reconnects by itself.

## Support

Report problems on [GitHub](https://github.com/eoras/tydom2mqtt/issues), with
the app's log at the `DEBUG` level. Check that it shows no password before
posting it.

## License

MIT, see [LICENSE](https://github.com/eoras/tydom2mqtt/blob/master/LICENSE).
Based on [tydom2mqtt](https://github.com/tydom2mqtt/tydom2mqtt) and
[koleos6/tydom2mqtt](https://github.com/koleos6/tydom2mqtt).
