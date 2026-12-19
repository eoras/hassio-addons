# tydom2mqtt

![](https://github.com/eoras/tydom2mqtt/raw/master/docs/tydom2mqtt_logo_250.png)

Bridges a Delta Dore **Tydom** hub to MQTT, so its devices (shutters, lights,
alarm, heating…) show up in Home Assistant through MQTT discovery.

## Installation

1. Install and start the **Mosquitto broker** app, and create a Home Assistant
   user for MQTT (for example `mqtt-user`).
2. Install this app, then enable **Start on boot** and **Watchdog**.
3. In **Configuration**, set `TYDOM_MAC` (starts with `001A25`), `TYDOM_IP`
   (the hub's address on your network: give it a fixed DHCP lease) and the
   MQTT user and password. There is no Tydom password to enter.
4. Start the app and open its **Log**.
5. When the log says `PRESS THE BUTTON ON THE HUB NOW`, press the button on
   the Tydom hub. You have 3 minutes (`TYDOM_PAIRING_TIMEOUT`). The password
   the hub hands out is stored, the button is not needed again.
6. The log shows `Connected to tydom`, then your devices.

If the log keeps saying `Hub still locked` although you pressed the button
(some hubs, like the Tywell Pro, no longer open their pairing window), enter
the hub's local password in `TYDOM_PASSWORD` and restart the app.

Without `TYDOM_IP`, the app goes through the Delta Dore cloud relay
(`mediation.tydom.com`) and then needs `DELTADORE_LOGIN` and
`DELTADORE_PASSWORD`.

## Support

[Open an issue](https://github.com/eoras/tydom2mqtt/issues).
