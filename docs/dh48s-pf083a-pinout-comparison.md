# 8-Pin PF083A Digital Time Relay Pinout: `DH48S-S` vs `DH48S-1Z` vs `DH48S-2Z`

> **Critical Safety Rule:** On **DH48S-S** and **DH48S-1Z**, pins **1, 3, and 4** are **zero-voltage dry-contact inputs ONLY** (`1–3` = Reset, `1–4` = Pause). Never apply mains voltage (220 VAC / 110 VAC / 24 VDC) to pins 1, 3, or 4. Swapping a `DH48S-2Z` into an `-S` socket (or vice versa) without rewiring pins 1–3–4 will short the circuit or burn the relay immediately.

## 8-Pin PF083A Socket Pinout Comparison

| Pin | `DH48S-S` (Cycle / Twin Timer) | `DH48S-1Z` (Single Power-On Delay) | `DH48S-2Z` (Dual DPDT Delay) |
|---|---|---|---|
| **Pin 1** | Dry-contact Common (for Reset/Pause) | Dry-contact Common (for Reset/Pause) | **Group 2 COM** |
| **Pin 2** | Power Supply (`2–7`) | Power Supply (`2–7`) | Power Supply (`2–7`) |
| **Pin 3** | **Reset** (`1–3` momentary dry contact) | **Reset** (`1–3` momentary dry contact) | **Group 2 NC** |
| **Pin 4** | **Pause / Hold** (`1–4` self-lock dry contact) | **Pause / Hold** (`1–4` self-lock dry contact) | **Group 2 NO** |
| **Pin 5** | Group 1 **NC** (`8–5`) | Group 1 **NC** (`8–5`) | Group 1 **NC** (`8–5`) |
| **Pin 6** | Group 1 **NO** (`8–6`) | Group 1 **NO** (`8–6`) | Group 1 **NO** (`8–6`) |
| **Pin 7** | Power Supply (`2–7`, often jumpered `7–8` for shared phase) | Power Supply (`2–7`) | Power Supply (`2–7`) |
| **Pin 8** | Group 1 **COM** (`8–6` NO / `8–5` NC) | Group 1 **COM** (`8–6` NO / `8–5` NC) | Group 1 **COM** (`8–6` NO / `8–5` NC) |

## Mode Notes

- **`DH48S-S`:** Independent `T1` (OFF / pause) and `T2` (ON / work) cycle timing from `0.1 s` to `99 h`. Setting `T1 = 00S` operates as a single on-delay latching output after `T2`.
- **Interactive Verification:** Test `T1`/`T2` cycling, dry-contact Pause (`1–4`), Reset (`1–3`), and `1Z`/`2Z` pin switching directly in the browser before wiring a control cabinet:  
  👉 [Live Interactive DH48S-S / 1Z / 2Z Panel & Pinout Simulator](https://strong-ele.com/dh48s-digital-time-relay.html)
- **Cycle Relay Spec Page:** [DH48S-S Cycle Time Relay](https://strong-ele.com/dh48s-s-cycle-time-relay.html)
