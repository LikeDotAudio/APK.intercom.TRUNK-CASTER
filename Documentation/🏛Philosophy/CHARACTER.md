# Character of INTERCOM.Caster

← [Philosophy](INDEX.md) · [Repo README](../../README.md)

This repository is a retired runtime that kept its library. It says what it no longer does, and where each piece went.

It talks about protocols and not brands. A vendor is an implementation, never the subject.

It likes a whole world. The simulators put an intercom in every capital and give each one a map marker, a flag and a voice plan.

## In its own words

> Anything can be connected to anything: directly when a trunk has room, or *via* another frame when direct capacity is low.
>
> `SRC/TRUNK-CASTER-SDK/README.md:21`

> It is deliberately tiny: one UDP socket, fixed 20 ms frames of 8 kHz 16-bit mono PCM, and a handful of control messages.
>
> `SRC/TRUNK-SIMULATOR/tc_protocol.py:6`

> A vendor with no working emulator yet is stood in for by the RTS emulator (labelled with that vendor's name on the map) so all 56 capitals are live.
>
> `SRC/TRUNK-SIMULATOR/emulators.json:2`

## Odd choices and their scars

| Choice | Reason in the code |
|---|---|
| The combined map is on 8180 | Another local service held 8080 (`emulators.json` comment) |
| MIB files load by module name, not filename | The filenames in the set are rotated (`SNMP/README.md`) |
| Each voice goes out twice, in 1-second and 5-second cuts | The caster can repair a damaged second from the other cut (SDK vocabulary) |
| The MQTT and Ward-Beck copies of a line must agree | A frame applies a line only after double validation (`mqtt/mosquitto.conf`) |
| Nothing here claims a port in APK.audio | The imported compose claimed 8080 and 1883, which belong to other services |
