# Manual: INTERCOM.Caster

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository keeps the Trunk-Caster reference material: the protocol manuals, the Python matrix simulator and the plans. The live Trunk-Caster runs in other APK.audio plugins.

## Before you start

- You need Python 3.
- You need numpy for audio in the RTS simulator. The map and SNMP work without it.
- You need tkinter and sounddevice for the soft panel `trunk_panel.py`.
- Use a lab network. The simulator HTTP API has no password.

## Install and start

1. Clone the repository.
2. Open a terminal in the repository folder.
3. Go to the folder `SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR`.

> **CAUTION:** By default the simulator listens on all network interfaces.

4. Run `python3 rts_intercom_sim.py --capitals LOND,PARI,BERL --map-port 8180`.
5. Open `http://127.0.0.1:8180/` in a browser.

To keep the simulator on this computer, use these steps.

1. Run `python3 rts_intercom_sim.py --capitals LOND,PARI --write-config sim.json`.
2. Change `"bind": "0.0.0.0"` to `"bind": "127.0.0.1"` in `sim.json`.
3. Run `python3 rts_intercom_sim.py --config sim.json --map-port 8180`.

## Operate

### Use the map

1. Read the intercom list on the left.
2. Select a row or a marker to focus on an intercom.
3. Select Flat or Globe.
4. Select a call simulator at the bottom, for example Quiet or Olympics.
5. Move the level slider to set the amount of traffic.

### Join as a port

1. Start the RTS simulator.
2. Run `python3 SRC/TRUNK-SIMULATOR/trunk_panel.py --matrix 127.0.0.1:22304` from the repository folder.
3. Push a TX key to talk. Push an RX key to listen.

### Press keys from a panel

1. Start the simulator.
2. Send `GET /api/claim?matrix=LOND&port=0&name=Panel` to get a port.
3. Send `GET /api/key?...&state=1` to press a key.
4. Send the same request with `state=0` to release the key.

## Screen description

![The RTS simulator map with six capitals and one trunk master on this computer](../%F0%9F%93%B8Shots/rts-simulator-map.png)

*The simulator map and list, run on 127.0.0.1 with six capitals and random traffic. All data is synthetic.*

The left column groups intercoms by continent. The box at the bottom right counts users and users who make calls. The bar at the bottom holds the call simulators.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The map shows a feed error that reads "Cannot read properties of undefined" | Seen in headless Chrome when a call line was drawn | Reload the page |
| The page at port 8180 does not open | The default map port of the RTS simulator is 8080 | Give `--map-port 8180` |
| `streamdeck_emulator.py` stops at start | Its default panel file is not in this repository | Give a panel file from the Intercom soft app folder `data/decks/` |
| SNMP walk of a matrix shows only the system group | `Telex-Icom-MIB` is not in the SNMP folder | Add the MIB file |
| A MIB filename does not match its module | The filenames in the set are rotated | Run `--check-mibs` |
| There is no audio | numpy or sounddevice is missing | Install the module |

## Limits

- Trunk calls work only between matrices in one simulator process.
- Only the RTS emulator exists. Other vendors are stand-ins that use it.
- No container is built from this repository.
- The vendor manuals are notes in Markdown. Check them against the vendor documents before you rely on them.
