# Calculations

All constants are defined with `EQU` at the top of [`src/dron.a51`](../src/dron.a51).

| Parameter | Calculation | Value |
| --- | --- | --- |
| Machine cycle | f<sub>osc</sub> = 24 MHz → T = 12 / 24 MHz | 0.5 µs |
| Timer 0, 10 ms (mode 1, 16-bit) | 10 ms / 0.5 µs = 20000 → 65536 − 20000 = 45536 | `TH0 = 0xB1`, `TL0 = 0xE0` |
| One second | 1 s / 10 ms | `T0_1S = 100` |
| PWM frequency, 500 Hz | f = f<sub>osc</sub> / (2 · (1 + PWMP) · 255) → PWMP = 24·10⁶ / (510 · 500) − 1 = 93.1 | `PWMP = 93` (500.6 Hz) |
| PWM duty cycle | PWMn = 255 − % · 255 (`0xFF` = 0 %) | 0 % `FF` · 30 % `B2` · 50 % `80` · 70 % `4C` |
| ADC resolution (8-bit, `ADCH`) | q = 5 V / 2⁸ = 19.53 mV → ADCH = V · 51.2 | — |
| Surface (0 m) | P = 101325 Pa → V = 0.5 + 4 · P / 500000 = 1.3106 V → · 51.2 | `SAK_GAINAZALA = 67` |
| Depth step (2.5 m) | ΔP = ρ · g · Δh = 1000 · 9.8 · 2.5 = 24500 Pa → ΔV = 0.196 V → · 51.2 | `SAK_PAUSOA = 10` |
| Target depth | 67 + 10 · n (levels 0–4 = 0, 2.5, 5, 7.5, 10 m) | 67 · 77 · 87 · 97 · 107 |
| Obstacle (0.2 m) | 10 mV/cm → 20 cm = 0.2 V → 0.2 · 51.2 ≈ 10 | `OZTOPO_MUGA = 10` |
| ADC start | `ADCON`: ADCS (bit 3) = 1 + channel (bits 2–0) | `0x08` depth · `0x09` distance |
| 7-segment codes | Common cathode, bits `dp g f e d c b a`; dp = +`0x80` | A `77` · C `39` · d `5E` · E `79` · F `71` |

## Design notes

- Interrupt routines save `PSW` and `ACC` and only raise a tick flag. The event generator turns
  each tick into an event without comparing anything; comparisons happen inside the actions
  (`HELBURUA_BEGIRATU`, `GAINAZALA_BEGIRATU`, `OZTOPOA_BEGIRATU`).
- Time is tracked in the Timer 0 interrupt: every second `SEGUNDOAK` is decremented, and when it
  reaches 0 the "instruction finished" tick (event 6) is raised.
- The ADC has one tick per channel, so a late distance reading is never mistaken for a depth reading.
- Internal RAM map: `0x08–0x1F` stack, `0x20` tick flags, `0x30–0x35` variables, `0x50–0x7F` mission.
