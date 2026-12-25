# Phase 2: Digital Multimeter Bench Test Log

**Status:** In Progress — DC Voltage & Polarity Baseline Verified | MC-38 Closed-Loop Pending  
**Objective:** Verify DC low-voltage power sources, test Normally Closed (NC) door contact switching behavior (`MC-38`), and document baseline field diagnostic checks.  
**Equipment:** AstroAI DM6000AR True-RMS Digital Multimeter, 1.5V AA / AAA batteries, Duracell 9V battery, 12V DC power adapter (pending), MC-38 NC magnetic door contact.

---

## Pre-Test Safety Checks

* Confirm black probe is seated in `COM` and red probe is seated in `INPUT` (`VΩ`) — never in the `10A` current port for voltage or resistance checks.
* Confirm circuits are **completely de-energized (`0V`)** before switching the dial to resistance (`Ω`) or continuity (`)))`).
* Verify DC polarity (`+` / `-`) before connecting power to any access control panel, reader, or lock.

---

## 1. DC Voltage Verification (`V⎓` Setting)

*Dial set to DC Volts (auto-ranging on AstroAI DM6000AR; `20V` range if manual).*

| Test Item | Nominal Rating | Measured Voltage | Healthy Range | Status / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **AA Battery (Forward Polarity)** | `1.5V DC` | `+1.624 V` | `1.4V – 1.65V` | Pass — Fresh cell, positive polarity verified |
| **Duracell AAA (Reverse Polarity)** | `1.5V DC` | `-1.526 V` | `-1.4V – -1.65V` | Pass — Negative sign confirms reversed leads |
| **Duracell 9V Battery (Forward Polarity)** | `9.0V DC` | `+9.64 V` | `8.5V – 9.7V` | Pass — Fresh alkaline cell, positive polarity verified |
| **12V Power Adapter** | `12.0V DC` | `TBD` | `11.8V – 12.6V` | Pending |

---

## 2. MC-38 Door Contact Continuity & Resistance (`)))` / `Ω` Setting)

*Circuit de-energized prior to testing.*

| Door State | Magnet Position | Continuity Beep | Resistance (`Ω`) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Door Closed** | Together (Aligned) | Pending | Pending (`< 2 Ω` expected) | Next |
| **Door Open** | Separated (`> 1 in`) | Setup staged | `OL` (Open Loop expected) | In Progress |

---

## 3. Field Diagnostic Notes (Voltage Drop & Dead-Device Checks)

* **Dead-Device Isolation:** Measure `12V DC` at the power supply output first, then at the load terminals (maglock/panel). Good voltage at the PSU with `0V` at the load isolates the fault to an open relay, blown fuse, triggered FACP/REX break, or damaged conductor.
* **Voltage Drop Check:** Compare PSU output voltage against voltage at the device under load. A drop exceeding `~10%` (e.g., `12.2V` at PSU dropping below `10.8V` at a maglock) points to undersized wire gauge, excessive run length, or loose/corroded splices.
* **NC Contact Fault Isolation:** A constant `OL` reading while the door is closed indicates a misaligned magnet, open `22/2` run, or failed reed switch—triggering false "Door Held Open" alerts at the panel.

---

## 4. Verification Photos

**AA Forward Polarity Reading (`+1.624 V DC`):**
![AA Forward Polarity Reading (+1.624 V)](../photos/07_dc_aa_forward_reading.jpg)

**Duracell AAA Reverse Polarity Reading (`-1.526 V DC`):**
![AAA Reverse Polarity Reading (-1.526 V)](../photos/11_dc_aaa_reverse_reading.jpg)

**Duracell 9V Battery Test Bench Setup (Leads in `COM` / `INPUT`):**
![Duracell 9V Battery Test Bench Setup](../photos/12_dc_9v_bench_setup.jpg)

**Duracell 9V Forward Polarity Probe Placement (Red `+`, Black `-`):**
![Duracell 9V Forward Polarity Probe Placement](../photos/13_dc_9v_forward_probes.jpg)

**Duracell 9V Forward Polarity Reading (`+9.64 V DC`):**
![Duracell 9V Forward Polarity Reading (+9.64 V)](../photos/14_dc_9v_forward_reading.jpg)

**MC-38 Door Contact Open-Loop Setup (Magnet Separated):**
![MC-38 Open-Loop Bench Setup](../photos/04_mc38_open_loop_setup.jpg)
