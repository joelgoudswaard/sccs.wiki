Required components and wiring instructions.

## Shopping list

| Part | Role |
|------|------|
| Raspberry Pi 4 Model B/5 and MicroSD card (64GB is plenty) | Runs the SCCS software |
| [Raspberry Pi GPIO Tall Header](https://core-electronics.com.au/raspberry-pi-gpio-tall-header-2x20.html) | Because the SCCS is larger than the Raspberry Pi, the USB/network port prevents the Raspberry Pi from connecting to the 40-pin header properly. |
| M3.5 hex standoffs × 6 + nuts | Fasten the 3D-printed base to the PCB — any length. [Standoffs ](https://www.amazon.com.au/Female-Standoff-Spacer-Motherboard-M3-5x6x5/dp/B0F8B2FZFQ) · [M3.5 hex nuts](https://www.amazon.com.au/Dreneco-3-5mm-Stainless-Steel-Hexagon/dp/B08NWY9RNY) |
| M2.5 hex standoffs x 6 + nuts | For fixing the Raspberry Pi to the SCCS core. Buy a multipack as you will need to stack a few together to get the Raspberry Pi high enough to fit into the above GPIO tall header. [GeeekPi 220-piece M2.5 kit](https://www.amazon.com.au/GeeekPi-Standoffs-Assortment-Male-Female-Screwdriver/dp/B07PHBTTGV) |
| SCCS Core | Main circuit board that hosts the Raspberry Pi, GPS, lighting dimmers, relays etc. |
| RGBW LED strips | Or standard white LEDs if bug mode isn't being used |
| Victron SmartShunt | Battery SoC, current, voltage |
| Victron SmartSolar MPPT | Solar charge details |
| Waveshare 10.1" HDMI touchscreen (or similar) | Main UI |
| Radxa Rock 5C or Raspberry Pi 5 | Drives the touchscreen |
| Touchscreen mount | For mounting the touchscreen |
| 12–48 V PoE 5-port switch | Internal LAN/Wi-Fi for Raspberry Pi, screens, WAPs, Sonos |
| Phone hotspot, 5G modem, or Starlink | Internet |
| UniFi WAP(s) | For Wi-Fi |
| Cel-Fi GO | Optional 5G booster (not part of SCCS) |

Screw terminal plugs aren't shipped with the SCCS Core so you need to order them separately:

| Qty | Plug | For | Link |
|-----|------|-----|---------|
| 4 | Phoenix MSTB 2,5/ 2-ST-5,08 | 12 V in, water, analog 1, analog 2 | [1757019](https://www.digikey.com/en/products/detail/phoenix-contact/1757019/260379) |
| 2 | Phoenix MSTB 2,5/ 3-ST-5,08 | WS281X, temp sensors | [1757022](https://www.digikey.com/en/products/detail/phoenix-contact/1757022/260380) |
| 4 | Phoenix MSTB 2,5/ 5-ST-5,08 | Relay connectors | [1757048](https://www.digikey.com/en/products/detail/phoenix-contact/1757048/260382) |
| 4 | Phoenix MSTB 2,5/10-ST-5,08 | LED-channel connectors | [1757093](https://www.digikey.com/en/products/detail/phoenix-contact/1757093/260387) |
| 1 | Phoenix MSTB 2,5/16-ST-5,08 | Reed-switch connector | [1757158](https://www.digikey.com/en/products/detail/phoenix-contact/1757158/348777) |

A 12V power distribution box is a good idea — it makes it easy to add circuit protection and gives you a neat place to step down and distribute cables.

## Onboard hardware overview

### SCCS Core

The main circuit board needs to be manufactured by a fabrication house like JLCPCB. PCB design files are in the `/kicad` folder and are pre-populated with JLCPCB part numbers. Order SCCS Core PCB from JLCPCB by uploading the contents of the `/kicad/production` folder to JLCPCB. Get PCBA (assembly) done as well - you will receive a warning during the component placement stage that the same component is mapped to multiple parts. This is intentional, tick the checkboxes to include them in the build and continue.

Full schematics are available as a [PDF](SCCS-RPI-Schematics.pdf).

### Mounting the SCCS Core

There's a 3MF file in the `/kicad` folder for 3D printing a mount that comes with designated screw holes to fix the PCB to a surface. Use six M3.5 standoffs and nuts (any length) to stand the board off the mount. Use M2.5 standoffs and screws through the Pi's four mounting holes so it sits clear of the Core.

### Battery and solar

Connects to the SCCS via Bluetooth, VE.Bus would probably work too but is untested.

## Field wiring

Connect incoming/outgoing cables to the pluggable terminal blocks (not directly to the PCB headers). Any 5.08 mm COMBICON-compatible plug mates with the board; Phoenix MSTB 2,5/x-ST-5,08 is listed above. There's no strict requirement on cable size, but during testing:

- 0.75mm shielded figure-8 cable worked for reed switches. The terminals are not polarity sensitive.
- 4-core security cable worked for LED strips. Don't connect the blue channel — it's not supported by this project, and skipping it saves PWM channels. For RGB lighting, use the WS281X outputs instead.
- Size relay channel cables according to their load. 0.75mm figure-8 works up to 7–8A. The relays themselves are rated to 240V, but keep this board to 12V — running 240V through it is a bad idea.
- The analog inputs (water sensor etc.) are not polarity sensitive.
- 4-core shielded security cable worked for the 1-Wire bus.

Due to the electrically noisy environments these boards are installed in, the SCCS Core has generous signal filtering on the screw terminals. Even so, it's recommended to follow these guidelines for field cabling:

- All temp sensors on the 1-Wire bus must be daisy-chained (do not run each sensor back the PCB terminals). When a sensor is connected, a 220Ω resistor should sit in series with the DQ/data pin on the **spur/leg** to that sensor, not on the bus itself — if the resistor ends up in series with the bus, it's been wired wrong.
- Put 100nF ceramic capacitors across + and − of each temp sensor.
- Put a 220uF 16/25V electrolytic capacitor across 12V and GND at each LED strip.
- Put a 100nF 16/25V ceramic capacitor across 12V and GND at each LED strip (in parallel with the above capactitor).

The capacitors buffer PWM switching transients over the wire run, reduce flicker/sag at the strip end provide some high-frequency filtering.

Testing of temp sensors inside the fridge and freezer showed significant signal interference from the fridge compressor, so use shielded cable wherever possible.

## Raspberry Pi Connection Map

Everything is wired and labelled on the SCCS Core — this table is just for reference.

| GPIO | Physical | Function | Connects to |
|:---:|:--------:|:-----|:------------|
| 0 | 27 | UART2 TX | GPS RX |
| 1 | 28 | UART2 RX | GPS TX |
| 3 | 5 | 1-Wire bus | DS18B20 temperature sensors |
| 4 | 7 | UART3 TX | ESP32-1 RX |
| 5 | 29 | UART3 RX | ESP32-1 TX |
| 8 | 24 | UART4 TX | ESP32-2 RX |
| 9 | 21 | UART4 RX | ESP32-2 TX |
| 14 | 8 | UART1 | Onboard Bluetooth |
| 15 | 10 | UART1 | Onboard Bluetooth |
| 22 | 15 | Relay 1 | Floodlights |
| 10 | 19 | Relay 2 | Water pumps |
| 11 | 23 | Relay 3 | Lighting circuit |
| 6 | 31 | Relay 4 | Fridge/oven |
| 23 | 16 | Reed 1 | Kitchen panel |
| 24 | 18 | Reed 2 | Kitchen bench |
| 25 | 22 | Reed 3 | Storage panel |
| 7 | 26 | Reed 4 | Rear drawer |
| 12 | 32 | Reed 5 | Rooftop tent |
| 16 | 36 | Reed 6 | Spare |
| 20 | 38 | Reed 7 | Spare |
| 21 | 40 | Reed 8 | Spare |
| 18 | 12 | WS281X data out 1 | Addressable LED strip 1 |
| 27 | 13 | WS281X data out 2 | Addressable LED strip 2 |

---

<!-- wiki-nav -->

<p align="center">
<a href="Home">← Previous: Home</a>&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;<a href="Software-Installation">Next: Software Installation →</a>
</p>
