# Contracts: INTERCOM.Caster

← [Repo README](../../README.md)

These are the contracts of the code that this repository still holds. The live `trunk` contract is `contracts/TRUNK.md` in the APK.audio tree.

## Ward-Beck crosspoint line

```text
SITE,FRAME,INPUT,INPUT_NAME,CLOSE/OPEN,OUTPUT_NAME,OUTPUT,FRAME,SITE
```

One newline-terminated line per crosspoint change. `INPUT = CHECKIN` marks a check-in (`SITE,FRAME,CHECKIN,<time>,CLOSE|OPEN,<n> crosspoints,<n>,FRAME,SITE`), followed by one `CLOSE` line per closed crosspoint. Defined in `SRC/KNOWN PROTOCOLS/Ward-Beck Systems/Crosspoint-Line/Crosspoint-Line.md`. No code in this repository reads or writes it; the plugins do, through the `trunk` contract.

## Simulator audio and key protocol (UDP)

Header `>2sBBHHH`: magic `TC`, version 1, type, port, sequence, flags; then the payload (`SRC/TRUNK-SIMULATOR/tc_protocol.py:15`, `:60`). Types 1-6: `HELLO`, `HELLO_ACK`, `AUDIO`, `KEY`, `STATE`, `BYE` (`:48`). `HELLO` repeats every 3 s (`:57`); an endpoint silent for 10 s is dropped (`:58`).

| Message | Payload |
|---|---|
| `HELLO` | UTF-8 endpoint name; header port 0 asks for the next free panel |
| `HELLO_ACK` | JSON `port`, `alpha`, `matrix`, `tz`, `series`, `socket`, `ports[{n,alpha,type,user,socket}]` (`ports` is empty from socket +0) (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_sim/audio.py:117`) |
| `AUDIO` | 160 samples: 20 ms of 8 kHz 16-bit little-endian mono PCM |
| `KEY` | `>BHB`: kind (0 talk, 1 listen), target port, state (`tc_protocol.py:61`) |
| `STATE` | JSON `port`, `alpha`, `matrix`, `talking_to[]`, `remote[]`, `listening[]`, `incoming[{port,alpha,since}]`, `users`, `users_calling`, `time` (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_sim/matrix.py:155`); sent about once a second |
| `BYE` | empty |

Each intercom owns a series of 256 UDP ports. Socket +0 assigns a port and answers with the socket to move to; socket +n is port n and serves only the endpoint that claimed it (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_sim/audio.py:96`, `:125`).

## HTTP API of the matrix simulators

Served by `MapServer` (`SRC/TRUNK-SIMULATOR/tc_map.py`), mounted by the RTS simulator and by `launch_all.py`. No authentication; `Access-Control-Allow-Origin: *`. Parameters come from the query string, a form body or a JSON body (GET or POST).

| Route | Parameters | Result | Kept at |
|---|---|---|---|
| `GET /`, `/index.html` | none | map page | `tc_map.py:529` |
| `GET /geojson` | none | GeoJSON `FeatureCollection`: one `Point` per device, one `LineString` (`kind: call`) per trunk call; `properties.time`, `tz`, `totals`, `scenario` | `tc_map.py:43`, `:531` |
| `GET /state` | none | `time`, `tz`, `vendor`, `map_port`, `scenario`, `totals`, `devices[]`, `links[{from_device,from_port,to_device,to_port,since}]` | `SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_sim/estate.py:187` |
| `/api`, `/api/help` | none | the route list itself (not wrapped in `ok`) | `tc_map.py:30`, `:500` |
| `/api/matrices` | none | `[{name,alpha,city,ports,parent}]` | `estate.py:139` |
| `/api/ports` | `matrix` | `[{n,alpha,type,user,talk,listen,live,keys}]` | `estate.py:148` |
| `/api/port` | `matrix`, `port` | the `STATE` object above | `estate.py:151` |
| `/api/key` | `matrix`, `port`, `kind=talk\|listen`, `target`, `state` (`1`, `on`, `true`, `down`, `press` = on) | port state | `estate.py:153` |
| `/api/call` | `matrix`, `port`, `icom`, `remote` | text | `estate.py:162` |
| `/api/hangup` | `matrix`, `port` | text | `estate.py:164` |
| `/api/claim` | `matrix`, `port` (0 = next free), `name` | `{port,alpha,matrix}` | `estate.py:166` |
| `/api/release` | `matrix`, `port` | `{port,released}` | `estate.py:178` |
| `/api/scenario` | `name` (`quiet`, `normal`, `olympics`, `sports`, `evening`, `breaking`), `level`, `host` | the new scenario; without `name`, the current one plus `available` | `estate.py:143` |
| `/api/emulators` | none (launcher only) | `[{vendor,stand_in_for,map_port,capitals,up,error}]` | `SRC/TRUNK-SIMULATOR/launch_all.py:160` |

A reply is `{"ok": true, "result": ...}`, or `{"ok": false, "error": "..."}` with status 400 (bad name or value) or 500.

The map page keeps `localStorage` keys `tc-view`, `tc-sun`, `tc-spin` (`tc_map.py:174`, `:175`) and loads Leaflet and globe.gl from unpkg, tiles from OpenStreetMap and flags from flagcdn.

## Network ports of the RTS simulator

| Use | Port |
|---|---|
| Map and API | 8080 (`--map-port`, 0 = off). Under `launch_all.py` each emulator has its own (8181-8185 in `emulators.json`) and the combined map is 8180 |
| Capital `i` (1-56) | SNMP UDP 16100 + i, console TCP 17100 + i, series UDP 20000 + 256 i (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_sim/plan.py:173`, `:178`) |
| Sub-site `k` (state or province) | SNMP UDP 36000 + k, console TCP 37000 + k, series UDP 43000 + 16 k (`plan.py:155`, `:163`) |
| Trunk Master (world estate) | SNMP `--base-port` (16100), console `--base-port` + 1000 (`estate.py:284`) |
| `--spawn` estate | SNMP from `--base-port`, console from `--base-port` + 1000, series 40000 + 256 n (`estate.py:244`) |

