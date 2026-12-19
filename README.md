# REFLEX — Digital Reaction Time Tester

**A discrete-logic reaction-time tester built for EE203 Digital Logic at Atılım University.**

REFLEX is a breadboard-based circuit that measures the interval between a visual **GO** signal and a button press.

The system uses two NE555 timers, 74HC-series logic, decimal counters, and four 7-segment displays. No Arduino, microcontroller, or software-based timer is involved in the measurement path.

Developed by **Team REFLEX**, a five-member Computer Engineering team, the project demonstrates how timing circuits, sequential logic, clock gating, BCD counting, and display decoding can be integrated into a working physical system.

Also we created a website to simulate our circuit with Vanilla and JavaScript. And externally python based SSG. https://reflex.tolgademirci.com

## How It Works

The circuit uses a two-stage activation mechanism:

1. **RESET** clears the display and prepares the system for a new measurement.
2. **ARM** enables the measurement control logic without starting the counter.
3. **START** triggers a fixed waiting interval of approximately 0.9 seconds.
4. **GO** illuminates after the delay, enabling the counter simultaneously.
5. **REACTION / STOP** freezes the measurement and retains the result on the four-digit display.

The waiting interval is not included in the measured reaction time. Counting begins only when the GO signal is activated.

## Hardware Architecture

The circuit contains two primary paths:

**Timebase and counting**

NE555 Astable Oscillator → SN74HC08 Clock Gate → CD74HC390 Decimal Counters → CD4511 Decoders → Four 7-Segment Displays

**Delayed control**

START → NE555 Monostable Timer → SN74HC14 Inverter → SN74HC74 Flip-Flop → SN74HC08 RUN Control

The GO LED and counting clock are controlled by the resulting RUN signal.

## Timing Design

### Fixed-delay circuit

The second NE555 uses nine 1 µF electrolytic capacitors connected in parallel, providing a total nominal capacitance of 9 µF.

With an 88 kΩ timing resistance, the theoretical waiting interval is:

**T ≈ 1.1 × R × C ≈ 0.871 seconds**

This corresponds to the approximately 0.9-second delay observed during functional testing.

### Measurement clock

The first NE555 uses nominal timing components of 1 kΩ, 68 kΩ, and 10 nF.

Its calculated clock frequency is approximately **1,051 Hz**, giving a nominal interval of approximately **0.951 ms per count**.

The clock frequency was not established through a repeatable calibration procedure. Therefore, displayed counts should not be treated as verified millisecond measurements without further frequency verification.

## Documentation

The repository contains the IEEE technical report, project proposal, functional block diagrams, timing calculations, and photographs from the breadboard assembly.

## Project Team

**Team REFLEX — Atılım University**

- [Tolga Demir Demirci](https://github.com/demirium)
- [Ahmet Acet](https://github.com/AhmetAcet)
- [Bengü Piri](https://github.com/bengupiri)
- Muhammed Miraç Alpdoğan
- [Cenk Kaplan](https://github.com/cenkkaplan)

*EE203 Digital Logic · Academic Hardware Project · 2026*
