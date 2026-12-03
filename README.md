# Firefly Project

Recovery, configuration and calibration of a quadcopter for controlled flight, developed over three academic semesters. This document covers **Semester 1**.

> **Status:** Semester 1 completed · First flights: 07/10/2026 · Documented flight test: 26/10/2026 · Deadline: 01/12/2026

---

## Introduction

The project started with a pre-existing **F450 frame running ArduCopter**. It was discarded in the first weeks: the flight controller was damaged and oxidized. Serial monitor tests returned the following error, which prevented the controller from booting:

```
PANIC! Baro: internal sensor failed to respond
```

Development continued on a second airframe: a **DJI F330 frame with a DJI Naza-M Lite** flight controller. This is the platform documented in this repository.

---

## Semester 1 — Scope

| # | Task | Status |
|---|---|---|
| 1 | Component verification (motors, ESCs, battery) and replacement of faulty parts (transmitter and receiver) | Completed |
| 2 | Installation of the DJI driver and the Naza-M Lite Assistant, and firmware update | Completed |
| 3 | Configuration and calibration (receiver binding, ESC throttle range, Naza-M Lite Assistant setup) | Completed |
| 4 | Flight tests | Completed |
| 5 | Documentation (repair manual, bill of materials, course documents) | Completed |

**Objective:** perform short, controlled flights.

**Result:** short, controlled untethered flights were performed successfully. Documented flight test on 26/10/2026:

| Flight mode | Duration | Approximate height |
|---|---|---|
| GPS | 35 s | ~6 m |

---

## Hardware

| Component | Specification | Qty. |
|---|---|---|
| Frame | DJI F330 (Quad X), power distribution integrated in the bottom plate | 1 |
| Flight controller | DJI Naza-M Lite: main controller (MC), VU (Versatile Unit) and LED module | 1 |
| GPS/compass module | DJI, compatible with the Naza-M Lite | 1 |
| Motors | Brushless 2212 920KV | 4 |
| ESCs | EMAX SimonK 30A (2–4S, linear BEC 2 A/5 V) | 4 |
| Propellers | 8045 (2 CW + 2 CCW) | 4 |
| Battery | Turnigy LiPo 3S (11.1 V), 2200 mAh, 25–35C | 1 |
| Radio | HotRC HT-10A 2.4 GHz 10-channel transmitter + F-10A receiver | 1 |

Full list with estimated prices (USD and BRL) and actual costs: [`Hardware/BOM.xlsx`](Hardware/BOM.xlsx).

**Cost:** estimated replacement value of the aircraft and tools R$ 2,197.14; actual spending R$ 319.90 (transmitter + receiver R$ 250.00, propellers R$ 69.90). All other parts were reused.

---

## Flight controller configuration

| Parameter | Value |
|---|---|
| Mixer type | Quad-rotor X |
| Receiver type | Tradition (PWM, one cable per channel) |
| Channels | A–CH1 (roll), E–CH2 (pitch), T–CH3 (throttle), R–CH4 (yaw), U–CH5 (control mode) |
| Control modes (switch U) | GPS / Manual / ATTI |
| GPS location (X / Y / Z) | 0 / 0 / 0 cm (module directly above the MC) |
| Basic gains | Pitch 140%, Roll 140%, Yaw 100%, Vertical 110% |
| Attitude gains | Pitch 140%, Roll 140% |
| Failsafe | Landing |
| Motor cut-off type / idle speed | Intelligent / Recommended |
| Low voltage protection | ON, 3S LiPo: 11.55 V (LED warning), 11.10 V (descending) |
| IOC / Gimbal | OFF / OFF |

---

## Software environment

| Item | Configuration |
|---|---|
| OS | Windows (required by DJI tools) |
| Configuration software | DJI Naza-M Lite Assistant V1.0 |
| Driver | DJI WIN Driver 2.02 (`dji_vcom_driver11.inf`); unsigned, requires driver signature enforcement to be disabled during installation |

> The Naza-M Lite main controller is powered only by the flight battery, through the VU. The USB cable does not power it, so the battery must be connected (propellers removed) to configure the controller or update its firmware.

Download links and installation notes: [`Firmware/readme.md`](Firmware/readme.md)

---

## Repository structure

| Path | Contents |
|---|---|
| [`Docs/Repair instructions V1.pdf`](Docs/Repair%20instructions.docx) | Repair manual: component checks, driver and firmware, configuration, calibration and flight test |
| [`Docs/Pictures/`](Docs/Pictures/) | Photos and videos of the process and the flight tests |
| [`Docs/DIP/`](Docs/DIP/) | Course (DIP) documents: team formalization, pre-project, project draft, executive project and final report |
| [`Hardware/BOM.xlsx`](Hardware/BOM.xlsx) | Bill of materials with estimated prices (USD/BRL) and actual costs |
| [`Hardware/CAD/dji_f330/`](Hardware/CAD/dji_f330/) | F330 frame CAD model (SolidWorks part files, viewed in FreeCAD), sourced from [GrabCAD](https://grabcad.com/library/dji_f330_quadrotor-frame-1) |
| [`Hardware/Datasheets/`](Hardware/Datasheets/) | Naza-M Lite manual, ESC manual and reference links |
| [`Hardware/Diagrams/`](Hardware/Diagrams/) | Naza-M Lite wiring diagram |
| [`Firmware/`](Firmware/) | Software and driver download links and installation notes |

---

## Future work

The Semester 1 platform is a working baseline. Upgrades and further additions will be defined in the following semesters.
