# Phase 2: Digital Multimeter Bench Test Log

**Status:** Pending Bench Measurements  
**Objective:** Verify DC low-voltage power sources, test Normally Closed (NC) door contact switching behavior (`MC-38`), and document baseline field diagnostic checks.  
**Equipment:** Digital Multimeter (DMM), `1.5V` battery, `9V` battery, `12V DC` power adapter, `MC-38` NC magnetic door contact.

---

## Pre-Test Safety Checks
- Confirm black probe is seated in `COM` and red probe is seated in `VΩmA` (never in the `10A` current port for voltage/resistance checks).
- Confirm circuits are **completely de-energized (`0V`)** before switching the dial to resistance (`Ω`) or continuity (`🔊`).
- Verify DC polarity (`+` / `-`) before connecting power to any access control panel, reader, or lock.

---

## 1. DC Voltage Verification (`V⎓` Setting)
*Dial set to DC Volts (`20V` range if manual).*

| Test Item | Nominal Rating | Measured Voltage | Healthy Range | Status | Photo Proof |
| :--- | :---: | :---: | :---: | :---: | :--- |
| AA / AAA Battery | `1.5V DC` | `TBD` | `1.45V – 1.65V` | Pending | [Pending](../photos/01_dmm_1_5v_battery.jpg) |
| 9V Battery | `9.0V DC` | `TBD` | `8.5V – 9.6V` | Pending | [Pending](../photos/02_dmm_9v_battery.jpg) |
| 12V Power Adapter | `12.0V DC` | `TBD` | `11.8V – 12.6V` | Pending | [Pending](../photos/03_dmm_12v_psu.jpg) |

---

## 2. MC-38 Door Contact Continuity & Resistance (`🔊` / `Ω` Setting)
*Circuit de-energized prior to testing.*

| Door State | Magnet Position | Continuity Beep | Measured Resistance | Expected State (NC) | Status | Photo Proof |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Door Closed | Together (Aligned) | Pending | `TBD` | Closed (`< 2 Ω`) | Pending | [Pending](../photos/04_mc38_closed_continuity.jpg) |
| Door Open | Separated (`> 1 in`) | Pending | `TBD` | Open (`OL`) | Pending | [Pending](../photos/05_mc38_open_ol.jpg) |

---

## 3. Field Diagnostic Notes (Voltage Drop & Dead-Device Checks)
- **Dead-Device Isolation:** Measure `12V DC` at the power supply output first, then at the load terminals (maglock/panel). Good voltage at the PSU with `0V` at the load isolates the fault to an open relay, blown fuse, triggered FACP/REX break, or damaged conductor.
- **Voltage Drop Check:** Compare PSU output voltage against voltage at the device under load. A drop exceeding `~10%` (e.g., `12.2V` at PSU dropping below `10.8V` at a maglock) points to undersized wire gauge, excessive run length, or loose/corroded splices.
- **NC Contact Fault Isolation:** A constant `OL` reading while the door is closed indicates a misaligned magnet, open `22/2` run, or failed reed switch—triggering false "Door Held Open" alerts at the panel.

