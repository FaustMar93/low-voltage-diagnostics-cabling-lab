# Low-Voltage Diagnostics & Structured Cabling Lab

**Status:** In Progress — Phase 1 Complete / Phase 2 Active  
**Focus:** Electronic testing equipment, structured cabling (Cat6), access control schematics, and field verification for commercial physical security systems.

## Objective
Build and document repeatable troubleshooting workflows for low-voltage security hardware, including DC power diagnostics, circuit continuity checks, Ethernet cable termination, and contractor work verification.

---

## Phase 1 Deliverable: Access Control Wiring Schematic

Point-to-point single-door commercial access control diagram illustrating a **12V DC fail-safe maglock** circuit:
- **Red (`+12V` Lock Power — Series Fail-Safe Chain):** Runs from the `12V DC Power Supply` through the `Fire Alarm Relay (FACP - NC)`, `Access Control Panel (COM/NC)`, and `REX Push-to-Exit Button` before reaching the `12V Maglock`. Opening any switch immediately cuts power and releases the door for life-safety egress.
- **Black (`GND` Return & Panel Power):** Completes the DC circuit back to the power supply and provides dedicated power to the panel.
- **Blue (`22/6 Shielded` Data):** Bidirectional power and credential data connection between the `Card Reader` and `Access Control Panel`.
- **Green (Supervision & Exit Inputs):** `MC-38 Door Contact (22/2 NC Loop)` monitors door open/closed state, while `REX Input` notifies the panel of an authorized exit to prevent false "Door Forced Open" alarms.

![Single-Door Access Control Wiring Diagram](diagrams/01_access_control_door_wiring.png)

---

## Lab Checklist

### Phase 1: Blueprints & Field Documentation (Complete)
- [x] Define lab scope, bill of materials, and testing workflow
- [x] Draw point-to-point access control wiring diagram (12V PSU, FACP fire drop, panel relay, card reader, REX button, fail-safe maglock, MC-38 door contact)
- [x] Upload [Contractor Verification Checklist](logs/contractor_verification_checklist.md) and [Fault Troubleshooting Playbook](logs/fault_troubleshooting_playbook.md)

### Phase 2: Digital Multimeter Diagnostics (In Progress)
- [ ] Measure and log DC voltage readings (1.5V, 9V, and 12V low-voltage sources)
- [ ] Perform resistance and continuity tests on cables, switches, and open/closed circuits (MC-38 door contact)
- [ ] Document voltage-drop and dead-device troubleshooting steps with verification photos

### Phase 3: Structured Cabling & Termination (Upcoming)
- [ ] Terminate a Cat6 patch cable using the T568B wiring standard
- [ ] Punch down a Cat6 keystone wall jack using a 110 punch-down tool
- [ ] Verify pin-to-pin continuity using an RJ45 cable tester and log pass/fail results

---

## Tools & Materials

| Category | Equipment |
| :--- | :--- |
| **Electronic Testing** | Digital Multimeter (DC Voltage, Resistance, Continuity), MC-38 NC Door Contact |
| **Cabling & Termination** | RJ45 Crimp Tool, 110 Punch-Down Tool, RJ45 Cable Tester |
| **Consumables** | Cat6 Cable, RJ45 Connectors, Cat6 Keystone Jack |
| **Documentation** | draw.io (Schematics), Markdown Test Logs |

## Repository Structure
- `diagrams/` — Access control point-to-point schematic ([01_access_control_door_wiring.png](diagrams/01_access_control_door_wiring.png)) and T568B pinout reference *(planned)*
- `logs/` — [Contractor Verification Checklist](logs/contractor_verification_checklist.md), [Fault Troubleshooting Playbook](logs/fault_troubleshooting_playbook.md), and multimeter test logs *(upcoming)*
- `photos/` — Verification photos of meter readings, terminations, and cable tester results

*Repository is actively updated as each phase is completed.*
