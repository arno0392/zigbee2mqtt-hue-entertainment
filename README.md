# zigbee2mqtt-hue-entertainment

> **This extension has moved.** It is now maintained in the Zigbee2MQTT user extensions repository:
> **[Koenkk/zigbee2mqtt-user-extensions → unstable/hue_entertainment_bridge](https://github.com/Koenkk/zigbee2mqtt-user-extensions/tree/main/unstable/hue_entertainment_bridge)**
>
> Install it from there. This repository is kept for reference only and is no longer updated.

## Moving from this repository

The file is named differently in its new home: `hue_entertainment_bridge.mjs` instead of `hue-entertainment-bridge.mjs`. Zigbee2MQTT loads every file in `external_extensions`, and only one copy can listen on port 9999, so:

1. Note your `ALLOWED_CLIENTS` setting.
2. Remove `hue-entertainment-bridge.mjs` (Zigbee2MQTT frontend: **Settings → Dev console → External extensions**, or the `data/external_extensions/` folder).
3. Install `hue_entertainment_bridge.mjs` from the link above, set `ALLOWED_CLIENTS` again, and restart Zigbee2MQTT.
4. The log shows `[hue-entertainment] listening on ws://0.0.0.0:9999`.

Nothing changes on the Music Assistant side.