The agent speaks SNMP v1 and v2c (GET, GETNEXT, GETBULK, SET; default community `public`) and sends v2c traps to each `--trap-target` (default port 162): `coldStart`, `rvLinkStatChgd`, `rvPanelStatChgd`, `icomStatusChgd`, `noTrunksTrap`, `otStatusChgd`, `icomErrorRateExceeded`. It loads `*.mib`, `*.txt` and `*.my` from `--mibs`; the MIB files are vendor material and are not published.

## Console (TCP)

One text line per command, `quit` to leave. All devices: `help`, `show`, `walk [prefix]`, `sysname`, `geo <lat> <lon>`, `coverage <m>`, `color <#rrggbb>`, `offline`, `online`, `trap <name>` (`rts_sim/device.py:346`). Matrix adds `plan`, `ports`, `panel`, `key`, `name`, `talk`, `untalk`, `listen`, `unlisten`, `calls`, `call`, `hangup`, `endpoints` (`matrix.py:193`). RVON adds `channels`, `up`, `down`, `panel`, `gpi`, `gpo`, `codec` (`rvon.py:124`). Trunk Master adds `icoms`, `trunks`, `call`, `hangup`, `oos`, `maint`, `idle`, `standby`, `clear-errors`, `errors` (`trunk_master.py:186`).

## Command line

| Program | Arguments |
|---|---|
| `rts_intercom_sim.py` (`SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/rts_intercom_sim.py:84`) | `--mibs`, `--config`, `--spawn`, `--world`, `--plan`, `--coverage`, `--capitals`, `--no-subsites`, `--scenario`, `--vendor`, `--base-port`, `--map-port`, `--center`, `-c/--community`, `--trap-target`, `--chaos`, `--quiet`, `--walk`, `--get`, `--oid`, `--v1`, `--trap-listener`, `--dump-oids`, `--check-mibs`, `--write-config`, `--export-geojson` |
| `launch_all.py` (`:216`) | `--registry`, `--only`, `--chaos`, `--map-port`, `--list`, `--quiet` |
| `trunk_panel.py` (`:483`) | `--matrix host:socket` (default `127.0.0.1:20256`), `--port`, `--name`, `--input-device`, `--output-device`, `--rate` (multiple of 8000), `--list-devices`, `--test-seconds`, `--auto-talk` |
| `streamdeck_emulator.py` (`:235`) | `[panel.json]`, `--api`, `--matrix`, `--port`, `--test-seconds`, `--auto-press row,col` |

## Files

