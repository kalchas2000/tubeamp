# TubeAmp

<img align="left" src="pictures/Photo%208-12-26,%2000%2014%2025.jpg" alt="Close-up of assembled TubeAmp PCB with glowing tube and heatsinks" width="320">

**A compact, low-voltage Class-A hybrid vacuum-tube headphone amplifier**

TubeAmp combines a dual-triode vacuum-tube input stage with a MOSFET output stage in a small, affordable headphone amplifier. The project is based on a 12AU7 tube and is designed for operation from a 12 V to 15 V supply.

This repository includes the PCB design and build resources, hardware bench measurements, and an LTspice schematic for circuit simulation and analysis.

<br clear="left"/>

> [!NOTE]
> **Build & Enclosure Note:** Some components in the photographed build (such as the power switch and audio I/O connections) are wired off-board rather than soldered directly into the PCB footprints, as the exact footprint-matching parts from the original BOM were unavailable and the best available equivalents were used instead. A custom **3D-printable case** to fit these exact components is planned and coming in a future update.

## Features

- Hybrid amplifier: vacuum-tube preamplifier and MOSFET power stage
- Dual-triode tube input stage
- Compact, low-voltage Class-A design
- Headphone-ready output
- 12 V to 15 V DC supply range
- Open PCB, schematic, enclosure, and bill of materials
- LTspice simulation with a custom 12AU7 tube model

## How It Works

The input signal is coupled into a 12AU7 triode stage for voltage amplification. A MOSFET stage provides the current needed to drive headphones, while the output network sets the load and DC-coupling behavior.

The LTspice model also exposes test points `TP1` and `TP3`, making it possible to study individual stages during a transient simulation.

## Repository Contents

| Path | Description |
| --- | --- |
| [`TubeAmp.sch.pdf`](TubeAmp.sch.pdf) | Complete circuit schematic |
| [`TubeAmp.pcb.pdf`](TubeAmp.pcb.pdf) | PCB layout document |
| [`TubeAmp.gerber_x1.zip`](TubeAmp.gerber_x1.zip) | Gerber manufacturing files, revision X1 |
| [`TubeAmp.gerber_x2.zip`](TubeAmp.gerber_x2.zip) | Gerber manufacturing files, revision X2 |
| [`TubeAmp.bom.xlsx`](TubeAmp.bom.xlsx) | Bill of materials and component references |
| [`TubeAmp.3D.png`](TubeAmp.3D.png) | 3D preview of the PCB assembly |
| [`lt_spice/Schematic_1.asc`](lt_spice/Schematic_1.asc) | LTspice circuit schematic for simulation |
| [`chassis/`](chassis/) | 3D-printable enclosure parts and mounting information |
| [`pictures/`](pictures/) | Build photos, waveform, FFT, Bode plot, and LTspice simulation images |

## Circuit Analysis

The following plots compare a 1 kHz transient signal in the time domain and FFT spectra. Node FFT plots generated in LTspice are presented later with the simulation.

### Test setup

- **Nominal supply voltage:** 12 V DC (design rated for 12 V to 15 V DC)
- **Single-tone stimulus:** 1.0 kHz sine wave (`Channel 0` = input, `Channel 1` = output)
- **Spectrum analysis:** FFT using a Blackman-Harris window, with harmonic levels referenced to the 1.0 kHz fundamental (`dBc`)
- **Frequency-response (Bode) sweep:** Full audio-band sweep from 20 Hz to 19.8 kHz (1/6-octave smoothed)

### Time-domain measurement

<p align="center">
  <img src="pictures/Sine.png" alt="Input and output time-domain waveforms" width="750">
</p>

- The input is approximately **1.04 Vpp** and **0.36 Vrms** (**0.362 Vrms** in the FFT capture).
- The output is approximately **3.83 Vpp** and **1.412 Vrms**, free of hard clipping.
- The measured voltage gain is approximately **3.90×** (**11.8 dB**) based on RMS levels (about **3.68×** peak-to-peak), closely aligning with the small-signal sweep gain.
- The output is phase-inverted by approximately **179.8°** relative to the input.
- The output waveform shows mild triode asymmetry without rail clipping, reaching approximately **+1.77 V** on the positive peak and **−2.07 V** on the negative peak.

### FFT comparison

