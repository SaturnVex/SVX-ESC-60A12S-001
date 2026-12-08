<p align="center"><strong>SATURNVEX · MOTOR DRIVE</strong></p>

<!-- Full-width cover image; GitHub constrains content to the README panel width. -->
<p align="center"><img src="assets/images/SVX-ESC-60A12S-001-Cover.jpg" width="100%" alt="SVX-ESC-60A12S-001 ESC 12S / 60 A Power Stage overview and features"></p>

# SVX-ESC-60A12S — ESC 12S / 60 A Power Stage

*SaturnVex™ — embedded hardware, firmware and Edge AI platforms*

A three-phase BLDC / PMSM inverter power stage for 12S battery systems. It uses six 100 V MOSFETs, a 100 V smart gate driver with SPI configuration, three low-side shunts for FOC current feedback and voltage sensing for the DC bus and each phase. Control and sense signals are brought out on two 2 × 7 headers for an external MCU controller.

This is a power-stage board: it has no MCU and no firmware of its own. The repository contains the feature list, the real product photographs and the mechanical CAD data.

## Product photographs

<p align="center">
  <img src="assets/images/SVX-ESC-60A12S-001-Photo-1.jpg" width="48%" alt="SVX-ESC-60A12S-001 real product photo, component side">
  <img src="assets/images/SVX-ESC-60A12S-001-Photo-2.jpg" width="48%" alt="SVX-ESC-60A12S-001 real product photo, bus-bar side">
</p>

## Product specifications

| Item | Specification |
|---|---|
| Product code | `SVX-ESC-60A12S-001` |
| Product category | Three-phase BLDC / PMSM ESC power stage |
| Design target | 12S battery, 60 A continuous (design rating) |
| Power MOSFETs | 6 × Infineon IPT015N10N5, 100 V |
| Gate driver | 100 V gate driver, 9 – 75 V VM supply, six PWM inputs, SPI, nFAULT, three current-sense amplifiers, integrated 350 mA buck |
| Current sensing | 3 × 0.5 mΩ low-side shunts |
| Voltage sensing | DC bus (VSENBUS) and three phase voltages (VSENA/B/C) through divider networks |
| DC bus | 3 × 1000 µF / 100 V bulk capacitors with ceramic decoupling, TVS clamp |
| Logic supply | 3.3 V rail from an on-board buck converter |
| Controller interface | H6 (2 × 7): INHx / INLx, SDO / SDI / SCLK / SCS_GAIN, ENABLE, 3V3, PGND · H5 (2 × 7): ISENA/B/C, VSENBUS, VSENA/B/C, FAULT |
| Power connections | BAT+ / BAT− and MA / MB / MC solder pads, bus bars on the DC link |
| Protection (driver) | MOSFET V<sub>DS</sub> and shunt over-current, VM / charge-pump / gate-supply undervoltage, gate fault, over-temperature; fault reported on nFAULT and SPI |
| Board | 55.3 × 81.0 mm, 4-layer PCB |

## Documentation

| Resource | File |
|---|---|
| **Product feature list** | [Open PDF](docs/SaturnVex_SVX-ESC-60A12S-001_Feature_List_EN.pdf) |
| **Product photographs** | [Component side](assets/images/SVX-ESC-60A12S-001-Photo-1.jpg) · [Bus-bar side](assets/images/SVX-ESC-60A12S-001-Photo-2.jpg) |
| **Mechanical CAD (55.3 × 81.0 mm)** | [CAD files / STEP](cad/README.md) |
| **Download all available documentation and CAD** | [Download complete package](downloads/SVX-ESC-60A12S-001_Complete_Resources.zip) |


## CAD data

**Nominal PCB dimensions: 55.3 × 81.0 mm.** Download the original [STEP model](cad/SVX_ESC_60A12S_001.step) for mechanical integration.

<p align="center"><img src="cad/SVX_ESC_60A12S_001_CAD_3D_View.jpg" width="50%" alt="SVX-ESC-60A12S-001 mechanical CAD rendering"></p>

## Complete download

[**Download the feature list, STEP CAD, cover image and product photographs**](downloads/SVX-ESC-60A12S-001_Complete_Resources.zip).

You can alternatively use **Code → Download ZIP** in GitHub to download the repository.

## Notes

- “12S / 60 A” is the design target. Continuous current, thermal behaviour, wiring and battery range must be verified in the complete system before they are quoted as ratings.
- The 100 V rating of the driver and MOSFETs does not by itself set the safe operating voltage of the whole board; allow margin for bus transients and regeneration.
- The gate driver has no DC-bus over-voltage shutdown: the controller firmware must limit regenerative braking using the bus-voltage measurement, coordinated with the battery / BMS limits.

---
© 2026 **SaturnVex™** · [www.saturnvex.com](https://www.saturnvex.com)
