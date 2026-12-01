🇬🇧 English | [🇮🇹 Italiano](README.it.md) | [🇹🇷 Türkçe](README.tr.md)

# Glysolid LoRa Node 📡

A tiny, cheap and **stackable** LoRa node built inside a hand-cream tin. It is a mini transmitter you can use with **MeshCore**, **Meshtastic**, **LoRa Italia** and any other firmware compatible with the **Heltec WiFi LoRa 32 V3** (or similar boards of the same size that fit in the tin).

![Finished node with external antenna](images/01-finished-node.jpg)

## Features

- Cheap, sturdy and easy-to-find enclosure (a hand-cream tin)
- External antenna through an **SMA panel connector**
- Powered by a **18650 Li-ion cell** with a battery holder
- Power **on/off slide switch** on the side of the tin
- Tins are **stackable**: you can build several nodes and pile them up
- No 3D printer needed, only basic tools

## Compatible software

Anything that runs on the Heltec V3 (or similar boards), for example:

- [Meshtastic](https://meshtastic.org)
- MeshCore
- LoRa Italia

Follow the official instructions of each project to flash the firmware.

## Parts list

| Component | Qty | Notes |
|---|---|---|
| Hand-cream tin (Glysolid "Crema Mani Classica") | 1 | Empty and cleaned |
| Heltec WiFi LoRa 32 V3 (or similar board of the same size) | 1 | Use the version for your region (868 MHz in Europe) |
| 18650 Li-ion cell | 1 | Preferably a **protected** cell from a reliable brand |
| Single-cell 18650 holder with wires | 1 | |
| Slide switch (small, 3 terminals) | 1 | |
| SMA panel (bulkhead) connector | 1 | Must match your antenna type (SMA / RP-SMA) |
| u.FL (IPEX) to SMA pigtail cable | 1 | Connects the board to the SMA connector |
| LoRa antenna with SMA connector | 1 | Same frequency band as the board |
| Hookup wire, solder, heat-shrink tubing | | |
| Hot glue or double-sided tape | | To fix the holder and the board |

## Tools

- Soldering iron and solder
- Wire cutter / stripper
- Drill with step bit **or** a soldering iron tip to melt the holes (see below)
- Multimeter (strongly recommended)
- Dish soap, isopropyl alcohol, paper towels
- Safety glasses, gloves, ventilation (fan / open window)

## ⚠️ Safety first

- **Never transmit without an antenna connected.** It can damage the radio. Connect the antenna *before* powering on.
- **Check battery polarity with a multimeter** before connecting anything. Cables and holders sometimes have reversed colors or connectors.
- 18650 cells can be dangerous if shorted, punctured or overcharged. Use good quality cells, do not leave them charging unattended and never let the + and − wires touch.
- Melting plastic releases fumes: work **outdoors or with strong ventilation**, avoid breathing the fumes, wear safety glasses.
- Soldering irons and melted plastic cause burns. Keep the iron on its stand.
- Respect the local radio regulations (frequency, power limits, region setting in the firmware).

## Build steps

### 1. Clean the tin

1. Remove all cream residue with a spoon or paper towel.
2. Wash the tin and the lid with hot water and dish soap.
3. Wipe the inside with a little isopropyl alcohol to remove the greasy film (test on a small area first).
4. **Dry completely** before putting any electronics inside.

### 2. Make the holes

You need two holes in the wall of the tin: one for the **SMA connector** and one for the **switch**. Measure your own parts first: the SMA panel connector usually needs a hole of about 6.5 mm (check the thread diameter), and the switch needs a small rectangular slot.

**Option A: drill**
- Mark the position and use a small pilot hole first, then a step bit.
- Use low speed and hold the tin firmly, since the plastic can crack.
- Remove burrs with a knife or sandpaper.

**Option B: melt the hole with a soldering iron** (the method used in this project)
- Use an iron tip you do not mind dirtying, at a moderate temperature.
- Press gently and let the plastic melt, rotating to widen the hole.
- Do it with **strong ventilation or outdoors**, wear glasses, and let the plastic cool before testing the fit.
- Clean the edges with a knife afterwards.

### 3. Mount the SMA connector

1. Insert the SMA panel connector through the hole from the inside.
2. Add the washer and tighten the nut on the outside.
3. Connect the u.FL pigtail to the board only at the end (the u.FL connector is fragile, so do not pull it).
4. Keep the cable tidy and fix it with a drop of hot glue to avoid stress on the connector.

![SMA panel connector inside the tin](images/04-sma-bulkhead-connector.jpg)

### 4. Place the battery holder

1. Fix the 18650 holder inside the tin with hot glue or double-sided tape.
2. Leave room for the board and the cables.
3. Do **not** insert the battery yet.

### 5. Wire the switch

The switch is put in series with the **positive (+)** wire of the battery, so that it cuts the power to the board.

1. Cut the positive wire of the battery holder in two.
2. Solder one end to the **central terminal** of the slide switch and the other end to **one of the side terminals**. The third terminal stays unused.
3. Protect the joints with heat-shrink tubing or insulating tape.
4. Check with a multimeter that the circuit opens and closes correctly.
5. Fix the switch in its slot (hot glue).

![Slide switch with soldered wires](images/05-switch-soldering.jpg)

> **Note:** since the switch cuts the battery completely, the battery will **not charge** with the switch OFF. Set it to ON while charging through USB-C.

### 6. Connect the board

1. Connect the battery **negative (−)** to the board GND/battery − and the wire coming from the switch to the board battery +. Use the battery connector of the board or solder carefully on the right pads.
2. Connect the u.FL pigtail to the antenna connector of the board.
3. Screw the antenna on the SMA connector.
4. Fix the board in place with a small amount of hot glue or double-sided tape.

![Inside the node: board, holder and wiring](images/03-inside-wiring-closeup.jpg)

### 7. Test and close

1. Insert the battery and slide the switch to ON: the display should light up.
2. If it does not, switch off immediately and check polarity and solder joints.
3. Flash the firmware **before closing** the tin (see below).
4. Close the lid.

![Assembled node, overview](images/02-assembled-overview.jpg)

## Software

1. Connect the board to your computer with a USB-C cable (switch ON, antenna connected).
2. Flash the firmware of your choice (Meshtastic, MeshCore, LoRa Italia...) following its official guide.
3. Set the correct **region** (for example EU_868 in Europe).

## Stacking

The tins can be piled on top of each other, so you can build several nodes (for example one for each purpose or frequency) and keep them in a compact stack.

## Troubleshooting

| Problem | Possible cause |
|---|---|
| The board does not turn on | Reversed polarity, bad solder joint, empty battery, switch OFF |
| The battery does not charge | Switch is OFF (it disconnects the battery) |
| Poor range | Wrong antenna band, loose SMA/u.FL connector, antenna close to metal |
| Board gets hot or smells | Disconnect the battery immediately and check for short circuits |

## Contributing

Improvements, translations and photos of your own builds are welcome: open an **Issue** or a **Pull request**.

## License

This work (documentation, photos and instructions) is released under **Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**. See [LICENSE](LICENSE).

## Disclaimer

This is an independent hobby project. Glysolid is a trademark of its respective owner and this project is not affiliated with or endorsed by it. You build and use it at your own risk.

Author: [YOUR NAME / GITHUB USERNAME]
