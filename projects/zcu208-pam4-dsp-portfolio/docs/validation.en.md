<a id="page-top"></a>

<p align="right"><a href="validation.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# PAM4 measurements and FPGA implementation

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](validation.md#page-top)

[RFSoC measurements](#board-measurements) · [Detector comparison](#detector-resources) · [Full design](#trx-placement) · [Timing](#route-timing)

<a id="board-measurements"></a>

## RFSoC board measurements

The ZCU208 transmitted and received **8 Gb/s uncoded PAM4** at 4 GS/s. The estimated loss from the DAC through the ISI board to the ADC was **about 41 dB at 2 GHz**.

![ZCU208, XM655 and ISI board with the measured channel response](../assets/mlsd_paper_isi_measurement_setup.png)

The receiver used a 21-tap FFE and a three-tap PR filter. I selected the PR coefficients for each pattern and calculated BER from the error and checked-bit counts after the PL PRBS checker locked.

| Measured BER | PRBS7 | PRBS15 |
|---|---:|---:|
| DS-SBM receiver | **< 10⁻⁷** | **< 2×10⁻⁶** |

[Reading BER and PRBS](../../../docs/concepts/measurements.en.md#term-ber) · [IEEE A-SSCC 2026 · Figs. 5–6](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

## BER contours across PR settings

![Measured PRBS7 and PRBS15 BER contours across PR coefficients](../assets/mlsd_paper_measured_ber_contours.png)

The axes show the first and second post-cursor coefficients. Color represents log₁₀(BER), with darker blue indicating lower error rates. The **Best PR** markers fall at different settings, so the table reports the selected point for each pattern.

<a id="fpga-resources-and-timing"></a>
<a id="detector-resources"></a>

## Detector resource comparison

| Detector only | LUTs | FFs |
|---|---:|---:|
| RS-ACS | 258k | 80k |
| DS-SBM | 166k | 62k |
| **Reduction vs. RS-ACS** | **35.7%** | **22.5%** |

[Branch selection and segment composition](architecture.en.md#design-choices) · [Thesis comparison (Korean)](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/docs/validation.md#검출기-단독-자원-비교)

<a id="trx-placement"></a>

## Complete transceiver implementation

[IEEE A-SSCC 2026 Fig. 7](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) reports the full design after placement on June 14, 2026. The RX path accounts for 96.49% of LUTs and 98.57% of FFs.

![FPGA placement and resource distribution across TX and RX](../assets/mlsd_paper_fpga_resources_layout.jpg)

| Full design | June 14 placement | June 29 placement |
|---|---:|---:|
| LUTs | 189,108 | 204,436 |
| FFs | 188,846 | 217,999 |
| DSPs | 950 | 940 |
| BRAM tiles | 24.5 | 24.5 |

For the TX and RX FFEs and the PR filter, transposed FIRs used 79.93% fewer LUTs and 70.95% fewer CARRY8 blocks than direct-form FIRs.

<a id="route-timing"></a>

## Post-route timing

The June 29, 2026 report shows timing after post-route physical optimization. All 419,666 routable nets were routed with zero routing errors.

| Check | Worst slack | Total negative slack |
|---|---:|---:|
| Setup | WNS +0.083 ns | TNS 0 ns |
| Hold | WHS +0.010 ns | THS 0 ns |

[Timing metrics](../../../docs/concepts/hardware-workflow.en.md#term-timing) · [Vitis control](vitis-bringup.en.md#page-top) · [Capture and replay (Korean)](capture-analysis.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](validation.md#page-top) · [Back to top](#page-top)
