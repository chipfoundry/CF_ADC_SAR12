# CF_ADC_SAR12 Datasheet

> 12-bit successive-approximation ADC, 1 Msps at 18 MHz

**Status:** Preliminary.
**Process:** SkyWater 130 nm
**Cells:**
- `CF_ADC_SAR12`, 503.24 × 533 µm (15 µm halo around analog leaf 473.24 × 503 µm)
- `CF_ADC_SAR12_sar_refs`, 533 × 159.835 µm (15 µm halo around analog leaf 503 × 129.835 µm)

**Shuttle status:** Not yet shuttle-proven.

## Overview

`CF_ADC_SAR12` is a 12-bit SAR ADC with a fully differential split-capacitor
DAC array. It converts at up to 1 Msps with an 18 MHz `refclk`. Conversion
framing uses `sof`, `eof`, and `next`. The 12-bit result is `data_out[11:0]`.

The companion `CF_ADC_SAR12_sar_refs` cell provides the on-macro reference
buffer, the reference mux, and the `REFHI` / `REFBY2` outputs. Instantiate both
cells. Wire `REFHI` and `REFBY2` to `vrefhi` and `refby2` unless an external
reference is used.

The ADC runs in single-ended or differential mode. It supports external and
internal reference modes, with or without a bypass capacitor.

## Features

- 12-bit conversion at up to 1 Msps (18 MHz `refclk`)
- Resolution programmable to 10 or 8 bit (left-justified results)
- Four power modes: normal, ½, 1.33×, and ¼
- Reference options: external, internal with bypass capacitor, internal without bypass capacitor, VDDA, and VDDA/2
- Programmable sample window (`sample_width`)
- Separate analog (`pd_ana`) and block (`pd`) power-down
- High-impedance input mode (`hiz`) to reduce source loading

## Operating Conditions

| Parameter | Min | Max | Unit | Notes |
|---|---:|---:|---|---|
| Analog / high-voltage supply (`vdda`) | 1.65 | 5.5 | V | External supply |
| Core supply (`vccd`; `vpwr` at the wrap) | 1.6 | 1.95 | V | Chip PDN |
| Pump supply (`VPUMP`) | 4.0 | 5.5 | V | External pump for the sampling switches. See open issues |
| Junction temperature | −40 | 100 | °C | Industrial |
| Clock frequency, `refclk` | 1.0 | 18.0 | MHz | Maximum 1 Msps at 18 MHz |
| Clock frequency, internal reference without bypass capacitor | 1.0 | 1.6 | MHz | Limits throughput to about 100 ksps |
| Pump clock | ≥ `refclk` | — | MHz | Pump clock must be at least the ADC clock |
| `refclk` low or high time | 25 | — | ns | Measured at `vccd` / 2 |
| Bias current (`ibias2p5u`, `ibias2p5u_1`, `IREF_VREFBUF`) | 2.28 | 2.52 | µA | 2.4 µA nominal |
| Reference voltage on `vref<4:0>` | 1.0 | VDDA − 0.5 | V | |
| `pd_ana` hold voltage | 1.0 | — | V | Holds power-down state |

## Throughput

| Reference mode | Max `refclk` | Sample rate | Notes |
|---|---:|---:|---|
| External VREF | 18 MHz | 1 Msps | |
| Internal VREF with bypass capacitor | 18 MHz | 1 Msps | |
| VDDA as reference | 18 MHz | 1 Msps | |
| Internal VREF without bypass capacitor | 1.6 MHz | 100 ksps | Uses `sample_width` = 2 |

A continuous conversion takes 18 `refclk` cycles. One-shot mode takes one more.

## Reference System

| Reference | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| REFBY2 output, VREF = 1 V | 450 to 750 | 474 to 619 | — | mV | Measured through the DFT path |
| VDDA/2 output, VDDA = 3.3 V | 1400 to 2000 | — | 1630 to 1670 | mV | |
| VDA output, VDDA = 3.3 V | 3000 to 3500 | — | 3300 | mV | |
| Reference mux output error vs external input | ±100 | — | ±9.2 | mV | |
| Reference buffer offset | report | −8.4 to 5.5 | ±9.2 | mV | |
| Reference start-up, 1 µF bypass | ≤ 1.2 | 0.072 to 0.709 | ≤ 1.04 | ms | Start-up is proportional to bypass capacitance |
| Reference start-up, 100 nF bypass | ≤ 120 | 7.2 to 64.1 | ≤ 104 | µs | 100 nF minimum recommended |

Reference options are selected with `S_LV<7:0>` and `muxsarref[2:0]`.
Reference buffer power is set by `PWR_CTRL_VREF[1:0]`. `EN_RESVDA` enables the
VDDA/2 resistor ladder.

## Analog Input

