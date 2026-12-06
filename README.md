# Photonic Probe Station

**[Open the interactive 3D model →](https://dashcodehub.github.io/photonic-probe-station/)**

A silicon-photonics probe station for a university lab, designed from catalog parts. The model places every part and
routes every cable to scale; click anything to see what it does and what it connects to. A write-up below the model
explains the design choices.

> This is the design, before the build. Nothing here is a measured result.

## What it does

- Tests bare silicon-photonic chips at 1550 nm through vertical grating couplers
- Couples through one 8-channel polarization-maintaining fiber array (127 µm pitch, 8° polish)
- Lands one RF probe and two DC probes on the chip pads, with no wire bonding or carrier board
- Drives modulators and reads detectors up to about 5 GHz with an RFSoC board
- Holds the chip at a set temperature and accepts chips from more than one foundry

## In the model

- **Seven part groups**, as numbered tabs: light and fiber, fiber positioning, chip stage, chip interface,
  drive and readout, imaging, general setup
- **Every cable routed**: PM fiber, single-mode fiber, RF coax, motor and piezo lines, USB, vacuum and mains
- **Design findings**: problems that only showed up once everything was placed to scale, such as height mismatches,
  fiber headroom, cables on the rotating stage and a camera view blocked by the fiber array
- **Design-for-test rules** for chips meant for this station

## Run it locally

Download `index.html` and open it in a browser. It loads three.js from a CDN, so it needs an internet connection.

## Author

Priyabrata Dash, Ph.D. student in Computer Engineering, LUCENT Lab, The University of Texas at San Antonio.
