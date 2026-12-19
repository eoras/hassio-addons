# tydom2mqtt

![](https://github.com/eoras/tydom2mqtt/raw/master/docs/tydom2mqtt_logo_250.png)

Bridges a Delta Dore **Tydom** hub to MQTT, so its devices (shutters, lights,
alarm, heating…) show up in Home Assistant through MQTT discovery.

- Local connection to the hub, kept alive with the current Delta Dore
  firmwares, and automatic reconnection.
- Pairing with the hub's button, or with its local password.
- Uses the Mosquitto broker app with no MQTT settings to enter.

See the **Documentation** tab for installation and options.