| Parameter | Value | Notes |
|---|---|---|
| Analog input capacitance, `Cin` | 8 pF | Block specification |
| Reference capacitance, `Cref` | 6.4 pF | Block specification |
| Clock input capacitance | 100 fF | Block specification |
| Differential full-scale | ±VREFHI | Codes 0 to 4095 |
| Input common-mode range | GND to VDDA | |
| Single-ended mode | `vinm` tied to `vssa` | Input range 0 to VREFHI. Only 11 bits of effective resolution |

## Electrical Characteristics

Column key:
- **Spec**: design limit.
- **Characterized**: silicon characterization, worst-case range as reported.
- **Simulated**: pre-silicon simulation.

### Accuracy (DC)

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| DNL | −0.7 to 1.5 | −0.51 to 0.92 | ±0.8 | LSB | Mismatch-dominated |
| INL, all modes except DC | ±1.05 | −0.85 to 0.76 | ±0.9 | LSB | Mismatch-dominated |
| INL, 1 Msps, VDDA ≥ 2.7 V | −1.15 to 1.0 | −0.79 to 0.77 | ±0.9 | LSB | Internal VDD as reference. Mismatch-dominated |
| INL, 800 ksps, VDDA < 2.7 V | ±1.0 | −0.67 to 0.59 | ±0.9 | LSB | Internal VDD as reference |
| Full-scale error | ±0.1 | −0.032 to 0.073 | ±0.024 | % | |
| Offset, VREF = 1.024 V | ±2.0 | 0.36 to 0.99 | ±1.5 | mV | |
| Gain error, post calibration | — | — | — | % | Within 0.1% |

Characterized INL and DNL ranges are signed, as reported. Characterized
offset is shown as reported.

### Dynamic Performance

Input at 10 kHz unless stated.

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| SINAD, all modes except below | ≥ 67.8 | 68.9 to 73.3 | ≥ 73.0 | dB | |
| SINAD, internal reference 1 V to VDDA − 0.5 V, 100 ksps | ≥ 67.2 | 68.1 to 73.0 | ≥ 73.0 | dB | |
| SNR, VREF < 2 V | ≥ 68.8 | 69.6 to 72.7 | ≥ 73.0 | dB | |
| SNR, internal reference, VREF < 2 V, 100 ksps | ≥ 68.0 | 68.4 to 73.9 | ≥ 73.0 | dB | |
| SNR, VREF ≥ 2 V | ≥ 70.0 | 71.4 to 73.4 | ≥ 73.0 | dB | |
| ENOB, derived | — | 11.2 to 11.9 | — | bits | Derived from SINAD: (SINAD − 1.76) / 6.02 |
| SFDR | — | — | — | dB | To be added |

### Timing

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| Start-up time, excluding reference start-up in bypass mode | ≤ 10 | — | ≤ 4.5 | µs | |

### Supply Current

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| Total current, external reference | ≤ 1.0 | 0.584 to 0.842 | 0.761 | mA | Combined HV and LV. ff, 5.5 V, 100 °C |
| Total current, internal reference with bypass | ≤ 1.05 | 0.546 to 0.932 | 0.911 | mA | |
| Total current, internal reference, no bypass | ≤ 1.0 | 0.153 to 0.654 | 0.526 | mA | |
| HV (`vdda`) current, external reference | report | 0.243 to 0.503 | 0.382 | mA | ff, 5.5 V, 100 °C for simulation |
| LV (`vccd`) current, external reference | report | 0.291 to 0.354 | 0.344 | mA | ff, 1.95 V, 100 °C for simulation |
| Conversion power at 1 Msps (derived) | — | — | ~2.8 | mW | 5.5 V × 0.382 mA + 1.95 V × 0.344 mA, from simulated rail currents |

### Standby Current

| Parameter | Typical | Worst case | Unit | Conditions |
|---|---:|---:|---|---|
| HV supply (`vdda`), ADC and reference | 10.7 nA | 82.8 nA | nA | Typical: tt, 3.3 V, 25 °C. Worst: 5.5 V, 85 °C |
| LV supply (`vccd`), ADC and reference | 0.47 nA | 8.5 nA | nA | Typical: tt, 3.3 V, 25 °C. Worst: 5.5 V, 85 °C |

## Power Modes

| `icont_lv[1:0]` | Power mode | Throughput |
|---|---|---|
| 00 | Normal | 1 Msps at 18 MHz |
| 01 | ½ power | Scales with `refclk` |
| 10 | 1.33× power | Scales with `refclk` |
| 11 | ¼ power | Scales with `refclk` |

Reduced power modes scale the clock and the throughput by the same factor.

Reference buffer modes (`PWR_CTRL_VREF[1:0]`):
- `00`: normal. With internal reference and bypass capacitor, 1 Msps. Without bypass capacitor, 100 ksps at 1.6 MHz.
- `10`: 2× power, for higher reference performance without a bypass capacitor.
- `01` and `11`: not used.

