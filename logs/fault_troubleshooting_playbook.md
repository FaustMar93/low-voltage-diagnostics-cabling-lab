# Low-Voltage Troubleshooting Playbook (Field Reference)

**Project / Lab:** `low-voltage-diagnostics-cabling-lab`  
**Reference Schematic:** [01_access_control_door_wiring.png](../diagrams/01_access_control_door_wiring.png)  
**Companion Checklist:** [contractor_verification_checklist.md](contractor_verification_checklist.md)  

---

## Multimeter Quick Reference (Power ON vs. Power OFF)

| What You Are Checking | Meter Mode | Circuit Power | Normal Reading |
| :--- | :--- | :---: | :--- |
| **Power Supply / Lock / Reader (`12V DC`)** | DC Voltage (`V⎓`) | **Power ON** | `12.0V – 13.8V DC` |
| **Door Contact (`MC-38`) / Switches / Wires** | Continuity (`🔊`) | **Power OFF** | Beep (Closed) / `OL.` (Open) |

---

## 1. Fail-Safe Maglock & Power Chain (`12V DC`)

A fail-safe maglock stays **locked with power ON** and **unlocks with power OFF**. Power runs in a single series chain: `Power Supply` → `Fire Alarm Relay (FACP)` → `Panel (COM/NC)` → `REX Button` → `Maglock`.

| Problem | What to Check With Meter | Likely Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Door will not lock (maglock is dead)** | Check **DC Voltage** down the series chain from the `12V` Power Supply to the lock. | A break in the series chain (tripped `FACP` fire relay, panel relay stuck open, stuck `REX` button, or loose wire). | Find the first point where `12V` drops to `0V`; reset the tripped switch or tighten/repair the open wire. |
| **Weak lock (door pulls open easily)** | Check **DC Voltage** right at the maglock terminals while powered. | **Voltage drop** (reading well below `12V` from a loose splice or bad wire) or misaligned metal plate. | Tighten loose wire connections and align the metal plate flush against the magnet. |
| **Door stays locked when badging in or testing Fire Alarm** | Check **DC Voltage** at the lock while swiping a valid badge or tripping the fire relay. | Lock power wired straight to constant `+12V` instead of through the `FACP` and panel `COM/NC` relay. | Rewire `+12V` in series through `FACP (NC)` and panel `COM/NC` so power cuts immediately when triggered. |

---

## 2. Door Sensor (`MC-38`), Exit Button (`REX`) & Card Reader

| Problem | What to Check With Meter | Likely Cause | Fix |
| :--- | :--- | :--- | :--- |
| **False "Door Forced Open" (DFO) alarm when exiting** | Turn power **OFF** and test **Continuity** on the `REX Input` wire while pressing the exit button. | Exit button cuts lock power, but the `REX Input` wire is broken or disconnected so the panel thinks the door was forced open. | Reconnect or repair the `REX Input` wire and confirm the panel sees a valid exit before the door opens. |
| **Door shows "Open" even when physically shut** | Turn power **OFF**, unhook the `MC-38` wires, and check **Continuity** across the two leads. | Magnet is too far from the `MC-38` sensor, loose wire, or bad switch (meter reads `OL.` instead of beeping). | Move the magnet closer to the sensor, tighten terminals, or replace the `MC-38` contact. |
| **Card reader has no lights or beeps** | Check **DC Voltage** on the reader's Red (`+12V`) and Black (`GND`) wires. | `0V` (blown fuse or disconnected wire) or `-12V` (Red and Black wires wired backward). | Restore `12V DC` power at the panel or swap the reversed power leads. |

---

## 3. Cat6 Cabling (`T568B` & RJ45 Cable Tester)

A good straight-through `T568B` cable lights up pins **1 through 8** in exact order on both ends of the tester.

| Tester Result | What It Means | Likely Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Open** (one or more pin numbers skip/stay dark) | Electricity is not getting through that wire. | Wire wasn't pushed all the way into the RJ45 plug or wasn't fully punched down in the keystone jack. | Cut off the plug or re-punch the jack, make sure all 8 wires sit flush, and retest. |
| **Short** (two numbers light up at the same time) | Two bare copper wires are accidentally touching. | Crushed cable, nicked insulation, or messy trim inside the connector. | Inspect the cable, re-terminate cleanly, and confirm no lights pair up. |
| **Crossed** (numbers flash out of order) | Wires are in the wrong slots. | Common `T568B` error—swapping Pin 4 (`Blue`) and Pin 5 (`White/Blue`). | Re-terminate to `T568B` (`W/O, O, W/G, Bl, W/Bl, G, W/Br, Br`) and retest `1–8`. |

