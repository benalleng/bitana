# Bitana

**Bitana** (bitaxe + katana) is a [Bitaxe Gamma](https://github.com/bitaxeorg/bitaxeGamma) (BM1370) rebuilt as an
[Uptime Lab Compute Blade](https://github.com/uptime-lab/computeblade) board. It is powered by PoE (Silvertel Ag5405)
and uses wired Ethernet (WIZnet W5500) instead of Wi-Fi. One blade goes in each double-width BladeRunner bay, with a
custom heatsink on M2.5 studs.

* Status: **rev 0.1, unvalidated prototype.** Firmware changes (W5500 Ethernet, PoE power cap) are not done yet.
* Design notes, BOM decisions and checks: [`doc/computeblade-port.md`](doc/computeblade-port.md)
* Fab files and order notes: [`Manufacturing Files/`](Manufacturing%20Files/README.md)
* Schematic: [`bitana-schematic.pdf`](bitana-schematic.pdf) (KiCad project `bitana.kicad_pro`)

## Attribution and license

Bitana is a derivative of the Bitaxe Gamma 601 by bitaxeorg and is released under the same license,
CERN-OHL-S-2.0 (see `LICENSE`). It is not an official Bitaxe product. The Ag5405 3D model is extracted from the
Compute Blade CAD (CC BY-SA 4.0); see `3d/Silvertel_Ag5405.stpZ.README.txt`.

The upstream Bitaxe Gamma readme follows unchanged for reference.

---

```
Open Source is Intrinsic to Bitcoin
```
# The bitana
bitana is a modification to the bitaxe, a fully open source Bitcoin ASIC miner aimed at decentralizing mining. This is based specifically on the bitaxeGamma, the 5th major revision of the bitaxe that now includes the BM1370 ASIC from the Antminer S21 Pro

![bitana assembled](doc/bitana_blade.png)

## Goals
- **Easy**: Just plug it in and mine Bitcoin over POE ethernet. No external computer needed.
- **Practical**: low cost, low noise, low power, low maintenance. You can run this at home.
- **ASIC Power**: High efficiency and hashrate, based on the latest and greatest Application Specific Integrated Circuits.
- **Versatile**: Mine to any StratumV1 pool, Lottery mine, Solo mine, Or hack it to do whatever you want.
- **Bitcoin Ethos**: Fully open source, permissionless and decentralized to support the worldwide freedom money.

## ASIC
At the heart of the bitaxeGamma is a BM1370 Bitcoin mining ASIC from the Antminer S21 Pro from Bitmain. It's not open source.

- Bitmain claims the BM1370 has 15 J/TH efficiency. We can get pretty close to that with the BitaxeGamma
- The Antminer S21 Pro has a nominal hashrate of 234 TH/s. There are 3 hashboards with 65 chips each, for a total of 195 chips. The bitaxeGamma has a single one of these chips. That means _about_ 1.2 TH/s per bitaxeGamma. Initial testing looks good!
- The BM1370 is brand new and isn't available individually yet. The best place to get these chips is right out of a S21 Pro.
- The BM1370 has a different footprint and pinout from the BM1368, BM1366, BM1397 and BM1387 in previous bitaxe.

## Current Status
- BitaxeGamma 600 is working well and has been released! Hopefully the changes in the firmware to make this work with bitana are minimal
- In addition to higher hashrate, the Gamma also uses more power. Please pay attemtion to hash frequency and voltage settings as it's much easier to overheat, especially when using the stock heatsink and fan.
- BM1370 firmware support has been added to [esp-miner](https://github.com/skot/esp-miner)
- Be sure to check the [HW issues](https://github.com/skot/bitaxe/issues) for known bugs, reworks and errata.
- This is an _advanced_ build! You can do it, but if you're not looking for a project, it might be best to buy one pre-assembled from one of the [many sellers](https://bitaxe.org/legit.html). Check [Skot's method](assembly.md) of hand assembling PCBs.

## PCB Hardware
This repo contains all of the design files for the PCB. [KiCAD](https://www.kicad.org/) software is used. There is a BOM file for all of the components that get soldered to the PCB. 

- Order PCBs from your favorite PCB shop, like [JLCPCB](https://jlcpcb.com), [SeeedStudio](https://www.seeedstudio.com/fusion_pcb.html), or [PCBWay](https://www.pcbway.com)
    - Gerbers are in the `Manufacturing Files` dir. PCBs are 4-layer, 6mil trace/space and 0.3mm hole compatible. 1oz outer / 0.5oz inner layer thickness works well.
    - Make sure to order stencils too. These are the "paste" layers in the gerbers folder. one for top and one for bottom.
- All PCB parts except the ASIC are available from [DigiKey](https://www.digikey.com/en/products) and others. You can find Digikey part numbers on the DK tab of the BOM

## Extra Hardware
There are a few other hardware components that are needed for a complete bitaxe.

- **Heatsink**
	- This must be a custom heatsink to fit inside of the computeblade node space
- **Fan**
	- You **must** have active cooling on the bitaxe. The heatsink alone is not enough.
	- The Bitana has a connector for a 4pin, 5V PWM fan. 40mm square, 20mm thick fans work nicely with the suggested heatsink. Make sure to get a 5V fan! 12V spin, but slowly overheating your Bitaxe..
	- The power draw of the bitana means that only one node can fit per sqaure 43mmx43mm space instead of the normal 2 nodes. This means that the bitana will attach to input 1 on the fan unit. https://docs.computeblade.com/fan-unit
- **Thermal compound**
	- Use a good quality thermal compound between the heatsink and ASIC. [Thermal Grizzly Kryonaut](https://www.amazon.com/Thermal-Grizzly-Kryonaut-Grease-Paste/dp/B011F7W3LU) has been known to work well.  
- **Power Supply**
	- This is powered with POE+ up to 30W so no overclocking is possible. In the future we might explore POE++ for higher power draw but we will need to consider more cooling potential in that case.
- **Stand**
	- The node will fit in the bladerunner as a standard 2 node space https://docs.computeblade.com/bladerunner

## Firmware
- The [ESP-Miner](https://github.com/skot/ESP-Miner) has initial support for the BM1370 ASIC. Improvements are ongoing.
- To support POE and ethernet we will need to make a fork of this repo to get this working.



### ESP32 Programming Requirements
- As of the bitaxeUltra, all ESP32 programming is done through a USB-C cable and connector on the bitaxe. See [ESP-Miner](https://github.com/skot/ESP-Miner) for more details.

## More Information
- Project page at [bitaxe.org](https://bitaxe.org)
- [Open Source Miners United](discord.gg/osmu) Discord chat
- [building.md](building.md) for PCB ordering tips
- [assembly.md](assembly.md) for assembly tips
- [computeblade docs](https://docs.computeblade.com/) Housing and reference material