| File | Content |
|---|---|
| `SRC/TRUNK-SIMULATOR/emulators.json` | `combined_map_port`, `stand_in`, `chaos`, `vendors[{vendor,emulator,base_port,map_port,capitals,region}]`. `emulator` is relative to `SRC/`; a missing script is replaced by the `stand_in` one. `region` is not read |
| Simulator config (`--config`, `--write-config`; sample `SRC/KNOWN PROTOCOLS/VENDOR/RTS/SIMULATOR/sim_config.json`) | `bind`, `community`, `trap_targets[]`, `chaos`, `map_port`, `vendor`, `scenario`, `devices[]`. Device: `type` (`matrix`, `rvon`, `tm2000`), `subtype`, `name`, `snmp_port`, `console_port`, position and map keys (`lat`, `lon`, `coverage_m`, `coverage`, `color`, `city`, `country`, `continent`, `iso2`, `site_kind`, `parent`). Matrix: `plan`, `port_names`, `alpha`, `alpha8`, `series` or `audio_port`. RVON: `partner_ip`, `channels_up`, `codec`, `packet_ms`, `description`. Trunk Master: `trunks_per_pair`, `standby_ip`, `clear_alloc_timeout` |
| Port plan (`--plan`) | `TYPE=count,...`; types `PANEL`, `CAM`, `LIGHT`, `AUDIO`, `FIELD`, `IFB`, `WLESS`, `PL`, `TRUNK`, `SPARE` (`plan.py:11`, `:183`) |
| `SRC/PANELS/connect.json` | URL templates for a Stream Deck or Companion: `api`, `discover`, `lifecycle`, `buttons`, `feedback` (`poll_interval_ms`, `fields`), `bitfocus_companion`, `streamdeck_app_native`, `audio_for_the_operator`. Documentation only; no code loads it |
| Stream Deck panel definition (read by `streamdeck_emulator.py`) | `name`, `name_on_matrix`, `api`, `matrix`, `port`, `poll_ms`, `device{model,rows,cols,key_px,encoders}`, `buttons[{row,col,label,action,target,mode,colors{idle,active,incoming,text}}]`, `pages{}`, `encoders[{label,action}]`. `action`: `talk`, `listen`, `call` (`target` = `ICOM:port`), `hangup`, `reply`, `page`, `none` |
| `SRC/TRUNK-SIMULATOR/fader.json`, `preview-fader.json` | settings of the retired caster: `speed`, `requests_per_minute`, `mean_hold_seconds`, `crosscheck_every_seconds`, `sample_every_seconds`, `running`, `seed`, `day{}`, `round_robin_seconds`, `lease_seconds`, `preset`, `productions[]`, `bookings_per_hour`, `in_building_calls_per_hour`. No code here reads them |
| `SRC/TRUNK-SIMULATOR/captures/*.json` | recordings from the retired caster: `wire_version` 1, `id`, `note`, `started_at`, `started_sim`, `started_clock`, `ended_at`, `ended_sim`, `fader`, `frames`, `sites`, `summary`, `buckets{hour,half_hour,quarter_hour}`, `samples[]`. No code here reads them |
| `SRC/TRUNK-SIMULATOR/mqtt/mosquitto.conf` | broker of the retired caster: listener 1883, anonymous; topics `trunk-caster/<protocol>/<frame>/line`, `ack`, `reject`, `voice1`, `voice5`. No program here connects to it |
| `SRC/KNOWN PROTOCOLS/**/*.md` | protocol sheets: `**Family:**` or `**Type:**`, *Talking to the panel*, *Trunking notes* |

## History, not live contracts

`SRC/TRUNK-CASTER-SDK/` (README and plans) describes the retired Rust caster: its HTTP and WebSocket routes, `TRUNK_*` and `SIM_*` variables and folder contract have no code in this repository.

## Known gaps

- `SRC/PANELS/README.md` lists `panel.schema.json` and four `streamdeck-*.json` definitions that are not in this repository; `streamdeck_emulator.py` defaults to the missing `streamdeck-xl.json` (`:235`).
- `sim_config.json` sets `partner` on the RVON devices; the code reads `partner_ip` (`rvon.py:16`).

## External standards

SNMP v1/v2c with the Telex MIB modules (BER encoding written in `rts_sim/ber.py`), GeoJSON (RFC 7946) for the map feed. The manuals describe AES67, Dante, SIP, SMPTE ST 2110, 4-wire, 2-wire party line and GPIO.

## Audit coverage

Read in full (2026-12-24): all 18 Python files, `emulators.json`, `fader.json`, `preview-fader.json`, `sim_config.json`, `connect.json`, `mosquitto.conf`, both `.gitignore` files, `.gitattributes`, the repo README, the SIMULATOR, TRUNK-SIMULATOR, PANELS and SNMP READMEs, the SDK README and its 11 plans, and the protocol and vendor sheets.

Not read line by line: the two capture files (bulk data: the head of each and their key structure only), `LICENSE`, and the other generated or descriptive pages under `Documentation/`. The MIB files on disk are untracked vendor material and were not read. Nothing was run against a network.
