# Underwater drone controller — 8051 assembly

![Assembly](https://img.shields.io/badge/Assembly-MCS--51%20%2F%2080C552-0071C5)
![Keil](https://img.shields.io/badge/Keil-%C2%B5Vision2-2E7D32)
![Build](https://img.shields.io/badge/build-0%20errors%2C%200%20warnings-brightgreen)

Control software for an underwater drone, written in assembly for the
**Philips 80C552** microcontroller (8051 family, 24 MHz). The drone dives to a
target depth, follows a mission stored in memory (go forward, turn right/left
for a number of seconds), aborts and surfaces if it finds an obstacle closer
than 0.2 m, and can be started or stopped at any time with a single button.

Final lab project for *Konputagailuen Arkitektura* (Computer Architecture),
**UPV/EHU**, 2nd year, 2026/27. Labels and comments are in Basque.

## How it works

The program is a classic embedded event loop:

```
interrupts (button, timer, ADC)  ──►  tick flags  ──►  event generator  ──►  state machine  ──►  actions
```

- **Interrupt routines** only save `PSW`/`ACC` and raise a tick flag — they never make decisions.
- The **event generator** (`G_S`) turns the first pending tick into an event number (priority order).
- The **state machine** (`EGO_M`) jumps through a table of `AJMP`s to the current state,
  which jumps through its own table to the action for that event.

### State machine

<p align="center"><img src="docs/state-diagram.png" alt="State diagram" width="760"></p>

| State | What the drone does | Outputs |
| --- | --- | --- |
| `GELDITU` (0) | Stopped, waiting for the button | motors off, displays off, timer stopped |
| `HONDORATU` (1) | Diving to the target depth | depth motor 70 % down, display `C.` |
| `MUGITU` (2) | Running an instruction while keeping depth | depth motor 30 %, thrust 50 %, display `A`/`d`/`E` + seconds left |
| `IGO` (3) | Surfacing (end of mission or obstacle) | depth motor 70 % up, display `F.` |

| Event | Source |
| --- | --- |
| 1 · button pressed | `INT0` |
| 2 · 10 ms elapsed | Timer 0 |
| 3 · depth measured | ADC channel 0 |
| 4 · distance measured | ADC channel 1 |
| 5 · one second elapsed | Timer 0 |
| 6 · instruction finished | Timer 0 |

### Mission format

The mission is stored in internal RAM from `0x50` to `0x7F`, one byte per instruction:
high nibble = action, low nibble = seconds (or depth level for `C`).

| Byte | Meaning |
| --- | --- |
| `Cn` | Dive to level *n* (0–4 → 0, 2.5, 5, 7.5, 10 m) — always the first byte |
| `An` | Go forward for *n* seconds (checks for obstacles) |
| `Dn` | Turn right for *n* seconds |
| `En` | Turn left for *n* seconds |
| `F0` | End of mission: surface |

Example: `C2 A5 D3 A4 E2 F0` → dive to 5 m, forward 5 s, right 3 s, forward 4 s, left 2 s, surface.

## Hardware and calculations

| Peripheral | Configuration |
| --- | --- |
| **Timer 0** | Mode 1 (16-bit), 10 ms tick: 65536 − 20000 = `0xB1E0`; 100 ticks = 1 s |
| **PWM** | 500 Hz (`PWMP = 93`); `PWM0` depth propellers, `PWM1` thrust/turn propellers |
| **ADC** (8-bit) | Channel 0 pressure sensor → depth (surface = 67, +10 per 2.5 m); channel 1 distance sensor (10 mV/cm, obstacle < 10) |
| **Displays** | Two 7-segment displays (common cathode) on P2 and P0; digits from a `MOVC A,@A+PC` table |
| **Button** | `/INT0` (P3.2), edge-triggered start/stop |

How every constant was calculated (timer reload, PWM frequency and duty cycles,
pressure → ADC value) is explained in [`docs/calculations.md`](docs/calculations.md).

## Build

Open Keil µVision, create a project for the **Philips 80C552**, add `src/dron.a51` and build
(0 errors, 0 warnings; 599 bytes of code).

### Event generator flowchart

<p align="center"><img src="docs/event-generator.png" alt="Event generator flowchart" width="480"></p>

## Authors

Andrea Bañuelos and Ayman Abass.
