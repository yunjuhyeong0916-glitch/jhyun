<a id="page-top"></a>

<p align="right"><a href="publications.md#page-top"><img src="../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# Research publications

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Detailed notes (Korean)](publications.md#page-top)

**6 papers** · 1 as first author · 4 as co-first author · 1 as co-author

## DSP transceivers

**[8 Gb/s PAM4 transceiver](../projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top)**<br>
IEEE A-SSCC 2026 · **First author · Accepted for oral presentation**<br>
I designed the TX and RX filters and the DS-SBM detector in RTL and validated the link on an RFSoC board. [Architecture](../projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#page-top) · [Board and FPGA results](../projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#page-top)

[An FPGA-Verified DAC/ADC-DSP-Based PAM4 Transceiver with Dual-Survivor Segmented Branch Metric-Matrix-Based Reduced-State MLSD](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

## LPDDR interfaces

**[14 Gb/s/pin Combo PHY](../projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top)**<br>
IEEE A-SSCC 2026 · **Co-author · Accepted for oral presentation**<br>
I designed and verified nine TX blocks, modeled the DQ TX path in Verilog and designed the measurement PCB. I also helped measure the chip.

[A 14-Gb/s/pin LPDDR4X/5/5X Backward-Compatible Combo Controller PHY with Pipelined Sub-LSB ZQ Calibration and Preamble-Aware Fast-Settling Phase Interpolator](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

---

**[15.6 Gb/s low-voltage TX](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top)**<br>
ICEIC 2025 · **Co-first author**<br>
I designed the 28 nm transmitter and verified it in schematic and post-layout simulations.

[A 1.05-V/0.5-V 15.6-Gb/s NRZ Transmitter Achieving 0.76-pJ/bit Energy Efficiency for Low-Power Memory Interfaces](https://doi.org/10.1109/ICEIC64972.2025.10879746)

## USB interfaces

**[32 Gb/s PAM-3 TX chip](../projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top)**<br>
IEEE TVLSI 2026 · **Co-first author**<br>
I designed the 11B7S encoder and scrambler RTL and helped measure the differential PAM-3 output. [FFE measurements](../projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#pam3-ffe-result)

[A 0.0549-pJ/bit/pin/dB PAM-3 Transmitter With Reconfigurable 150-Preset Four-Tap FFE for Various Channel Environments](https://doi.org/10.1109/TVLSI.2026.3701343)

---

**[40 Gb/s/lane TX model](../projects/high-speed-interface-research/docs/usb-tx-modeling.en.md#page-top)**<br>
SMACD 2025 · **Co-first author**<br>
I integrated the TX logic model with the electrical layer and checked symbol order through serialization.

[SystemVerilog-Based Modeling and Verification of 40-Gb/s/Lane PAM-3 Transmitter for USB4.0 Gen4](https://doi.org/10.1109/SMACD65553.2025.11092283)

---

**[25.6 GBaud/lane RX model](../projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.en.md#page-top)**<br>
SMACD 2025 · **Co-first author**<br>
I modeled the RX CTLE and verified equalization and data recovery in the integrated transceiver model.

[SystemVerilog-Based Modeling and Verification of 25.6-GBaud/Lane PAM-3 Receiver](https://doi.org/10.1109/SMACD65553.2025.11092233)

## Ongoing work

- [Master’s thesis on DS-SBM design and RFSoC validation](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.en.md#page-top)
- [DP-SMM journal manuscript and patent application in preparation](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top)

## Related work

[LPDDR and USB research](../projects/high-speed-interface-research/README.en.md#page-top) · [Equipment and automation](../projects/high-speed-interface-research/docs/measurement-equipment.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Detailed notes (Korean)](publications.md#page-top) · [Back to top](#page-top)
