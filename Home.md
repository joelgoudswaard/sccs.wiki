<h1>
  <img src="https://raw.githubusercontent.com/wiki/joelgoudswaard/sccs/images/sccs-icon.svg" alt="SCCS" width="40" height="40" align="absmiddle" />
  The Singularity Camper Control System (SCCS) Wiki
</h1>

Install and configuration guide for the **Singularity Camper Control System (SCCS)**.

For features and screenshots see the [README](https://github.com/joelgoudswaard/sccs#readme).

## Setup path

Follow these steps to end up with an operational system. Make sure you have everything from the [shopping list](https://github.com/joelgoudswaard/sccs/wiki/Wiring-and-Hardware#shopping-list) before starting.

1. **[Wiring and Hardware](Wiring-and-Hardware)** — Shopping list and wiring connections
2. **[Software Installation](Software-Installation)** — imaging the SD card and installing the SCCS
3. **[Software Configuration](Software-Configuration)** — Customise the UI for your setup
4. **[Victron Setup](Victron-Setup)** — pair SmartShunt / MPPT

## Additional guides

| Topic | Page |
|-------|------|
| Networking Documentation and Information | [Networking](Networking) |
| Apple Home app / Siri (optional) | [HomeKit](HomeKit) |
| Google Home / Gemini (optional) | [Google Home](Google-Home) |
| UniFi controller (if you have UniFi access points in your installation) | [UniFi OS Server](UniFi-OS-Server) |

## Glossary

Terms used throughout this wiki and in `sccs.conf`.

| Term | Meaning |
|------|---------|
| **SCCS** | Singularity Camper Control System — the software and hardware in this project. |
| [**SCCS Core**](Wiring-and-Hardware#sccs-core) | The circuit board that carries the Raspberry Pi, GPS, ESP32 dimmers, relays, reed inputs, and field screw terminals. |
| [**Reed / reed switch**](Software-Configuration#reed-switches-doors-and-panels) | A magnetic door or panel sensor wired to the Core. *Open* means that door/panel is open; *closed* means shut. |
| [**Reed-linked light**](Software-Configuration#reed-linked-brightness) | A light that turns on/off or changes brightness when its linked reed opens or closes (and to the level set for the current phase). |
| [**Phase**](Software-Configuration#phases-day-evening-night) | Time-of-day lighting mode: **Day**, **Evening**, or **Night**. Day/Evening track sunrise/sunset (with minute offsets); Night is a fixed clock time. Editable in the settings tab. |
| [**Ambient light**](Software-Configuration#ambient-lights) | Exterior/site lighting (e.g. under-camper accent strips, awning lights) that comes on while any reed is open and the phase allows it, and fades out when everything is closed. |
| [**Accent light**](Software-Configuration#ambient-lights) | Under-body lights used as soft ground wash; typically configured as ambient lights. |
| [**Scene**](Software-Configuration#scenes) | A one-touch lighting preset (e.g. Bedtime, All Off) that sets several lights at once, then reverts back to normal reed/phase behaviour. |
| [**Manual override**](Software-Configuration#manual-control-and-light-types) | Brightness or on/off set with a slider or button in the UI. It persists until the linked reed or the phase changes (relays keep their setting until you change them again). |
| [**Interlock**](Software-Configuration#reed-switches-doors-and-panels) | A reed that only counts as open if another reed is open too (e.g. an inner door that only matters when the outer door is open). |
| [**Ramp**](Software-Configuration#manual-control-and-light-types) | Smooth fade between brightness levels instead of snapping. Ramp times are set under `[lighting]`. |
| [**PWM light**](Software-Configuration#manual-control-and-light-types) | A single-channel dimmable light. |
| [**RGB bug / anti-bug mode**](Software-Configuration#manual-control-and-light-types) | A dual-channel light with white and red outputs so you can switch to red at night to reduce insect attraction. |
| [**Relay**](Software-Configuration#manual-control-and-light-types) | On/off channel for non-dimmable loads (water pump, lighting circuit, fridge, floodlights). Controlled manually only. |
| [**ESP32**](Software-Installation#esp32-flash-menu-4) | Microcontrollers on the Core that handle multi-channel PWM dimming (and the water-tank level read). |
| [**WS281X**](Wiring-and-Hardware#field-wiring) | Addressable LED strips where each LED can have a separate colour. These are separate from the PWM dimmer channels and do not support white very well so not suitable for task lighting, mainly effect lighting. |
| [**1-Wire**](Software-Configuration#climate) | Bus used for DS18B20 temperature sensors (ambient, fridge and freezer). |
| [**Toast**](Software-Configuration#toasts) | Short coloured popup notification at the bottom of the UI (success, info, warning, error). |
| [**Explain**](Software-Configuration#diagnostics) | System-tab tool that shows why a light or relay is at its current level (override, reed, scene, safety, etc.). |
| [**Safety clamp**](Software-Configuration#rooftop-tent-lighting-lockout) | Hard rule that forces a light off for safety (e.g. rooftop tent light held at 0% while the tent reed is closed so the strip is not pressed into bedding). |
| [**HomeKit**](HomeKit) | Optional Apple Home / Siri bridge on the LAN/Wi-Fi. Off by default; enable under `[homekit]`. Phone must be on LAN/Wi-Fi. Remote Siri needs a HomePod or Apple TV on the LAN/Wi-Fi. |
| [**Google Home / Matter**](Google-Home) | Optional Google Home / Gemini bridge on the LAN/Wi-Fi. Off by default; enable under `[matter]`. Needs IPv6 link-local on the LAN/Wi-Fi. Remote Gemini needs a Nest Hub / Nest Mini. Runs beside HomeKit. |
| [**Victron SmartShunt**](Victron-Setup) | Battery monitor that provides battery information to the SCCS (state of charge, voltage, current). |
| [**MPPT / SmartSolar**](Victron-Setup) | Victron solar charge controller; SCCS reads generation data the same way as the shunt. |
| [**Instant Readout**](Victron-Setup) | Victron’s broadcast of live values so the Raspberry Pi can display the information on the UI. |
| [**LAN/Wi-Fi**](Networking#architecture) | The SCCS’s internal network (wired Ethernet from the Raspberry Pi, plus Wi-Fi via WAPs): screens, Sonos, etc. live here. |
| [**WAN**](Networking#architecture) | Upstream internet path (Wi-Fi/USB hotspot, Starlink, 5G modem etc.) that the Raspberry Pi provides internet from to the LAN/Wi-Fi. |
| [**WAP**](UniFi-OS-Server) | Wireless access point — Provides Wi-Fi for phones, laptops etc. to join. |
| [**Pi-hole**](Networking#pi-hole) | Provides DNS, DHCP and ad-filtering for the LAN/Wi-Fi. |
| [**Samba share**](Software-Installation#samba-share) | Network file share of the project directory so you can edit `sccs.conf` from another computer. |

## Estimated cost (AUD)

Ballpark for a typical SCCS kit. Internet (Starlink, 5G etc.) is not included. See the [shopping list](Wiring-and-Hardware#shopping-list).

| Item | Est. |
|------|------|
| SCCS Core (assembled PCB + terminal plugs) | $665 |
| Raspberry Pi, microSD, tall header, standoffs | $200 |
| Touchscreen + Raspberry Pi to drive it | $350 |
| Victron SmartShunt | $220 |
| Victron SmartSolar | $350 |
| UniFi WAP | $300 |
| 20 m LED strip | $300 |
| Wiring | $200 |
| **Typical kit** | **~$2,600** |

---

<!-- wiki-nav -->

<p align="center">
<a href="Wiring-and-Hardware">Next: Wiring and Hardware →</a>
</p>
