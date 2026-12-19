# Phase 2: Digital Multimeter Test Log

**Meter:** AstroAI DM6000AR True-RMS Digital Multimeter (`COM` = Black, `INPUT` = Red)

## DC Voltage & Polarity Verification (`V⎓`)

| Test # | Source | Nominal | Probe Setup | Measured Reading | Status | Notes |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | e-CIRCUIT AA Battery (#1) | 1.5V DC | Red → `+`, Black → `-` | `+1.624 V` | **PASS** | Fresh cell, healthy unloaded voltage |
| 2 | e-CIRCUIT AA Battery (#1) | 1.5V DC | Black → `+`, Red → `-` | `-1.620 V` | **PASS** | Confirmed reverse-polarity minus sign detection |
| 3 | Duracell AAA Battery (#1) | 1.5V DC | Red → `+`, Black → `-` | `+1.533 V` | **PASS** | Healthy unloaded voltage (`1.50V–1.65V` nominal range) |
| 4 | Duracell AAA Battery (#1) | 1.5V DC | Black → `+`, Red → `-` | `-1.526 V` | **PASS** | Confirmed reverse-polarity minus sign detection |
| 5 | 9V / 12V DC Source | 9V / 12V DC | Red → `+`, Black → `-` | *Pending* | — | — |

### Verification Photos

![DC Voltage Bench Setup](../photos/06_dc_voltage_bench_setup.jpg)

![e-CIRCUIT AA Forward Polarity Reading (+1.624 V)](../photos/07_dc_aa_forward_reading.jpg)

![e-CIRCUIT AA Forward Polarity Probes](../photos/08_dc_aa_forward_probes.jpg)

![Duracell AAA Forward Polarity Probes](../photos/09_dc_aaa_forward_probes.jpg)

![Duracell AAA Reverse Polarity Probes](../photos/10_dc_aaa_reverse_full.jpg)

![Duracell AAA Reverse Polarity Reading (-1.526 V)](../photos/11_dc_aaa_reverse_reading.jpg)

## Continuity & Door Contact Supervision (`)))`)

| Test # | Component | Test Condition | Expected | Measured | Status |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | Multimeter Leads | Probe tips shorted together | `~0.0 Ω` + Beep | `0.0 Ω` + Beep | **PASS** |
| 2 | MC-38 NC Door Contact (#1) | Magnet removed (Door Open) | `OL.` (No Beep) | `OL.` (No Beep) | **PASS** |
| 3 | MC-38 NC Door Contact (#1) | Magnet aligned (Door Closed) | `< 2.0 Ω` + Beep | *Pending* | — |