<p align="center">
  <img src="pictures/FFT.png" alt="FFT spectra of the amplifier input and output" width="750">
</p>

The FFT identifies the input and output behaviour at the 1 kHz test frequency:

| Channel | RMS level | THD | Notable harmonics |
| --- | ---: | ---: | --- |
| Input | 0.362 Vrms | 0.11% | Predominantly a clean 1 kHz fundamental (H2 −64.0 dB, H3 −68.9 dB) |
| Output | 1.412 Vrms | 9.23% | H2 −22.3 dB, H3 −26.2 dB, H4 −44.5 dB, H5 −45.3 dB, H6 −53.2 dB |

The input spectrum is dominated by the 1 kHz fundamental with harmonics below −64 dBc. At the output, distortion is concentrated almost entirely in the second and third harmonics (**H2** and **H3**), while fourth- and higher-order harmonics drop below **−44 dBc**. This low-order harmonic decay is characteristic of an unclipped low-voltage 12AU7 triode and Class-A MOSFET stage.

### Interpretation

- **Consistent voltage gain:** the 1.04 Vpp (`0.362 Vrms`) input produces an unclipped 3.83 Vpp (`1.412 Vrms`) output, yielding **3.90×** (**11.8 dB**) gain.
- **Moderate, tube-characteristic nonlinearity:** output THD is **9.23%** at this drive level, reflecting soft transfer-curve curvature rather than hard clipping.
- **Clean phase inversion:** the output is inverted by **179.8°**, crossing the reference axis half a cycle after the input.
- **Low-order harmonic dominance:** **H2 (−22.3 dBc)** and **H3 (−26.2 dBc)** dominate the spectrum, with higher harmonics (`H4+`) attenuated by more than 22 dB relative to H2.

These results should be interpreted as measurements for the specific supply voltage, input amplitude, and load used in the experiment. Lower input amplitudes, a reduced output load, or different operating points may produce different gain and THD values.

### Frequency-response (Bode) analysis

A full audio-band Bode sweep was measured from **20 Hz to 19.8 kHz** (1/6-octave smoothed) to characterize small-signal magnitude gain and phase across the audible spectrum:

<p align="center">
  <img src="pictures/analog_bode.png" alt="Measured Bode magnitude and phase response from 20 Hz to 19.8 kHz" width="750">
  <br>
  <em>Measured magnitude gain and phase response (20 Hz–19.8 kHz, 1/6-octave smoothed)</em>
</p>

The measured response is exceptionally flat across the entire audio band:

| Frequency | Measured gain | Relative to 1 kHz |
| ---: | ---: | ---: |
| 20 Hz | 10.76 dB (≈ 3.45×) | −0.10 dB |
| 1 kHz | 10.86 dB (3.49×) | 0.00 dB (reference) |
| 19.8 kHz | 10.79 dB (≈ 3.46×) | −0.07 dB |

Key observations:

- **Ultra-flat passband:** Relative to the **10.86 dB** (**3.49×**) reference gain at 1 kHz, the response drops by only **−0.10 dB** at **20 Hz** and **−0.07 dB** at **19.8 kHz**, staying tightly centered inside the **±0.5 dB** reference band across the full sweep.
- **Wide audio bandwidth:** Neither low-frequency coupling roll-off nor high-frequency parasitic roll-off introduces any meaningful attenuation inside the 20 Hz–19.8 kHz window (both −3 dB cutoff corners lie well outside the audible band).
- **Clean midband phase inversion:** Phase crosses right through **−180.0°** at **1 kHz**, confirming the inverting stage topology seen in the time-domain capture (`179.8°`).
- **Predictable band-edge phase shift:** Phase leads slightly to about **−158°** at **20 Hz** (due to the AC coupling and cathode-bypass capacitors) and lags gently to about **−190.5°** at **19.8 kHz** (about 10.5° of high-frequency phase lag at the top of the audio band).
- **Agreement with single-tone measurements:** The **3.49×** (**10.86 dB**) Bode reference gain aligns well with the 1 kHz transient/FFT test (**3.68×** peak-to-peak, **3.90×** RMS), confirming that the 1 kHz harmonic content stems from tube/stage transfer curvature rather than any broadband frequency-response defect.

