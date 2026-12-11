# 48×48 mm (1/16 DIN) PID Temperature Controller Comparison: `TC4` vs `REX-C100`

| Parameter | Strong Electric `TC4` Series (`TC4S` 48×48) | Legacy `REX-C100` (48×48) |
|---|---|---|
| **Panel Cutout** | `45 × 45 mm` (also `TC4M/H/L/W` DIN cutouts) | `45 × 45 mm` |
| **Case Depth Behind Panel** | **75 mm** (compact short case) | `98.5 – 100 mm` |
| **Sampling Cycle** | **100 ms** | `500 ms` (`0.5 s`) |
| **Power Supply Options** | `100–240 VAC` or `24 VDC` | `100–240 VAC` (optional `24 VDC`) |
| **Relay Contact Rating** | Up to `10 A` (model dependent — always use contactor/SSR for heater loads) | `3 A` (never drive heater directly!) |
| **Output Builds** | Relay + SSR drive, Voltage, Current (`4–20 mA`), SCR trigger | Relay, SSR pulse drive, `4–20 mA` |
| **Comms** | Optional **RS-485 Modbus RTU** | Standard non-comms (check variant) |

## Commissioning Checklist
1. Verify thermocouple polarity (`+` / `-`) and use matching K-type compensation cable — never run unshielded sensor wires parallel to high-current AC heater lines.
2. For fast-cycling heaters (plastic extrusion, packaging jaws, curing ovens), specify **SSR DC pulse drive** paired with a zero-cross SSR rather than mechanical relay contacts.
3. Run PID Auto-Tune (`AT`) at normal operating load rather than an empty chamber.

- Full Comparison: [TC4 vs REX-C100 PID Temperature Controller Guide](https://strong-ele.com/tc4-vs-rex-c100-pid-temperature-controller.html)
- TC4 Engineering Spec: [TC4 Series Panel Cutouts, Outputs & OEM Selection Guide](https://strong-ele.com/tc4-series-pid-controller-selection-cutouts-outputs-and-oem-guide.html)
