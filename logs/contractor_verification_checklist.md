# Commercial Access Control & Low-Voltage Contractor Verification Checklist

**Project / Lab:** `low-voltage-diagnostics-cabling-lab`  
**Reference Schematic:** [01_access_control_door_wiring.png](../diagrams/01_access_control_door_wiring.png)  
**Site / Door ID:** `_________________`  
**Date:** `YYYY-MM-DD`  
**Technician / Inspector:** `_________________`  
**Contractor:** `_________________`  

---

## 1. Head-End Power & Panel Enclosure (IT / Electrical Closet)

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 1.1 | **12V DC Power Supply Output** | Measures `12.0V–13.8V DC` under normal load with digital multimeter | [ ] Pass / [ ] Fail | |
| 1.2 | **Backup Battery** | Connected, labeled with install date, and holds lock power during AC cut | [ ] Pass / [ ] Fail | |
| 1.3 | **Panel Power Polarity** | `+12V` (Red) and `GND` (Black) landed on correct terminals with no reversed polarity | [ ] Pass / [ ] Fail | |
| 1.4 | **Terminal Connections** | All screw terminals pass light tug-test; no excess bare copper risking a short | [ ] Pass / [ ] Fail | |
| 1.5 | **Cable Dressing & Labeling** | Wires neatly routed, strain-relieved, and labeled clearly at both ends | [ ] Pass / [ ] Fail | |

---

## 2. Life Safety & Fail-Safe Maglock Verification

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 2.1 | **Fail-Safe Relay Wiring** | Maglock `+12V` wired through panel `COM` / `NC` terminals (unlocks on power loss) | [ ] Pass / [ ] Fail | |
| 2.2 | **Fire Alarm Drop (`FACP - NC`)** | Wired in series on `+12V` lock power; simulating fire trip releases maglock immediately | [ ] Pass / [ ] Fail | |
| 2.3 | **REX Direct Power Break** | Pressing REX physically breaks `+12V` to maglock even if panel is offline | [ ] Pass / [ ] Fail | |
| 2.4 | **REX Panel Input (Shunt)** | Pressing REX triggers panel `REX Input` so exiting does **not** cause a Door Forced Open (DFO) alarm | [ ] Pass / [ ] Fail | |
| 2.5 | **Voltage at Lock (`18/2`)** | Measured DC voltage at maglock terminals stays within spec (minimal voltage drop) | [ ] Pass / [ ] Fail | |
| 2.6 | **Hardware Alignment** | Armature plate sits flush against maglock face with full holding force and clean release | [ ] Pass / [ ] Fail | |

---

## 3. Card Reader & Door Supervision

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 3.1 | **Shielded Cable (`22/6`)** | Foil shield / drain wire grounded at the **panel end only** (prevents ground loops) | [ ] Pass / [ ] Fail | |
| 3.2 | **Valid Credential Test** | Tapping valid badge unlocks door for set strike time and logs `Access Granted` | [ ] Pass / [ ] Fail | |
| 3.3 | **Invalid Credential Test** | Tapping unauthorized badge keeps door locked and logs `Access Denied` | [ ] Pass / [ ] Fail | |
| 3.4 | **MC-38 Door Contact (`22/2 NC`)** | Closed loop when door is shut; opens (`OL.`) immediately when door opens | [ ] Pass / [ ] Fail | |
| 3.5 | **Door Forced Open (DFO) Test** | Opening door without valid badge or REX triggers panel DFO alert | [ ] Pass / [ ] Fail | |

---

## 4. Structured Cabling & Physical Workmanship

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 4.1 | **T568B Pinout Consistency** | All Cat6 plugs and keystone jacks terminated cleanly to `T568B` | [ ] Pass / [ ] Fail | |
| 4.2 | **Cable Tester Continuity** | RJ45 tester confirms straight-through `1–8` continuity (no opens, shorts, or crossed pairs) | [ ] Pass / [ ] Fail | |
| 4.3 | **Jacket & Bend Radius** | Outer jacket seated properly into RJ45 boot/keystone; no sharp kinks or crushed cable | [ ] Pass / [ ] Fail | |
| 4.4 | **Firestop & Cleanliness** | Wall penetrations fire-stopped where required; mounting area clear of wire clippings | [ ] Pass / [ ] Fail | |

---

## 5. Deficiencies / Punch List

| Item # | Issue Observed | Required Corrective Action | Retest Status |
| :---: | :--- | :--- | :---: |
| | | | [ ] Pass / [ ] Open |
| | | | [ ] Pass / [ ] Open |

---

## 6. Final Sign-Off

- **Overall Inspection Result:** `[ ] Approved`  `[ ] Conditional (Punch List Open)`  `[ ] Rejected`
- **Inspector Signature / Initials:** `_________________`  **Date:** `YYYY-MM-DD`
- **Contractor Representative:** `_________________`  **Date:** `YYYY-MM-DD`

