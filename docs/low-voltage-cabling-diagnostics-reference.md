# Low-Voltage & Cabling Diagnostics Reference

| Bench / Field Symptom | Likely Root Cause | Isolation Steps | Resolution |
| :--- | :--- | :--- | :--- |
| **Multimeter stays on `OL.` with magnet touching NC switch** | Loose wire-to-probe contact, probe touching insulation, meter in `MΩ` instead of Continuity (`)))`), misaligned magnet, or cracked internal reed | Short red/black tips directly to confirm `0.0 Ω` beep; strip ~0.5 in and wrap bare wire tightly onto metal pins; align magnet parallel along the long edge; swap to a second switch | Re-seat bare metal contact, re-enable Continuity mode, align magnet within ~0.5 in, or log defective switch as `FAIL (DOA)` |
| **NC door contact loop stuck open (`OL.`)** | Missing/shifted magnet, failed reed switch, or broken conductor in the run | Inspect magnet alignment first; disconnect loop and test continuity across the wire pair, then test directly at the switch leads | Realign magnet, replace open reed switch, or repair broken wire |
| **DC voltage displays a minus sign (e.g., `-1.54V`)** | Reversed polarity (probes swapped across positive/negative terminals) | Verify black lead is in `COM`, red lead is in `INPUT`, and dial is set to `V⎓` | Swap probe placement to confirm true positive/negative polarity before connecting powered devices |
| **RJ45 tester skips a pin number (Open)** | Wire did not seat fully into RJ45 plug, weak crimp, or nicked copper strand | Inspect connector end and 110 keystone slots for unseated conductors | Cut off faulty plug and re-terminate to T568B |
| **RJ45 tester lights out of sequence (Crossed Pair)** | Two conductors swapped during T568B sorting or keystone punch-down | Compare both cable ends against T568B (`WO-O-WG-B-WB-G-WBr-Br`) | Re-terminate the mismatched end and re-verify `1 → 8` pass |

