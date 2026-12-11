# Three-Phase Solid State Relay (SSR) 480 V Sizing & Thermal Reference

## 1. Line Current Formula (Resistive Heating Loads)

For a balanced 3-phase resistive heater load of total power $P$ (Watts) at line-to-line voltage $V_{\text{line}}$ (Volts):

$$I_{\text{line}} = \frac{P}{\sqrt{3} \times V_{\text{line}}}$$

- **Example (30 kW heater on 380 V):** $I_{\text{line}} \approx 45.6\text{ A}$ per leg.
- **Example (30 kW heater on 480 V):** $I_{\text{line}} \approx 36.1\text{ A}$ per leg.

## 2. Steady-State Derating & Heat Dissipation

- **Cabinet ambient derating:** Derate continuous resistive load current to **~60%** of nominal nameplate rating inside enclosed 40–45 °C industrial cabinets (or size with a matched aluminium heatsink + forced airflow).
- **Heat dissipation:** Each conducting SSR pole drops roughly $1.2\text{ V} - 1.3\text{ V}$, generating $P_{\text{heat}} \approx 1.3 \times I_{\text{line}}$ Watts per pole ($\times 3$ poles for 3-phase switching).
- **Mounting checklist:** Always apply thermal grease or a thermal pad between SSR baseplate and heatsink, mount heatsink fins **vertically** for natural convection, and protect semiconductor junctions with **ultra-fast semiconductor fuses** upstream.

## 3. Voltage Rating & Off-State Leakage Comparison (Strong Electric 3-Phase SSR Families)

| Family | Rated Load Voltage | Control Input Options | Max Current Range | Off-State Leakage |
|---|---|---|---|---|
| **TSR Series** | 24–380 VAC | DC-AC (DA) | Up to 100 A | 10 mA |
| **SSR3 Series** | Up to 480 VAC | DC-AC (DA) | Up to 200 A | 10 mA |
| **BSSR3 Series** | Up to 480 VAC | `DA` (4–32 VDC) / `AA` (80–250 VAC) | Up to 120 A | **2 mA (low-leakage)** |

> **Why leakage matters:** A 10 mA off-state leakage can hold a neon pilot lamp lit or keep a small auxiliary relay energized after the output turns OFF; specify low-leakage (`2 mA`) BSSR3 units when driving light loads or indicator circuits.

- Full Sizing Guide: [Three-Phase Resistive Heater Power Control: SSR & SCR Sizing](https://strong-ele.com/three-phase-resistive-heater-power-control-sizing.html)
- Field Diagnostics: [Solid State Relay Failure Modes: Short, Open, Leakage & False Triggering](https://strong-ele.com/solid-state-relay-failure-modes-field-diagnosis.html)