> [!NOTE]
> A small-signal Bode sweep characterizes linear magnitude and phase across frequency, whereas the 1 kHz time-domain and FFT measurements capture large-signal harmonic distortion (`THD`). Together they provide a complete picture of both bandwidth and linearity.

### Playing around on an old-school analog oscilloscope

Since a vacuum-tube amplifier belongs at heart to the analog era, I also hooked the board up to a vintage **Hameg HM412-5** dual-trace CRT oscilloscope I found—less for strict numbers and more just to play around and watch the glowing green phosphor traces the old-fashioned way. Seeing the input and inverted output sine waves cross live on the CRT—and pushing a square wave through the tube stage to watch how it reacts—fits the character of the amp right back in the analog age:

| Dual-trace sine wave (gain & 180° inversion) | Pushing a square wave through the amp |
| :---: | :---: |
| <img src="pictures/analog_sine.jpg" alt="Sine wave input and amplified inverted output on a vintage Hameg HM412-5 CRT oscilloscope" width="350"> | <img src="pictures/analog_square.jpg" alt="Square wave test on a vintage Hameg HM412-5 analog CRT oscilloscope" width="350"> |

## LTspice Simulation

<p align="center">
  <img src="pictures/lt.png" alt="LTspice schematic for the TubeAmp hybrid amplifier" width="750">
  <br>
  <em>LTspice schematic used for the TubeAmp transient and frequency analysis</em>
</p>

### LTspice node FFT plots

The following two plots are FFT spectra generated by LTspice for the individual input and output nodes:

<p align="center">
  <img src="pictures/FFT_Vin.png" alt="LTspice FFT capture of the input node" width="750">
  <br>
  <em>LTspice FFT spectrum at the input node (<code>V008</code>)</em>
</p>

<p align="center">
  <img src="pictures/FFT_Vout.png" alt="LTspice FFT capture of the amplifier output" width="750">
  <br>
  <em>LTspice FFT spectrum at <code>Vout</code></em>
</p>

The `V008` input-node spectrum has a strong 1 kHz fundamental and much lower harmonic content. The `Vout` spectrum shows the fundamental followed by prominent harmonics, with energy decreasing toward higher frequencies. This agrees qualitatively with the time-domain waveform distortion and elevated output THD.

### LTspice AC frequency-response analysis

A small-signal AC sweep from **20 Hz to 20 kHz** (`AC 1` on `Rin`, Decade sweep) characterizes the simulated magnitude and phase response at `Vout`:

<p align="center">
  <img src="pictures/sweep_analysis_lt.png" alt="LTspice small-signal AC Bode plot of V(vout) from 20 Hz to 20 kHz" width="750">
  <br>
  <em>LTspice small-signal AC magnitude and phase response at <code>Vout</code> (20 Hz–20 kHz)</em>
</p>

Key observations from the simulated Bode plot:

- **Flat midband magnitude:** Output gain plateaus at approximately **4.04 dB** (about **1.59×**) across the midband from roughly 200 Hz to 10 kHz.
- **Minimal full-band variation:** Gain measures approximately **3.41 dB** at **20 Hz** (about **−0.63 dB** relative to 1 kHz due to the coupling and cathode-bypass capacitors `C2`, `C3`, and `C4`) and **4.00 dB** at **20 kHz** (only **−0.04 dB** high-frequency droop). Across the entire 20 Hz–20 kHz audio band, total gain variation stays well within **0.7 dB**.
- **Inverting phase trajectory:** Phase starts near **−169.3°** at **20 Hz**, crosses **−180.0°** right at **1 kHz**, and reaches **−185.6°** at **20 kHz**—closely matching the hardware Bode phase profile (approximately −158° at 20 Hz, −180° at 1 kHz, and −190.5° at 19.8 kHz).
- **Simulated vs. hardware gain offset:** While the simulated passband shape and phase response closely track the hardware Bode plot, the absolute midband gain in LTspice (**4.04 dB**) is lower than the bench measurement (**10.86 dB**). This is expected because standard mathematical 12AU7 SPICE models (`NH12AU7`, fitted primarily to high-voltage datasheet curves) underestimate triode transconductance in the starved-plate **12 V** operating regime.

The file [`lt_spice/Schematic_1.asc`](lt_spice/Schematic_1.asc) contains the complete simulation circuit. It uses:

