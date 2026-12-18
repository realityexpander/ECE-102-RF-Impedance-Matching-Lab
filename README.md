# ECE-102 RF Impedance Matching Lab

An interactive, self-contained RF transmission-line laboratory by Chris Athanas.

<img width="839" alt="image" src="https://github.com/user-attachments/assets/f9309a5a-26b1-48ce-99dc-2ceb5669f7d9" />

Link to live app: https://realityexpander.github.io/ECE-102-RF-Impedance-Matching-Lab/

## Getting started

Open `index.html` in a modern browser. No installation, dependencies, network connection or build process is required. For GitHub Pages, upload the file as `index.html` (or retain the versioned filename and visit it directly), then enable Pages for the repository branch.

## Three cumulative levels

1. **Core RF transmission:** source, line and load impedance; frequency and power; waveform selection; animated forward/reflected voltage; dual-channel scope; power and VSWR meters; permanently visible coax trade-off graph; standing waves and experiments.
2. **Physical transmission line:** coax geometry, dielectric presets, conductivity, attenuation, breakdown and thermal estimates, movable scope probe and a second impedance section.
3. **Advanced RF engineering:** complex loads, quarter-wave and lumped matching networks, ideal transformer, S-parameter frequency sweep, Smith chart and ideal TDR echo experiment.

Link to conversation: https://chatgpt.com/share/6b25a524-0348-83ea-8413-ce7597943dee

## v3 — Layout update

The collapsible Standing waves · voltage and current panel is now directly beneath the dual-channel oscilloscope, in the same column. The coaxial trade-off graph remains beside the oscilloscope on wide screens. Simulation behavior is unchanged.

## v2 — Live coaxial impedance trade-off

The graph defaults to **Actual cable performance** with independent axes for estimated power capacity (W) and one-way intrinsic cable attenuation (dB). Switch to **Theoretical (normalized)** to view the classical breakdown and conductor-loss curves. Both modes retain a clickable Z₀ cursor and calculated optimum impedances.

- Cable length scales total attenuation; frequency, dimensions, conductivity, dielectric permittivity and loss tangent affect physical loss. The ideal/manual loss curve is deliberately flat against impedance, since it is independent of Z₀.
- Available transmitter power is shown by a horizontal reference, actual incident power by a square at the selected impedance. Delivered power, net input, and heat are shown separately, including mismatch effects.
- The optional capacity curve is the lower of ideal breakdown capacity and the matched-CW local heat-budget estimate, Pthermal = heat budget / (2α), with α in Np/m. These limits describe the first section and are not safety ratings; standing-wave voltage peaks and heating under mismatch can reduce usable power.
- The graph sweeps first-section impedance while holding the second section fixed if enabled. Total intrinsic loss includes both cable sections; it excludes reflection losses and matching-network effects. The actual meter readouts retain the full circuit response.
- Independent velocity factor affects delay, electrical length and phase (and may affect delivered power in mismatched circuits), not intrinsic attenuation by itself. In physical mode it derives from dielectric permittivity. Absolute axes automatically rescale; numeric readouts preserve the actual values.

## Suggested experiments

- Compare 25 Ω and 100 Ω loads on a 50 Ω cable: both produce 2:1 SWR, with opposite reflection polarity.
- Compare open and short circuits: both reflect all incident power on a lossless line.
- Select **Match all three** and sweep Z₀ to isolate the coax power/loss trade-off.
- Enable physical coax and change frequency, diameter and dielectric material. Watch absolute watts and dB update.
- Double cable length: intrinsic total loss doubles in dB. Switch to manual loss and set 2 dB/m over 3 m: the gold curve is flat at 6 dB.
- Compare the source-power reference with the incident-power marker, then deliberately mismatch the load.
- Compare input and load-end SWR with a lossy cable.
- Design a quarter-wave match and sweep away from its design frequency.
- Locate an impedance step using the TDR panel.

## Physics and limitations

The engine uses complex RMS phasors and cascaded ABCD matrices. The source is a Thévenin generator with specified available power. Forward/reflected power is measured at the cable input, delivered power at the load. The physical model uses low-loss TEM coax approximations. For fixed outer diameter and air dielectric, ideal breakdown power peaks at 30 Ω and conductor attenuation is minimized around 76.7 Ω. Thermal estimates are approximate matched-line heat budgets, not actual cable ratings.

Periodic non-sine waveforms are finite Fourier series, normalized to the selected available power; the RF burst repeats and the pulse is AC-coupled. SWR is defined at the selected frequency. The animation is a slowed steady-state representation, not a full switch-on transient. TDR separately calculates causal ideal resistive echoes with a finite event limit. Very large attenuation is numerically capped; very short wavelengths may be undersampled on screen. No nonlinear breakdown, radiation, parasitics, dispersion or temperature feedback is simulated.

The S-parameter sweep uses equal reference impedances Rs and separately plots actual-load power gain. The Smith chart displays input reflection with the actual termination. Matching networks are lossless ideal components.

## Version

v2 — December 17, 2026

©2026 Chris Athanas

[Link to Source](https://github.com/realityexpander/ECE-102-RF-Impedance-Matching-Lab)
