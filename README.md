# Hue Entertainment for Zigbee2MQTT

A [Zigbee2MQTT external extension](https://www.zigbee2mqtt.io/guide/extensions/) that lets
[`hue-entertainment`](https://github.com/music-assistant/hue-entertainment) stream to Philips Hue
lights paired with Zigbee2MQTT, without a Hue bridge. Music Assistant's **Hue Lights Sync** plugin
uses it to sync Hue lights to music.

The extension serves, on port 9999, the subset of [Ziggurat](https://github.com/zigpy/ziggurat)'s
websocket protocol that `hue-entertainment` uses with ZHA (Hello, SendUnicast, ReceivedAps,
DeviceJoined), so the library streams to it exactly as it does to Ziggurat. On the same port,
`GET /devices` lists the Hue lights with their current network address.

## Install

1. Download [`hue-entertainment-bridge.mjs`](hue-entertainment-bridge.mjs) (from a
   [release](https://github.com/arno0392/zigbee2mqtt-hue-entertainment/releases) for a fixed version).
2. Optional but recommended: open it and set `ALLOWED_CLIENTS` at the top to the address of the
   machine that streams, for example `["192.168.1.49"]` or `["192.168.1.0/24"]`.
3. Install it in Zigbee2MQTT, either way:
   - copy it to `<zigbee2mqtt data>/external_extensions/`, or
   - in the Zigbee2MQTT frontend, go to **Settings > Dev console > External extensions**, create an
     extension named `hue-entertainment-bridge.mjs` and paste the file's content.
4. Restart Zigbee2MQTT. Its log shows
   `[hue-entertainment] listening on ws://0.0.0.0:9999, adapter path: Z-Stack (native)`.
5. Check from the streaming machine: `curl http://<zigbee2mqtt host>:9999/devices` lists your Hue
   lights; `"entertainment": true` marks those that can be streamed to.

The machine that streams must reach port 9999 on the host that runs Zigbee2MQTT (in Docker,
publish the port: `-p 9999:9999`).

## Settings

At the top of the file:

| Setting | Default | Meaning |
|---|---|---|
| `PORT` | `9999` | Port of the websocket and of `/devices`. |
| `HOST` | `"0.0.0.0"` | Address to listen on. |
| `ALLOWED_CLIENTS` | `[]` | IP addresses and subnets allowed to connect. Empty: any host (a warning is logged). |

## Safety

- Only unicasts to endpoint 11 of Philips/Signify devices are sent: no ZDO, no broadcast, no
  other device. Nothing can reconfigure the coordinator or the network.
- Hosts outside `ALLOWED_CLIENTS` are disconnected before anything they send is read.
- Per connection: 2 clients at a time, 16 sends in flight, 100 sends per second (burst 100);
  extra sends are confirmed as failed without going on air. Frames over 126 bytes close the
  connection.
- Every error is caught: a bad client or a busy port never takes Zigbee2MQTT down. When the port
  is taken, the extension fails to start and Zigbee2MQTT runs on.

## Adapters

- **Z-Stack** (Texas Instruments, e.g. Sonoff ZBDongle-P): frames go out as raw `AF.dataRequest`s,
  without herdsman's queue or retries, as a real-time stream needs, with transaction ids taken
  from herdsman's own counter. Tested on Zigbee2MQTT 2.14 with a ZBDongle-P.
- **Other adapters** (EmberZNet, deCONZ, …): a generic path through herdsman. Not tested on
  hardware; reports welcome.

## Development

```bash
npm install
npm test
```

The tests run the extension against a fake Zigbee2MQTT. `hue-entertainment`'s own tests also run
its Python client against this extension.

## License

Apache-2.0
