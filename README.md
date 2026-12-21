# lora-mesh

A low-power, multi-hop LoRa mesh network for ESP32 nodes at 915 MHz, with the networking layer written from scratch. Sensor readings hop between battery-powered nodes, with no WiFi or cell service, to a gateway that stores them and shows them on a simple dashboard.

> **Status: work in progress.** This README describes the design and roadmap. Results sections stay empty until they are measured.

## Why this exists

Most LoRa projects use an existing stack such as LoRaWAN or Meshtastic. This one implements the protocol layers itself, so each design decision can be measured and explained:

- a custom packet format with a version byte
- ACKs with retransmission, exponential backoff and jitter
- listen-before-talk using channel activity detection
- multi-hop routing, first controlled flooding, then gradient routing toward the gateway
- airtime, link-budget and battery-life measurements from outdoor field tests

Possible later uses include crop and soil monitoring, flood or landslide alerts, and emergency messaging where there is no network.

## Architecture

```mermaid
flowchart LR
    S["Sensor node<br/>BME280, soil probe,<br/>deep sleep"] -->|LoRa| R["Relay node<br/>forwards packets,<br/>picks next hop"]
    R -->|LoRa| G["Gateway<br/>LoRa in,<br/>USB serial out"]
    G -->|USB serial| B["Backend<br/>Python receiver,<br/>SQLite"]
    B -->|HTTP| D["Dashboard<br/>simple web page"]
```

Every node runs the same mesh layer and can relay. Only the gateway talks to the backend.

## Roadmap

| Phase | Scope | Done when |
| --- | --- | --- |
| 1. Mesh core | Packet format, ACKs, backoff, listen-before-talk, flooding, gradient routing, tested with a dummy payload on 3 nodes | A reaches C through B and routing sends fewer packets than flooding |
| 2. Sensors | BME280 and soil moisture, deep sleep, gateway, SQLite, web page, outdoor field test | Readings log to SQLite every 5 minutes for 24 hours; range, delivery and battery graphs published |
| 3. Beyond | Integration with larger systems or interfaces | Not planned yet |

Stretch goals: a PMS5003 air quality sensor on a USB-powered node (its fan draws up to about 100 mA, so it does not suit a deep-sleeping battery node), a Grafana dashboard, and WiFi forwarding at the gateway.

## Hardware

| Part | Model | Qty | Approx. cost (USD) |
| --- | --- | --- | --- |
| LoRa node | Heltec WiFi LoRa 32 V3, 915 MHz (ESP32-S3 + SX1262) | 3 | 75 |
| Antenna upgrade | 915 MHz, 3 to 5 dBi, SMA with u.FL pigtail | 1 | 8 |
| Wiring | Jumper wires, breadboard, pin headers | 1 | 6 |
| Battery | 3.7 V LiPo, 2000 mAh, JST 1.25 mm 2-pin | 1 | 8 |
| Climate sensor | BME280 breakout, 3.3 V | 1 | 5 |
| Soil moisture | Capacitive soil moisture sensor v1.2 | 1 | 4 |

Prices are estimates from December 2026. Buy the US915 version of the board. Always attach the antenna before powering a node, and check LiPo connector polarity with a multimeter before plugging in a battery.

## Radio and regulations

The project targets the US 902 to 928 MHz band under FCC Part 15. Narrow single-channel LoRa is the main compliance risk, so the plan is to use 500 kHz bandwidth and modest TX power, and to compare it against 125 kHz in measurements. This is not legal advice: check the current rules (47 CFR 15.247) for your configuration, and note that other countries use different rules.

## Planned repository layout

```
lora-mesh/
├── README.md
├── LICENSE
├── docs/              protocol spec, airtime math, field-test notes, decision records
├── firmware/
│   ├── platformio.ini envs: node, gateway, native
│   ├── lib/           mesh_core (packet, parser, CRC), mac (ACK, backoff, LBT), routing
│   ├── src/           node and gateway entry points
│   └── test/          native unit tests
├── backend/           Python receiver, SQLite, web page
├── tools/             airtime calculator, RSSI logger, plotting scripts
├── data/              small raw CSV logs from tests
└── hardware/          bill of materials, wiring notes, photos
```

Protocol logic lives in `lib/` behind a small radio interface, so the parser, duplicate cache and routing decisions compile and run as unit tests on a laptop without boards.

## Packet header (draft)

| Field | Purpose |
| --- | --- |
| version | Protocol version, so later changes stay compatible |
| type | Data, ACK or routing beacon |
| src, dst | Originating and destination node IDs |
| seq | Sequence number, used with src for duplicate suppression |
| ttl | Hop limit, decremented at each relay |
| flags | ACK requested and reserved bits |
| length | Payload length in bytes |
| crc | Integrity check |

The payload carries a sensor-type field so new sensors need no protocol change. Details will move to `docs/protocol.md` as the format is implemented.

## Quick start

These commands describe the intended workflow and will work once the firmware lands.

```
pio test -e native            # run protocol unit tests on your laptop
pio run -e node -t upload     # flash a sensor or relay node
pio run -e gateway -t upload  # flash the gateway
python backend/receiver.py    # read gateway output and store it in SQLite
```

Copy `secrets.example.h` to `secrets.h` for any WiFi credentials. Never commit `secrets.h`.

## Results

To be added after the field tests:

- RSSI and SNR vs spreading factor, at several distances
- delivery ratio vs retries
- flooding vs gradient routing: packets sent and delivery
- range per spreading factor along a clear line of sight
- battery-life estimate from measured sleep and transmit current

## Contributing

Issues and pull requests are welcome. Please use one pull request per change and add or update native unit tests for protocol logic. Experiment results are especially useful: open an issue with your hypothesis, setup, result and plot.

## License

MIT