- A 12 V DC supply
- A 1 kHz, 0.5 V sinusoidal input source (with `AC 1` configured for small-signal AC analysis)
- A custom `NH12AU7` subcircuit model
- IRF510 MOSFET output stage
- LT317A regulator symbol
- A 5 ms transient analysis

### Open and run the simulation

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Open [`lt_spice/Schematic_1.asc`](lt_spice/Schematic_1.asc).
3. Run the default transient analysis (`.tran 5m`), or replace it with `.ac dec 100 10 100k` for a small-signal frequency-response sweep.
4. Plot `Vout` and the test points `TP1` and `TP3` to inspect the response of the circuit.

Useful starting values in the schematic include:

- Supply: `12 V`
- Input: `1 kHz`, `0.5 V` peak sine (`AC 1` small-signal amplitude)
- Simulation time: `5 ms`
- Output node: `Vout`

You can change the supply voltage, input amplitude, frequency, or component values to investigate gain, distortion, loading, and frequency response.

> [!NOTE]
> Simulation results are for design analysis only. Verify every change against the PCB, datasheets, tube characteristics, heatsinking requirements, and safe operating limits before building or modifying the amplifier.

## Building the Amplifier

<p align="center">
  <img src="TubeAmp.3D.png" alt="3D preview of the TubeAmp PCB assembly" width="700">
  <br>
  <em>3D PCB assembly preview showing component placement</em>
</p>

### 1. Obtain the parts

Use [`TubeAmp.bom.xlsx`](TubeAmp.bom.xlsx) to identify components and values. The BOM may contain supplier links or revision-specific ordering information, so review it before purchasing parts.

### 2. Manufacture the PCB

Choose the Gerber revision that matches the schematic and enclosure you intend to use. Upload the corresponding `.zip` file to a PCB manufacturer. For changes or additional PCB orders, keep a matching revision of the schematic and BOM.

### 3. Assemble the circuit

- Start with low-height components and sockets.
- Install the MOSFET and passives, observing polarity for electrolytic capacitors and diodes.
- Ensure the tube socket and MOSFET mounting are mechanically secure.
- Solder and inspect one section at a time, checking for bridges and incorrect values.
- Mount the tube only after the board and all connections have been verified.

### 4. Power-up and test

- Double-check supply polarity and all PCB connections.
- Start with a 12 V supply current-limited to a low value.
- Test only through a known headphone load or suitable dummy load first.
- Verify tube heating, supply rails, MOSFET temperature, and output behavior without overdriving the amplifier.

| Prototype driving DT 770 PRO headphones | Off-board wired controls & connectors |
| :---: | :---: |
| <img src="pictures/Photo%208-12-26,%2000%2014%2050.jpg" alt="Assembled TubeAmp prototype driving Beyerdynamic DT 770 PRO headphones" width="360"> | <img src="pictures/Photo%208-12-26,%2000%2014%2035.jpg" alt="Angled view of TubeAmp build showing off-board switch and audio wiring" width="360"> |

## Safety

- Do not touch or modify the circuit while power is connected.
- A vacuum tube operates hot and may remain hot after power is removed.
- Components can fail without warning; use an isolated or current-limited bench supply for initial testing.
- Verify the amplifier and headphones are protected against DC at the output before connection.
- Select a supply, connectors, enclosure, and wiring appropriate for the final construction.

This project is intended for people with electronics experience and is not a ready-to-use certified commercial product.

## Experimental Changes

LTspice is the recommended place to test proposed modifications before changing the PCB. Useful experiments include:

- Changing input and feedback impedances
- Evaluating different supply voltages
- Adjusting output coupling and loading
- Measuring gain, phase, THD, and frequency response
- Testing sensitivity to component tolerances

Keep simulation traces and PCB revision notes together when recording a modification.

## Reusing This Project

The complete PCB and documentation are provided to allow reproduction, study, and modification. When publishing a derivative design, retain a clear record of changed component values and PCB revisions.

## License

The project is released under [CC0 1.0 Universal](LICENSE), meaning it is effectively in the public domain to the extent permitted by law. The design is provided as-is without warranties or guarantees of suitability.

## Acknowledgements

Original TubeAmp project by Darmur: <https://github.com/Darmur/tubeamp>
