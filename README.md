![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/formal/badge.svg)

# GPS disciplined oscillator on GF180

This is a complete GPSDO controller that fits in a single Tiny Tapeout 1x1
tile on GlobalFoundries 180 nm. It:

- times each GPS pulse to a fraction of a clock cycle with an on-chip delay line (~3.4 ns resolution)
- calibrates that line against the clock every second against PVT variations
- steers a 10 MHz oscillator (OCXO or VCTCXO) through a 16-bit sigma-delta DAC
- supports both positive and negative oscillator tuning slopes (`INV_SLOPE`)

It also features automatic holdover, a radiation-hardened triplicated (TMR) loop integrator,
an on-die ring oscillator process monitor, and real-time ASCII telemetry over UART.

It fills 95% of the 1x1 tile, with no setup or hold violations at any
corner, and LVS, DRC and antenna clean, see the
[gds workflow](../../actions/workflows/gds.yaml) for the reports.

![The hardened 1x1 tile, metal 1 blue, metal 2 pink, metal 3 cyan, power straps orange and white](docs/layout.jpg)

The hardened tile, 347 x 161 µm. There is also a
[3D viewer](https://kfilipekk.github.io/tt-gpsdo).
The GDS, LEF and gate-level netlist are in [gds/](gds), from the
[gds run](https://github.com/kfilipekk/tt-gpsdo/actions/runs/43340956231) on commit 0ff115e.

## Why a GPSDO

A local crystal oscillator (OCXO or VCTCXO) has low short-term phase noise over
milliseconds to seconds, but drifts with temperature and aging over hours and
days. A GPS 1 PPS pulse is steered by atomic clocks so it has no long-term
drift, but individual edges carry 10 to 30 ns of short-term jitter from the
atmosphere and receiver clock quantisation. Locking the two together keeps the
crystal's short-term cleanliness and GPS's long-term accuracy, giving a 10 MHz
reference usable for lab counters, SDR local oscillators, or Stratum-1 / PTP
timekeeping without a rubidium standard.

This is the ASIC version of [fpga_gps_clock](https://github.com/kfilipekk/fpga_gps_clock),
a GPSDO with a carry chain TDC on a Tang Nano 9K. That board held an OCXO to
0.05 ppb at 4096 s against GPS, measured in loop. Here the FPGA carry chain
becomes a chain of `dlyd` cells, calibrated against the clock every second so
process, voltage and temperature drop out. On a die fast enough that the line
is shorter than a cycle it calibrates on half cycles instead.

- [Datasheet: how it works, how to test, hardware](docs/info.md)
- [Testbench](test/README.md)

## Simulation

![TDC code against where the pulse lands, at three corners](docs/tdc_corners.png)

The TDC on the hardened netlist with layout delays: the code falls one tap per
tap delay as the pulse lands later in the cycle, at 3.7 ns a tap typical, 2.0
fast and 7.7 slow. On the fast corner the 44 taps are shorter than a cycle, so
the first ~12 ns after an edge read as a full line.

![Frequency error each second while pulling in from 5 ppm slow and fast](docs/lock.png)

Pull-in from 50 clocks a second either side, 5 ppm at 10 MHz, in the RTL
sim with a model oscillator. Both cross the counter wrap the phase arithmetic
has to handle, and `LOCKED` comes on after 15 good seconds. How fast it
settles depends on the real oscillator's tuning slope and `GAIN`.

## Source

| Block | What |
| --- | --- |
| `src/tdc.v` | 44 tap delay line, sampled every clock, bubbles counted not decoded |
| `src/loop.v` | integral loop: saturating, TMR integrator, gain select |
| `src/tmr_reg.v` | kept flip-flops for the voted integrator |
| `src/ring.v` | 31 stage ring oscillator and ripple divider |
| `src/uart_tx.v` | telemetry at 115200 baud |
| `src/project.v` | phase counter, self calibration, sigma-delta, telemetry |
| `src/gpsdo.sdc` | false paths through the delay line and the ring |

## Verification

- `test/`: cocotb RTL tests, a gate level run, and a timing run with the
  delay line annotated from the layout SDF at tt, ff and ss
- `formal/`: SymbiYosys proofs by induction of the TDC handshake, the
  voted, saturating integrator and the top level phase counter at the real
  10 MHz second, run in CI
