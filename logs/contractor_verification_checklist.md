# Commercial Access Control & Low-Voltage Contractor Verification Checklist

**Project / Lab:** `low-voltage-diagnostics-cabling-lab`  
**Reference Schematics:** [01_access_control_door_wiring.png](../diagrams/01_access_control_door_wiring.png) | [02_t568b_pinout_reference.png](../diagrams/02_t568b_pinout_reference.png)  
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
| 3.4 | **MC-38 Door Contact (`22/2 NC`)** | Closed loop when door is shut; opens (`OL`) immediately when door opens | [ ] Pass / [ ] Fail | |
| 3.5 | **Door Forced Open (DFO) Test** | Opening door without valid badge or REX triggers panel DFO alert | [ ] Pass / [ ] Fail | |

---

## 4. Structured Cabling & Physical Workmanship

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 4.1 | **T568B Pinout & Twist Limit** | All Cat6 plugs and keystone jacks terminated to `T568B`; wire twists kept within `0.5 in` (`13 mm`) of termination | [ ] Pass / [ ] Fail | |
| 4.2 | **Cable Tester Continuity** | RJ45 tester confirms straight-through `1–8` continuity (no opens, shorts, or crossed pairs) | [ ] Pass / [ ] Fail | |
| 4.3 | **Jacket & Bend Radius** | Outer jacket crimped inside RJ45 strain relief / keystone; no sharp kinks or crushed cable | [ ] Pass / [ ] Fail | |
| 4.4 | **AC Separation & Firestop** | Low-voltage runs separated from high-voltage AC power; wall penetrations fire-stopped where required | [ ] Pass / [ ] Fail | |

---

## 5. Safety Precautions & Site Closeout Verification

| # | Inspection Item | Expected Standard | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 5.1 | **Meter & Circuit Safety** | Circuits verified de-energized (`0V`) before continuity/resistance checks; DC polarity confirmed before powering loads | [ ] Pass / [ ] Fail | |
| 5.2 | **PPE & Life-Safety Interlocks** | Safety glasses worn during conductor/tie trimming; `FACP` fire-drop interlock verified active (never left bypassed) | [ ] Pass / [ ] Fail | |
| 5.3 | **Zero Copper Debris & Cleanup** | All copper clippings, stripped jackets, and packaging cleared from panel enclosures, racks, and work surfaces (prevents PCB shorts) | [ ] Pass / [ ] Fail | |
| 5.4 | **Flush-Cut Cable Ties** | All zip ties cut flush with zero sharp tails (or dressed with Velcro) inside racks and enclosures | [ ] Pass / [ ] Fail | |
| 5.5 | **Site Restoration & Tool Count** | Panel covers secured/locked, disturbed ceiling tiles reseated, and all meters and hand tools accounted for | [ ] Pass / [ ] Fail | |
| 5.6 | **Final Operational Check** | Complete end-to-end door test passed prior to departure (valid badge grant, REX exit, door contact closed/open status) | [ ] Pass / [ ] Fail | |

---

## 6. Deficiencies / Punch List

| Item # | Issue Observed | Required Corrective Action | Retest Status |
| :---: | :--- | :--- | :---: |
| | | | [ ] Pass / [ ] Open |
| | | | [ ] Pass / [ ] Open |

---

## 7. Final Sign-Off

- **Overall Inspection Result:** `[ ] Approved`  `[ ] Conditional (Punch List Open)`  `[ ] Rejected`
- **Inspector Signature / Initials:** `_________________`  **Date:** `YYYY-MM-DD`
- **Contractor Representative:** `_________________`  **Date:** `YYYY-MM-DD`
