# Five-Transistor OTA

A single-stage operational transconductance amplifier built from individual MOSFETs. It was designed by hand calculation, simulated in LTspice, laid out in KiCad, then soldered and tested in the lab.

Made with a lab partner for EE 348 (Electronic Circuits) at USC, Fall 2026.

![Soldered board](images/soldered_board.jpg)

## How it works

![Circuit](images/circuit.png)

- **M1, M2 (2N7002):** NMOS differential pair that turns the input voltage difference into a current difference
- **M3, M4 (BSS84):** PMOS current-mirror load that gives a single-ended output with high output resistance
- **M5 (2N7002):** tail current source
- **M6 (2N7002) and R1:** bias branch that sets a 0.95 mA reference current, brought out to test point TP1

The circuit runs from ±5 V and draws about 19 mW in simulation. A single gain stage gives one dominant pole, so it needs no compensation capacitor.

## Results

| Quantity | Spec | Hand calculation | LTspice | Measured |
|---|---|---|---|---|
| Differential gain | > 20 dB | 55.3 dB | 56.3 dB | 23.5 dB (approx.) |
| CMRR | > 20 dB | 115 dB | 77.9 dB | 32 dB (approx.) |
| Bias voltage at TP1 | | −2.80 V | −2.80 V | −2.7 V |
| −3 dB bandwidth | > 50 kHz | 74 kHz | 72 kHz | not measured |
| Unity-gain frequency | > 1 MHz | 42 MHz | 29.8 MHz | not measured |
| Phase margin | > 60° | | 68° | not measured |
| PSRR+ / PSRR− | > 20 dB | | 55.1 / 69.2 dB | not measured |

![LTspice gain and phase](images/ltspice_gain_phase.jpg)

### Why the measured gain is lower

The bias point matched the design within 4%, but the measured gain was well below simulation. The likely reasons:

- **Transistor mismatch.** The amplifier only has full gain inside an input window of about 11 mV. Discrete transistors differ by more than that, which pushes the open-loop output toward a supply rail.
- **Oscillation.** The output carried about 3 Vpp of high-frequency oscillation, probably from coupling through the wiring and probes. This also makes the gain and CMRR readings approximate.

![Oscilloscope reading of the gain measurement](images/scope_gain.jpg)

### What we would do next

- Test in a closed loop, so the gain does not depend on the offset
- Use matched transistor pairs or add an offset trim
- Shorten the test wiring
- Sweep frequency on the bench to measure bandwidth and unity-gain frequency

## Board

2 × 2 inch, two-layer, with 0805 and SOT-23 parts chosen for hand soldering.

![PCB layout](images/pcb_layout.png)

| Reference | Part |
|---|---|
| M1, M2, M5, M6 | 2N7002, SOT-23 |
| M3, M4 | BSS84, SOT-23 |
| R1 | 8.2 kΩ, 0805 |
| R2, R3 | 1 MΩ, 0805 |
| C1, C3 | 100 nF, 0805 |
| C2, C4 | 10 µF, 0805 |
| J1 | Power header: +5 V, GND, −5 V |
| J2, J3, J4 | IN+, IN−, OUT headers |
| TP1 | Bias test point |

Connect power to **J1 only**. Our first board was damaged when the supply was wired to the input headers.

## Files

- `ltspice/five_transistor_ota.asc`: AC simulation with the transistor models included. Open it in LTspice and press Run.
- `kicad/`: schematic and board, made in KiCad 10. Open `ee348.kicad_pro`.
- `images/`: pictures used on this page