Power-down:
- `pd` = 1: block power-down.
- `pd_ana` = 1: analog power-down. Hold at 1.0 V or higher.
- `pd_vcmbuf` and `PD_BUF_VREF`: independent power-down for the VCM buffer and the reference buffer.
- `scan_test_mode` = 1: powers down the analog portion during normal operation.

## Conversion Sequence

A conversion starts when `sof` is sampled high on the rising edge of `refclk`,
with `pd` and `pd_ana` low and `enable_hv` high. The sequence is:

1. Auto-zero, about 1.5 `refclk` cycles.
2. Sampling for `sample_width` cycles, less 0.5.
3. Twelve bit-decision cycles, for 12-bit resolution.
4. `data_out[11:0]` is valid in the same cycle `eof` rises. `eof` is one `refclk` cycle wide.

`resolution[1:0]` = `01` or `10` gives 10- or 8-bit left-justified results.
Any other value gives 12-bit.

## Pinout

The pinout shows the integration cells only.

![CF_ADC_SAR12 pinout](generated/CF_ADC_SAR12_pinout.svg)

Full pin list, directions, and widths: see the Pin Description in the package
`README.md`. The package README is the reference for pin names.

## Integration Requirements

- Hook chip PDN as `vpwr` / `vgnd` in both wrap cells. Route `vdda`, `VPUMP`, and the analog I/O separately as signals.
- Provide an external pump supply on `VPUMP` at 4.0 to 5.5 V for the sampling switches.
- `en_pump_lv` controls the internal boost pump, which is separate from `VPUMP`. When set, the internal pump supplies the switch boost voltage. When VDDA is above a threshold between 3 and 4 V, deassert `en_pump_lv` so the boost voltage is driven from VDDA. See open issues for linearity at 5 V.
- `pumpclk` must be at least `refclk`. The recommended, silicon-proven option is to short `pumpclk` to `refclk`.
- Use `sar_refs` for the reference, or drive `vrefhi`, `vreflo`, and `refby2` from chip-level references.
- The bypass capacitor should be 100 nF minimum for internal reference with start-up under 120 µs.
- The reference buffer must charge a 6.4 pF load to VREF within 40% of the ADC clock period. See open issues.
- Leave `ibiasin` unconnected.

## Limitations

- Functional simulation uses the ideal quantizer in `verify/beh_model/`. It is not silicon and not SPICE.
- Liberty is the STA view for `CF_ADC_SAR12`. The reference Liberty covers 28 of 46 LEF pins.
- The analog trim and mux buses `vref[4:0]`, `S_LV[7:0]`, `muxsarref[2:0]`, and `PWR_CTRL_VREF[1:0]` are not in the reference Liberty.
- The Liberty files declare `VPUMP` below the 4.0 to 5.5 V operating range, and the two cells use different values. See open issues.
- West-edge `CF_ADC_SAR12_sar_refs` controls are narrow (~0.15 to 0.28 µm). OpenLane detailed routing may not find an access point.

## Open Issues

Items under review for this preliminary datasheet. Each will be resolved
or removed in a later revision.

1. **Liberty pump voltage.** The source specifies the external pump supply `VPUMP` at 4.0 to 5.5 V. The Liberty files, taken unchanged from the source, declare `VPUMP` at 2.8 to 3.7 V in most corners (5.5 V in the reference-macro files at VDDA = 5.5 V). This appears to be the internal boost level used when the model was built, not the operating range. No timing arc depends on `VPUMP`, so STA results are unaffected. Design to the 4.0 to 5.5 V operating condition. A multi-voltage checker may report a mismatch on this pin, which can be waived. To be confirmed before release.
2. **SFDR.** Not in the source tables. Add a measurement or leave it out.
3. **Conversion power.** Derived from simulated rail currents. Confirm against a measured value, or keep the derived label.
4. **Charge pump: to be released.** The source names the s8pump boost pump as the typical external pump, and it has no public CF cell. The pump voltage and current spec will be released in a later revision.
5. **Reference settling wording.** The source says the reference buffer settles within 40% of "the ADC clock frequency", and it uses 6 pF where the table uses 6.4 pF. Confirm the intended timing and load.
6. **Excluded rows.** Production-test limits and DFT-only measurements are excluded. Confirm that exclusion.
7. **Linearity with the internal boost bypassed at 5 V.** The source reports that bypassing the pump at 5 V degraded linearity on earlier silicon, where the pump enable could not be controlled separately. It expects the cause to be crosstalk and says the `en_pump_lv` option needs to be verified in silicon.

## Revision History

| Version | Date | Notes |
|---|---|---|
| Draft 0.1 | 2026-12-03 | First draft. |
