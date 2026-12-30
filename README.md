# Low-Voltage Diagnostics & Structured Cabling Lab

**Status:** In Progress — Phase 1 Complete | Phase 2 Active | Phase 3 Active  
**Focus:** Electronic testing equipment, structured cabling (Cat6 / T568B), access control schematics, safety compliance, and field verification for commercial physical security systems.

## Objective

Build and document repeatable troubleshooting workflows for low-voltage security hardware, including DC power diagnostics, circuit continuity checks, Ethernet cable termination, and contractor work verification.

---

## Phase 1 Deliverable: Access Control Wiring Schematic

Point-to-point single-door commercial access control diagram illustrating a 12V DC fail-safe maglock circuit:

![Access Control Wiring Schematic](diagrams/01_access_control_door_wiring.png)

* **Red (+12V Lock Power — Series Fail-Safe Chain):** Runs from the 12V DC Power Supply through the Fire Alarm Relay (FACP - NC), Access Control Panel (COM/NC), and REX Push-to-Exit Button before reaching the 12V Maglock. Opening any switch immediately cuts power and releases the door for life-safety egress.
* **Black (GND Return & Panel Power):** Completes the DC circuit back to the power supply and provides dedicated power to the panel.
* **Blue (22/6 Shielded Data):** Bidirectional power and credential data connection between the Card Reader and Access Control Panel (drain wire grounded at panel end only).
* **Green (Supervision & Exit Inputs):** MC-38 Door Contact (22/2 NC Loop) monitors door open/closed state, while REX Input notifies the panel of an authorized exit to prevent false "Door Forced Open" alarms.

---

## Structured Cabling Reference: Cat6 T568B Pinout

Straight-through TIA-568B RJ45 pinout reference and field termination standards for Cat6 Ethernet runs (PoE IP cameras, network switches, and IP access control panels):

![Cat6 T568B Pinout Reference](diagrams/02_t568b_pinout_reference.png)

---

## Bench Verification Snapshots (In Progress)

Baseline DC voltage, polarity verification, and hardware staging completed using an AstroAI DM6000AR True-RMS digital multimeter and AMPCOM structured cabling toolkit:

| Check | Meter Mode | Recorded Result | Status |
| :--- | :--- | :--- | :--- |
| AA Battery (Forward Polarity) | DC Volts (V⎓) | +1.624 V | Verified |
| Duracell AAA (Reverse Polarity) | DC Volts (V⎓) | -1.526 V | Verified |
| MC-38 Door Contact (Open Loop) | Continuity / Ω | Setup staged (magnet separated) | In Progress |
| MC-38 Door Contact (Closed Loop) | Continuity ()))) | Magnet-aligned audible continuity check | Next |

![AA Forward Polarity Reading (+1.624 V)](photos/07_dc_aa_forward_reading.jpg)

![AAA Reverse Polarity Reading (-1.526 V)](photos/11_dc_aaa_reverse_reading.jpg)

![MC-38 Open-Loop Bench Setup](photos/04_mc38_open_loop_setup.jpg)

### Phase 3 Progress: `PATCH-01` — Cat6 T568B Cable Prep (In Progress)

Single-end custom re-termination of a ~2 ft Cat6 UTP practice lead (retaining one factory-terminated T568B plug for single-variable fault isolation during continuity testing). Detailed steps tracked in `logs/cat6_termination_log.md`.

* **Bench Staging:** Verified AMPCOM crimper, tester, rotary stripper, flush cutters, RJ45 pass-through plugs, boots, and Cat6 stock before cutting.  
  ![PATCH-01 Bench Setup](photos/%E2%80%8B01-bench-setup.jpg)
* **Cable Cut:** Separated a ~2 ft practice section with the crimper's flat cutting blade while keeping one known-good factory plug intact.  
  ![PATCH-01 Cable Cut](photos/%E2%80%8B02-cable-cut.jpg)
* **Outer Jacket Strip:** Removed ~1.5 in of PVC jacket with the rotary stripper; inspected all four twisted pairs with zero insulation nicks.  
  ![PATCH-01 Jacket Strip](photos/%E2%80%8B03-jacket-strip.jpg)
* **Pair Separation & Spline Exposure:** Fanned out all four pairs to isolate the white plastic center spline ahead of flush-trimming, T568B alignment, crimping, and 1–8 tester verification.  
  ![PATCH-01 Spline Exposed](photos/%E2%80%8B04-spline-exposed.jpg)

---

## Lab Checklist

### Phase 1: Blueprints & Field Documentation (Complete)
- [x] Define lab scope, bill of materials, and testing workflow
- [x] Draw point-to-point access control wiring diagram (12V PSU, FACP fire drop, panel relay, card reader, REX button, fail-safe maglock, MC-38 door contact)
- [x] Draw Cat6 T568B straight-through RJ45 pinout and field termination reference
- [x] Publish Contractor Verification Checklist (electrical safety & site closeout) and Low-Voltage & Cabling Diagnostics Reference

### Phase 2: Digital Multimeter Diagnostics (In Progress)
- [ ] Measure and log DC voltage & polarity readings (1.5V AA/AAA complete; 9V and 12V pending) in `logs/multimeter_bench_tests.md`
- [ ] Perform de-energized resistance and audible continuity tests on cables, switches, and MC-38 door contact (open-loop staged; closed-loop pending)
- [ ] Document voltage-drop and dead-device troubleshooting steps with verification photos

### Phase 3: Structured Cabling & Termination (In Progress)
- [ ] Terminate a Cat6 patch cable using the T568B wiring standard in `logs/cat6_termination_log.md` *(Phase 1 cable prep complete; RJ45 crimp & continuity test pending)*
- [ ] Punch down a Cat6 keystone wall jack using a 110 punch-down tool
- [ ] Verify pin-to-pin (1–8) continuity using an RJ45 cable tester and log pass/fail results

---

## Tools & Materials

| Category | Equipment |
| :--- | :--- |
| Electronic Testing | AstroAI DM6000AR True-RMS Digital Multimeter (DC Voltage, Resistance, Continuity), MC-38 NC Magnetic Door Contact, 1.5V / 9V / 12V DC Test Sources |
| Cabling & Termination | AMPCOM RJ45 Pass-Through Crimp Tool, 110 Punch-Down Tool, Cable Stripper, AMPCOM RJ45/RJ11 Cable Tester |
| Consumables & Safety | Cat6 Cable, RJ45 Connectors, Cat6 Keystone Jack, Flush Cutters, Safety Glasses |
| Documentation | draw.io (Schematics), Markdown Test Logs & Checklists |

---

## Repository Structure

* `diagrams/` — Access control schematic (`01_access_control_door_wiring.png`) and T568B pinout reference (`02_t568b_pinout_reference.png`)
* `docs/` — Low-Voltage & Cabling Diagnostics Reference (symptom, root cause, and isolation matrix)
* `logs/` — Contractor Verification Checklist, Digital Multimeter Bench Test Log (`multimeter_bench_tests.md`), and Cat6 Termination Log (`cat6_termination_log.md`)
* `photos/` — Bench verification photos of multimeter readings, MC-38 sensor setup, Phase 3 cabling tools, and `PATCH-01` cable prep

*Repository is actively updated as each phase is completed.*
