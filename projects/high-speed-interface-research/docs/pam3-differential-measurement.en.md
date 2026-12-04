<a id="page-top"></a>

<p align="right"><a href="pam3-differential-measurement.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# USB PAM-3 | Differential measurements and FFE

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](usb4-pam3.en.md#page-top)

I helped measure the **32 Gb/s differential PAM-3** output of a 28 nm TX chip. We varied the four-tap FFE preset for each channel and checked both the upper and lower eyes.

[Setup](#setup) · [FFE presets](#ffe-presets) · [BER](#ber-results) · [Reading eye diagrams and BER](../../../docs/concepts/measurements.en.md#page-top)

<a id="pam3-ffe-result"></a>

## FFE comparison on the same channel

![Measured CH3 eyes with FFE off (left) and on (right) for PRBS15](../assets/pam3_measured_ffe_eye.png)

CH3 had **17.3 dB** of loss at 10.24 GHz. With PRBS15, the eyes were closed when FFE was off (left). Both opened with the selected CH3 preset (right). [Fig. 13](https://doi.org/10.1109/TVLSI.2026.3701343)

We kept CH3, the 32 Gb/s rate, the enabled scrambler and the FFE preset fixed while changing only the input pattern.

| Measured opening | PRBS15 | PRBS31 |
|---|---:|---:|
| Upper width | 11.19 ps | 10.24 ps |
| Upper height | **21.16 mV** | **20.94 mV** |
| Lower width | 11.67 ps | 9.76 ps |
| Lower height | **19.80 mV** | **17.12 mV** |

The lower eye lost 2.68 mV in height with PRBS31, compared with 0.22 mV for the upper eye.

<a id="ffe-presets"></a>

## Choosing the FFE preset for each channel

We manually swept 150 presets on each channel and compared the resulting eyes. Loss at 10.24 GHz includes the cables and balun. [Section V-C](https://doi.org/10.1109/TVLSI.2026.3701343)

| Path | CH1 | CH2 | CH3 |
|---|---:|---:|---:|
| Channel board | None | 9.05″ | 13.35″ |
| Path loss | 8.46 dB | 14.8 dB | 17.3 dB |
| 2nd pre | 0 | 0.025 | 0.025 |
| 1st pre | 0 | 0.050 | 0 |
| Main | 0.950 | 0.725 | 0.725 |
| Post | 0.050 | 0.200 | 0.250 |

CH1 used PRBS15. We tested CH2 and CH3 with both PRBS15 and PRBS31.

<details>
<summary>Loss curves for the three paths</summary>

![Measured loss versus frequency for all three paths](../assets/pam3_measured_channel_losses.png)

[Fig. 10(c)](https://doi.org/10.1109/TVLSI.2026.3701343)

</details>

<a id="ber-results"></a>

## BER timing opening

For BER measurements, we disabled the scrambler and used a pattern the length of one PRBS7 period. [Fig. 14](https://doi.org/10.1109/TVLSI.2026.3701343)

| 32 Gb/s | CH2 | CH3 |
|---|---:|---:|
| Timing opening @ BER 10⁻¹² | **0.43 UI** | **0.33 UI** |

![BER bathtub curves for CH2 (left) and CH3 (right)](../assets/pam3_measured_ber_bathtub.png)

<a id="setup"></a>

## Measurement setup

![Eye measurement on the left and BER setup on the right](../assets/pam3_measurement_setup.jpeg)

An AWG supplied the TX clock with VDD at 1.0 V and VTT at 1.2 V. We observed TXP/TXN on the Keysight 86100D and 86118A (left) and used the MP1800A for pattern generation and error counting (right). [Fig. 10](https://doi.org/10.1109/TVLSI.2026.3701343)

## Publication

[IEEE TVLSI 2026 · Co-first author](https://doi.org/10.1109/TVLSI.2026.3701343) · [TX model](usb-tx-modeling.en.md#page-top) · [RX CTLE](usb-rx-ctle-modeling.en.md#page-top) · [PCB·HFSS](pcb-hfss-verification.en.md#page-top) · [Instruments](measurement-equipment.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](usb4-pam3.en.md#page-top) · [Detailed notes (Korean)](pam3-differential-measurement.md#page-top) · [Back to top](#page-top)
