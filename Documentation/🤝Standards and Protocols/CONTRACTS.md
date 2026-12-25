# Contracts: INTERCOM.Caster

← [Repo README](../../README.md)

These are the contracts of the code that this repository still holds. The live `trunk` contract is `contracts/TRUNK.md` in the APK.audio tree.

## Ward-Beck crosspoint line

```text
SITE,FRAME,INPUT,INPUT_NAME,CLOSE/OPEN,OUTPUT_NAME,OUTPUT,FRAME,SITE
```

`INPUT = CHECKIN` marks a check-in. Defined in `SRC/KNOWN PROTOCOLS/Ward-Beck Systems/Crosspoint-Line/Crosspoint-Line.md`. The plugins render and parse it through the `trunk` contract.

## Simulator audio and key protocol (UDP)

Frame: magic `TC`, version 1, type, port, sequence, flags, payload (`SRC/TRUNK-SIMULATOR/tc_protocol.py:15`). Types: `HELLO`, `HELLO_ACK`, `AUDIO`, `KEY`, `STATE`, `BYE` (`SRC/TRUNK-SIMULATOR/tc_protocol.py:48`). Audio is 20 ms of 8 kHz 16-bit mono PCM. `KEY` is `>BHB`: kind, target port, state. A `HELLO` repeats every 3 seconds.

Each intercom owns a series of 256 UDP ports. Socket +0 assigns a port; socket +n is port n.

## HTTP API of the matrix simulators

| Route | Use | Kept at |
|---|---|---|
| `GET /` | map page | `SRC/TRUNK-SIMULATOR/tc_map.py:450` |
| `GET /geojson`, `/state` | map feed and whole state | `SRC/PANELS/connect.json` |
| `GET /api/help`, `/api/matrices`, `/api/ports` | discovery | `SRC/TRUNK-SIMULATOR/tc_map.py:31` |
| `GET /api/port` | state of one port | `SRC/TRUNK-SIMULATOR/tc_map.py:32` |
| `GET /api/claim`, `/api/release` | take and give back a port | `SRC/TRUNK-SIMULATOR/tc_map.py:36` |
| `GET /api/key` | press or release talk or listen | `SRC/TRUNK-SIMULATOR/tc_map.py:33` |
| `GET /api/call`, `/api/hangup` | trunk call | `SRC/TRUNK-SIMULATOR/tc_map.py:34` |
| `GET /api/scenario` | traffic scenario | `SRC/TRUNK-SIMULATOR/tc_map.py:38` |

No authentication. Requests are query strings or JSON bodies.

## Network ports of the RTS simulator (defaults)

| Use | Port |
|---|---|
| Map and API | 8080 (`--map-port`, `SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_intercom_sim.py:97`); the launcher uses 8180 |
| SNMP, per capital `i` | UDP 16100 + i |
| Console, per capital `i` | TCP 17100 + i |
| Port series, per capital `i` | UDP 20000 + 256 i |

The simulator speaks SNMP v1 and v2c (GET, GETNEXT, GETBULK, SET) and sends v2c traps to `--trap-target`.

## Command line

`rts_intercom_sim.py`: `--capitals`, `--spawn`, `--config`, `--write-config`, `--plan`, `--scenario`, `--chaos`, `--no-subsites`, `--walk`, `--get`, `--trap-listener`, `--check-mibs`, `--dump-oids`, `--export-geojson` (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_intercom_sim.py:86`).

`launch_all.py`: `--list`, `--only` (reads `emulators.json`). `trunk_panel.py`: `--matrix`, `--port`, `--name`, `--input-device`, `--output-device`, `--rate`, `--list-devices` (`SRC/TRUNK-SIMULATOR/trunk_panel.py:483`).

## Files

| File | Content |
|---|---|
| `SRC/TRUNK-SIMULATOR/emulators.json` | `combined_map_port`, `stand_in`, `chaos`, `vendors[]` |
| `SRC/PANELS/connect.json` | URLs that a Stream Deck or Companion needs |
| `SRC/TRUNK-SIMULATOR/fader.json`, `preview-fader.json` | speed and load values |
| `SRC/KNOWN PROTOCOLS/**/*.md` | `**Type:**`, *Talking to the panel*, *Trunking notes* |

## External standards

SNMP v1/v2c with the Telex MIB modules, GeoJSON for the map feed. The manuals describe AES67, Dante, SIP, SMPTE ST 2110, 4-wire, 2-wire party line and GPIO.
