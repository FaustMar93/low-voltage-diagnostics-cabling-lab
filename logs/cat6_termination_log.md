# Phase 3: Cat6 Structured Cabling & Termination Log

**Status:** In Progress — AMPCOM Tester Baseline Verified | Bench Terminations Next  
**Standard:** TIA-568B (Straight-Through)  
**Equipment:** Cat6 UTP Cable (`26 AWG` Bare Copper), Cat6 Pass-Through RJ45 Connectors, Monoprice Cat6 Keystone Jack, AMPCOM AM-728 RJ45 Crimp Tool, AMPCOM 110 Punch-Down Tool, Rotary Cable Stripper, Flush Cutters, AMPCOM RJ45 Cable Tester (powered by verified `+9.64 V` Duracell 9V battery).

---

## Bench Tools & Materials
![Phase 3 Structured Cabling Tools and Materials](../photos/00_phase3_tools_and_materials.jpg)

* **Crimper:** AMPCOM AM-728 Pass-Through RJ45 Crimping Tool
* **Cable Tester:** AMPCOM Main/Remote RJ45/RJ11 Continuity Tester
* **Punch-Down & Prep:** AMPCOM 110 Punch-Down Tool, Rotary Cable Stripper, Flush Cutters
* **Hardware:** Cat6 UTP Cable (`26 AWG` Bare Copper), Cat6 Pass-Through RJ45 Plugs, Monoprice Cat6 110 Keystone Jack

---

## Pre-Termination Standards & Safety
- Wear safety glasses when trimming copper conductors and flush-cutting cable ties.
- Maintain wire pair twists within `0.5 in` (`13 mm`) of RJ45 pins and keystone IDC blades to minimize crosstalk.
- Seat the outer Cat6 jacket fully inside the RJ45 strain-relief bar before crimping.
- Clear all stripped jacket scraps and copper clippings from the work area after termination.

---

## 1. Cable Tester Baseline Verification (Factory Patch Cable)

| Test ID | Cable Type | Power Source | Tester Result (Pins 1–8) | Shield (`G`) LED | Status | Photo Proof |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `BASELINE-01` | Factory Cat6 UTP Patch Cable | Duracell 9V (`+9.64 V`) | `1–8` Sequential Match (MAIN & REMOTE) | Off (Expected for UTP) | **Pass** | [View Photo](../photos/16_ampcom_tester_baseline_pass.jpg) |

---

## 2. Cat6 Patch Cable Termination (T568B)

| Cable ID | Standard | Jacket Crimped in Strain Relief | Twists `≤ 0.5 in` | Tester Result (Pins 1–8) | Status | Photo Proof |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `PATCH-01` | `T568B` | Pending | Pending | Pending | Pending | [Pending](../photos/17_cat6_t568b_crimp.jpg) |

---

## 3. Cat6 Keystone Wall Jack Punch-Down (110 Block)

| Jack ID | Standard | Pairs Seated Cleanly (No Nicked Copper) | Excess Conductors Trimmed Flush | Tester Result (Pins 1–8) | Status | Photo Proof |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `JACK-01` | `T568B` | Pending | Pending | Pending | Pending | [Pending](../photos/18_cat6_keystone_punchdown.jpg) |

---

## 4. Cable Tester Pass / Fail Verification & Photos
- **Pass Criteria:** Tester LEDs illuminate sequentially `1` through `8` on both MAIN and REMOTE units with no opens, shorts, reversed pairs, or split pairs.
- **Custom Cable Tester Verification Photo:** [Pending](../photos/19_rj45_tester_pass.jpg)

**AMPCOM RJ45 Cable Tester Baseline Pass (Factory Cat6 UTP, MAIN & REMOTE Synced):**
![AMPCOM Cable Tester Baseline Pass](../photos/16_ampcom_tester_baseline_pass.jpg)
