<a id="page-top"></a>

<p align="right"><a href="architecture.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# PAM4 transceiver architecture · DS-SBM

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](architecture.md#page-top)

[IEEE A-SSCC 2026 · Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · [MLSD example](../../../docs/concepts/mlsd.en.md#page-top) · [Vitis control](vitis-bringup.en.md#page-top) · [Results](validation.en.md#page-top)

<a id="asscc-top-architecture"></a>

## Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="View full-size A-SSCC PAM4 transceiver architecture"><img src="../assets/mlsd_paper_system_architecture.svg" alt="A-SSCC system architecture showing PS, PL, RF Data Converter and ISI-board connections" width="715"></a>

The ZCU208 processing system (PS) sets modes and coefficients through GPIO and BRAM. Programmable logic (PL) sends the TX filter output to the DAC and recovers symbols from samples that return through the ISI board and ADC.

<a id="parallel-datapath"></a>

## 32-symbol parallel processing

The ADC delivers four billion samples per second. At 125 MHz, the receiver must process **32 samples per clock**. On the XCZU48DR-FSVG1517-2-E, both converters run at 4 GS/s. The ADC and DAC datapath clocks are 125 MHz and 500 MHz, respectively.

| Stage | Data flow |
|---|---|
| TX | Map PRBS data to PAM4 levels and shape the waveform with an eight-tap FIR. |
| RFDC and FIFO | Preserve lane order through the valid/ready handshake. |
| RX | Compensate for channel distortion with a 21-tap FFE and shape residual ISI with a three-tap PR filter. |
| Detection and checks | Align decoded symbols with valid and count bit errors after the PRBS checker locks. |

<a id="design-choices"></a>

## Reduced states and segmented metrics

Each add-compare-select (ACS) step needs the previous path cost. Chaining 32 steps in a single cycle would create a long combinational path. DS-SBM computes segment costs in parallel and then combines them.

![Four-state candidate selection on the left and hierarchical composition of eight segment matrices on the right](../assets/mlsd_paper_architecture.png)

1. **Select branches.** The left panel shows two surviving branches per reduced state. A 4×4 matrix stores costs for transitions between the four states.
2. **Combine segments.** The upper right panel splits 32 symbols into eight four-symbol segments. For each pair of adjacent segments, minimize the sum of the two costs over the intermediate state. The tree reduces eight matrices to four, then two, then one.
3. **Recover the sequence.** Apply the final matrix to the incoming path metrics and trace the selected branches to recover symbols. The fixed-point pipeline aligns costs, survivor history and valid signals.

[Design rationale and equations (Korean)](design-decisions.md#page-top) · [Detector resources vs. RS-ACS](validation.en.md#detector-resources)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](architecture.md#page-top) · [Back to top](#page-top)
