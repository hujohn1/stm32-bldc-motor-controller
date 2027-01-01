# ICARUS

> **Disclaimer:** Revision A is currently in the testing phase, use at your own risk.

A compact 36V three-phase inverter for BLDC/PMSM motors, with Hall sensor inputs.

Last updated: Jan 1, 2027

![Front and back of the board](images/36V_Inverter_RevA_render_2027-01-01.png)

*Render, front and back*

This project is a spinoff of PoleZero's excellent EasyEDA design. It was inspired by my desire to learn about facets of power electronics.

It uses the venerable STM32 with C code (WIP).

It improves upon the reference design in the following ways:

- CAN communication
- Reverse polarity protection, a fuse and a TVS diode on the battery input
- XT30 battery connector
- OLED display
- About half the board area
- Shorter switching loop, about 30mm instead of 57mm

Total cost: about $70 per board

## Specifications

- **Voltage input:** 24-42V peak via an XT30-male
- **Voltage output:** 3 phase PWM
- **Dimensions:** 100x90mm
- **Stackup:** 4 layer, In1 solid gnd, In2 split power plane
- **Control:** hardware supports six step commutation or FOC

## Core architecture

- STM32F767 @ 216MHz, includes FPU
- Buck converter (12V), linear regulators (5V, 3.3V)
- UCC27211DR half bridge driver with low side 2mOhm current shunt and TLV2374 for signal amplification
- SQJQ466E 60V MOSFETs
- CAN transceiver
- EEPROM
- OLED display for easy readout
- RPP with a P-MOSFET

**Communication:** Robust, differential CAN communication for industrial, automotive, battery environments

**Debugging:** SWD headers

## Ordering

All gerbers/placement files are in [36V_Inverter_RevA_jlcpcb_2026-12-31](36V_Inverter_RevA_jlcpcb_2026-12-31/)

## Case

A 3D printable case is also included: [36V_Inverter_RevA_case_v3_2027-01-01.f3d](36V_Inverter_RevA_case_v3_2027-01-01.f3d). It snaps together for testing and screws shut with four M3 screws. Both parts are meant to be printed in PETG. The STL for the base is here: [36V_Inverter_RevA_base_petg_2027-01-01.stl](36V_Inverter_RevA_base_petg_2027-01-01.stl).

![Case, closed and with the lid off](images/36V_Inverter_RevA_case_v3_2027-01-01.png)

*Case, closed and with the lid off*

## How to Use

WIP

## Firmware

WIP
