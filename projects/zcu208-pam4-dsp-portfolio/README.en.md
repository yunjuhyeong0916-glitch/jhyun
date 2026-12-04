<a id="page-top"></a>

<p align="right"><a href="README.md#page-top"><img src="../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# 8&nbsp;Gb/s PAM4 transceiver

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Detailed notes (Korean)](README.md#page-top)

[IEEE A-SSCC 2026](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · **First author** · Accepted for oral presentation

I designed the transmit and receive filters and the [DS-SBM detector](../../docs/concepts/mlsd.en.md#term-research) in RTL and integrated them on a ZCU208 RFSoC. The detector recovers data from the received signal by processing **32 symbols per clock** in parallel groups.

The baseline detector, RS-ACS, updates the accumulated error one symbol at a time. Comparing the detectors alone, DS-SBM used **35.7% fewer logic blocks (LUTs)** and **22.5% fewer storage elements (FFs)**. [How to read FPGA resource counts](../../docs/concepts/hardware-workflow.en.md#term-lut)

[Architecture](docs/architecture.en.md#page-top) · [Results](#asscc-result) · [Vitis bring-up](docs/vitis-bringup.en.md#page-top) · [Automation](#board-control-and-automation)

<a id="asscc-top-architecture"></a>

## Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="View full-size A-SSCC PAM4 transceiver architecture"><img src="assets/mlsd_paper_system_architecture.svg" alt="A-SSCC system architecture with PS control, PL TX/RX data paths, RF Data Converter and ISI board" width="715"></a>

The TX filter drives the DAC. The signal passes through the ISI board to the ADC, RX filter and detector. I used the processing system (PS) to update coefficients and a PRBS checker in the programmable logic (PL) to count bit errors. [Block-level operation](docs/architecture.en.md#asscc-top-architecture)

<a id="asscc-result"></a>

## Board measurements and FPGA results

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_isi_measurement_setup.png" title="View full-size ZCU208 and ISI-board measurement setup"><img src="assets/mlsd_paper_isi_measurement_setup.png" alt="ZCU208, XM655 and the ISI board used for the DAC-to-ADC physical-channel evaluation" width="715"></a>

The 4 GS/s link carried uncoded 8 Gb/s PAM4 through a path with an estimated loss of 41 dB at 2 GHz, including the DAC and ADC. I used a 21-tap RX FFE and selected a three-tap partial-response (PR) setting for each pattern.

| Scope | Result |
|---|---|
| [Measured BER](docs/validation.en.md#board-measurements) | PRBS7 **< 10⁻⁷** · PRBS15 **< 2×10⁻⁶** |
| [DS-SBM detector only](docs/validation.en.md#detector-resources) | 166k LUTs · 62k FFs |
| [Full transceiver after placement](docs/validation.en.md#trx-placement) | 189,108 LUTs · 188,846 FFs · 950 DSPs · 24.5 BRAM tiles |
| [Post-route timing](docs/validation.en.md#route-timing) | WNS +0.083 ns · WHS +0.010 ns |

<details>
<summary>BER contours across PR settings</summary>

![Measured RFSoC BER for PRBS7 and PRBS15](assets/mlsd_paper_measured_ber_contours.png)

Darker blue indicates lower BER. Each **Best PR** marker identifies the setting used for that pattern in the table. [Reading BER](../../docs/concepts/measurements.en.md#term-ber)

</details>

## Design choices

![RX equalization, PR shaping and MLSD path selection](assets/ds_sbm_ffe_pr_detection.jpg)

The 21-tap FFE compensates for channel distortion. The separate three-tap PR filter controls how previous symbols affect the current sample. [MLSD](../../docs/concepts/mlsd.en.md#page-top) then finds the symbol sequence that best explains the received waveform.

DS-SBM divides 32 symbols into eight four-symbol segments and evaluates candidate paths in parallel. [Branch selection and segment composition](docs/architecture.en.md#design-choices)

## Board control and automation

I configured a Cortex-A53 Standalone application to initialize CLK104 and RFDC, commit RX coefficients through BRAM and collect samples over UART. [Vitis bring-up](docs/vitis-bringup.en.md#page-top)

To repeat measurements across settings, I linked application builds and launches to UART capture and Python analysis of ILA counters. AI assisted with RTL, testbenches and automation scripts. I checked RTL decisions against the model and measured BER on the board. [MATLAB MCP and automation](../../docs/ai-assisted-dsp-workflow.en.md#page-top)

<details>
<summary>Measurement workflow from coefficient updates to BER</summary>

![PowerShell, Vitis, XSCT, UART capture and ILA counter analysis in Python](../../assets/ai_measurement_harness_en.svg)

</details>

## Related research

[DS-SBM master’s thesis](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.en.md#page-top) · [DP-SMM journal project](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top) · [All publications](../../docs/publications.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Detailed notes (Korean)](README.md#page-top) · [Back to top](#page-top)
