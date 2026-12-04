<a id="page-top"></a>

# <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top"><img align="right" src="assets/readme/nav-ko.svg" width="66" alt="한국어"></a>[Juhyeong Yun](docs/profile.en.md#page-top)

**High-Speed Interface & DSP&nbsp;Transceiver&nbsp;Research**<br>
Kwangwoon University · M.S. candidate · Feb&nbsp;2027 (expected)

I study [JEDEC LPDDR](projects/high-speed-interface-research/docs/lpddr.en.md#page-top) and [USB4 Gen4](projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top) interfaces and [DSP transceivers](projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top) for high-speed links.

I designed a low-voltage LPDDR transmitter and PAM4 transceiver RTL. I verified the 8&nbsp;Gb/s FPGA link and helped test the LPDDR Combo chip on a board I designed.

[CV](docs/profile.en.md#page-top) · [6 papers](docs/publications.en.md#page-top) · [Validation](#measurement--verification) · [Glossary](docs/glossary.en.md#page-top)

<a id="key-results"></a>

## Selected work

<p align="center">
<a href="projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top"><img width="370" src="assets/readme/card-pam4.en.svg" alt="PAM4 DSP · 8 Gb/s · FPGA board test · Detector RTL and FPGA integration · 35.7% fewer logic blocks (LUTs) · Detector only, compared with RS-ACS · IEEE A-SSCC 2026 · First author"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top"><img width="370" src="assets/readme/card-lpddr.en.svg" alt="LPDDR TX · 15.6 Gb/s · Circuit simulation · Low-voltage transmitter design · 22.7% wider eye with equalization · FFE off vs. on, 37 ps to 45.4 ps · ICEIC 2025 · Co-first author"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top"><img width="370" src="assets/readme/card-combo.en.svg" alt="LPDDR Combo PHY · 14 Gb/s/pin · 28 nm silicon · Nine TX blocks and joint chip testing · Four data lanes operating together · TX eye of 0.41 UI and 65.3 mV with four DQs active · IEEE A-SSCC 2026 · Co-author"></a>
<a href="projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top"><img width="370" src="assets/readme/card-usb.en.svg" alt="USB PAM-3 · 32 Gb/s · 28 nm silicon · TX logic, RX model and joint chip tests · Both eyes open at 17.3 dB loss · CH3, PRBS15, eye heights of 21.16 and 19.80 mV with FFE · IEEE TVLSI 2026 · Co-first author"></a>
</p>

<details>
<summary><h2 id="dsp-transceiver-research">DSP transceiver research</h2></summary>

<a id="dsp-research"></a>
<a id="asscc-top-architecture"></a>

[FPGA architecture](projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#asscc-top-architecture) · [Board tests and error rates](projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#board-measurements) · [Detector resources](projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#detector-resources) · [MLSD example](docs/concepts/mlsd.en.md#page-top)

The DS-SBM detector used **166k FPGA lookup tables (LUTs)** compared with 258k for the RS-ACS detector. These counts cover only the detector.

<a id="masters-thesis--ds-sbm-and-dp-smm-comparison-in-progress"></a>
<a id="journal-preparation--dp-smm-design-and-verification-in-progress"></a>

My [master’s thesis](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.en.md#page-top) covers DS-SBM design and board validation. In the [DP-SMM follow-up study](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top), I am exploring how retaining two paths per matrix entry affects detection.

<a id="ai-assistance"></a>

I used [AI and MATLAB MCP](docs/ai-assisted-dsp-workflow.en.md#page-top) to help write RTL, develop testbenches and automate repeated measurements.

</details>

<details>
<summary><h2 id="lpddr--usb-interface-research">LPDDR / USB interface research</h2></summary>

<a id="lpddr--usb-research"></a>
<a id="interface-research"></a>

**[LPDDR](projects/high-speed-interface-research/docs/lpddr.en.md#page-top)**

- [Low-voltage TX](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#lpddr-tx-top-architecture) · In the 15.6 Gb/s circuit simulation, [equalization widened the eye](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#ffe-comparison) from 37 to 45.4 ps.
- [Combo PHY](projects/high-speed-interface-research/docs/lpddr-combo.en.md#combo-top-architecture) · I designed and verified nine TX blocks and [modeled the DQ transmitter in Verilog](projects/high-speed-interface-research/docs/lpddr-combo.en.md#tx-modeling). [PCB design and signal integrity](projects/high-speed-interface-research/docs/lpddr-combo.en.md#si-pi-board-design)

<a id="usb-research"></a>

**[USB4 Gen4 PAM&#8209;3](projects/high-speed-interface-research/docs/usb4-pam3.en.md#usb-tx-top-architecture)**

I designed the [11B7S encoder and scrambler RTL](projects/high-speed-interface-research/docs/usb-tx-modeling.en.md#page-top), modeled the [receiver equalizer (CTLE)](projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.en.md#page-top) and helped [measure the TX chip](projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#pam3-ffe-result) with equalization off and on over the same channel.

</details>

## Measurement / verification

<a id="fpga-measurement-and-validation"></a>

**FPGA implementation and board validation**

| Stage | What I checked |
|---|---|
| [Vivado](projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#fpga-resources-and-timing) | Detector LUT and FF counts, plus timing slack for the full FPGA design |
| [Vitis](projects/zcu208-pam4-dsp-portfolio/docs/vitis-bringup.en.md#page-top) | JTAG launch, clock and RFDC setup, and RX coefficient updates |
| [RFSoC](projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#board-measurements) | BER from PRBS checker counts along the DAC → ISI board → ADC path |
| [Automation](docs/ai-assisted-dsp-workflow.en.md#zcu208-measurement-harness) | Per-condition builds and runs, UART logging and ILA counter analysis |

<a id="28-nm-silicon-validation-with-pcb-design-and-hfss-analysis"></a>
<a id="28-nm-chip-measurements--pcb-and-hfss-analysis"></a>

**28 nm silicon measurements and board analysis**

| Stage | Evaluation |
|---|---|
| [PCB and HFSS](projects/high-speed-interface-research/docs/pcb-hfss-verification.en.md#page-top) | LPDDR board transmission and USB TX power and ground paths |
| [LPDDR&nbsp;Combo](projects/high-speed-interface-research/docs/lpddr-combo.en.md#lpddr-combo-result) | Voltage and timing margins from the TX eye and RX Shmoo |
| [USB&nbsp;PAM&#8209;3](projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#page-top) | Upper and lower eyes on the same channel with FFE off and on |
| [Automation](projects/high-speed-interface-research/docs/measurement-equipment.en.md#page-top) | Supply, BERT and I²C control for voltage and timing sweeps and boundary searches |

## Research publications

**6 papers · 1 as first author · 4 as co-first author · 1 as co-author** · [Full publication list](docs/publications.en.md#page-top)

<details>
<summary>Six papers and author roles</summary>

### DSP-based transceivers

- **IEEE A-SSCC 2026 · First author · Accepted for oral presentation:** [DS-SBM RFSoC PAM4 transceiver](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

### LPDDR interfaces

- **IEEE A-SSCC 2026 · Co-author · Accepted for oral presentation:** [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
- **ICEIC 2025 · Co-first author:** [15.6-Gb/s low-voltage NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746)

### USB interfaces

- **IEEE TVLSI 2026 · Co-first author:** [PAM&#8209;3 TX with 150-preset four-tap FFE](https://doi.org/10.1109/TVLSI.2026.3701343)
- **SMACD 2025 · Co-first author:** [USB4 Gen4 PAM&#8209;3 TX model](https://doi.org/10.1109/SMACD65553.2025.11092283)
- **SMACD 2025 · Co-first author:** [PAM&#8209;3 RX model](https://doi.org/10.1109/SMACD65553.2025.11092233)

</details>

---

[Research CV](docs/profile.en.md#page-top) · [Term guide](docs/glossary.en.md#page-top) · [Repository map](docs/README.en.md#documentation-map) · [Verification status](docs/README.en.md#validation-status)

<!-- page-navigation:bottom -->
<p>
  <a href="#page-top" title="Back to top"><img src="assets/readme/nav-top-en.svg" alt="Back to top" width="124" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
