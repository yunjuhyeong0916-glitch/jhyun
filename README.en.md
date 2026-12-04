<a id="page-top"></a>

# <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top"><img align="right" src="assets/readme/nav-ko.svg" width="86" alt="한국어"></a>[Juhyeong Yun](docs/profile.en.md#page-top)

**High-Speed Interface & DSP Transceiver Research**<br>
M.S. candidate in Electronics and Communications Engineering · Kwangwoon University · Feb 2027 (expected)

I research JEDEC [LPDDR](projects/high-speed-interface-research/docs/lpddr.en.md#page-top) and [USB4 Gen4](projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top) interfaces and [DSP-based transceivers](docs/README.en.md#dsp-research) for high-speed links.

[CV](docs/profile.en.md#page-top) · [6 papers](docs/publications.en.md#page-top) · [Validation](#measurement--verification) · [Glossary](docs/glossary.en.md#page-top)

<a id="key-results"></a>

## Selected work

<p align="center">
<a href="projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top"><img width="410" src="assets/readme/card-pam4.en.svg" alt="PAM4 DSP · 8 Gb/s · RFSoC validation · DS-SBM detector RTL and RFSoC integration · 35.7% fewer detector LUTs than RS-ACS"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top"><img width="410" src="assets/readme/card-lpddr.en.svg" alt="LPDDR TX · 15.6 Gb/s · Circuit simulation · Low-voltage TX design and post-layout verification · Eye width grew from 37 to 45.4 ps with FFE"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top"><img width="410" src="assets/readme/card-combo.en.svg" alt="LPDDR Combo · 14 Gb/s/pin · 28 nm silicon · TX design for nine blocks and joint chip testing · TX eye with four DQs active: 0.41 UI · 65.3 mV"></a>
<a href="projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top"><img width="410" src="assets/readme/card-usb.en.svg" alt="USB PAM-3 · 32 Gb/s · 28 nm silicon · TX RTL, RX CTLE model and joint TX measurements · Eye heights with FFE: 21.16 / 19.80 mV"></a>
</p>

[DSP transceivers](#user-content-dsp-research) · [LPDDR and USB interfaces](#user-content-interface-research) · [AI-assisted automation](docs/ai-assisted-dsp-workflow.en.md#page-top)

<details>
<summary><h2 id="dsp-transceiver-research">DSP transceiver research</h2></summary>

<a id="dsp-research"></a>

### [IEEE A-SSCC 2026 | DS-SBM-based PAM4 transceiver DSP](projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top)

<a id="asscc-top-architecture"></a>

#### Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="View full-size A-SSCC PAM4 transceiver architecture"><img src="projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" alt="A-SSCC system architecture showing PS control, PL TX/RX data paths and the DAC–ISI-board–ADC connection" width="715"></a>

The architecture shows PS control, the PL TX/RX data paths and the DAC → ISI board → ADC connection. [Architecture details](projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#asscc-top-architecture)

#### Board measurement setup

<p>
<a href="projects/zcu208-pam4-dsp-portfolio/README.en.md#asscc-result"><img src="projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_isi_measurement_setup.png" alt="ZCU208, XM655 and ISI-board setup for PAM4 physical-channel validation" width="715"></a>
</p>

<blockquote>
<strong>8-Gb/s PAM4 physical-channel validation · <a href="projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#detector-resources">35.7% fewer detector LUTs</a></strong><br>
LUT comparison: detector only, relative to RS-ACS.<br>
<strong>My role:</strong> TX/RX filter and DS-SBM detector RTL, RFSoC integration, control and board validation.<br>
IEEE A-SSCC 2026 · <strong>First author · Accepted</strong>
</blockquote>

[Results](projects/zcu208-pam4-dsp-portfolio/README.en.md#asscc-result) · [Architecture](projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#page-top) · [Vitis bring-up](projects/zcu208-pam4-dsp-portfolio/docs/vitis-bringup.en.md#page-top) · [Paper](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

<details>
<summary>Measurement conditions and BER</summary>

4&nbsp;GS/s; estimated total path loss of about 41&nbsp;dB at 2&nbsp;GHz. At the selected PR responses: **PRBS7 BER < 10⁻⁷**, **PRBS15 BER < 2×10⁻⁶**. Detector FFs decrease by **22.5%** relative to RS-ACS. [Measurements and resources](projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#page-top)

</details>

<a id="masters-thesis--ds-sbm-and-dp-smm-comparison-in-progress"></a>
<a id="journal-preparation--dp-smm-design-and-verification-in-progress"></a>

My [master’s thesis](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.en.md#page-top) describes the DS-SBM architecture and its validation on the RFSoC. The [DP-SMM journal project](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top) is **follow-up work in progress**, extending the design to retain two paths per matrix entry.

<a id="ai-assistance"></a>

I used [AI and MATLAB MCP](docs/ai-assisted-dsp-workflow.en.md#page-top) to help write RTL, build testbenches and automate repeated measurements. [MLSD worked example](docs/concepts/mlsd.en.md#page-top)

</details>

<details>
<summary><h2 id="lpddr--usb-interface-research">LPDDR / USB interface research</h2></summary>

<a id="lpddr--usb-research"></a>
<a id="interface-research"></a>

<p>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top" title="LPDDR 15.6 Gb/s TX circuit design and verification"><img src="assets/readme/nav-lpddr-15p6.svg" alt="LPDDR 15.6 Gb/s TX circuit design and verification" width="147" height="30"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top" title="LPDDR Combo PHY architecture, TX design, modeling and silicon validation"><img src="assets/readme/nav-lpddr-combo.svg" alt="LPDDR Combo PHY architecture, TX design, modeling and silicon validation" width="132" height="30"></a>
<a href="projects/high-speed-interface-research/docs/usb-tx-modeling.en.md#page-top" title="USB TX modeling and RTL verification"><img src="assets/readme/nav-usb-tx.svg" alt="USB TX modeling and RTL verification" width="90" height="30"></a>
<a href="projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.en.md#page-top" title="USB RX CTLE modeling"><img src="assets/readme/nav-usb-rx.svg" alt="USB RX CTLE modeling" width="90" height="30"></a>
<a href="projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#page-top" title="USB TX silicon measurements, differential PAM-3 and FFE verification"><img src="assets/readme/nav-usb-tx-measurement-en.svg" alt="USB TX silicon measurements, differential PAM-3 and FFE verification" width="174" height="30"></a>
</p>

### [LPDDR 15.6&nbsp;Gb/s | Low-voltage TX circuit design](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top)

#### TX top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" title="View full-size LPDDR 15.6 Gb/s TX architecture"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" alt="LPDDR 15.6 Gb/s TX architecture: PRBS, serializers, main/FFE drivers, clock and ZQ" width="715"></a>

The TX serializes 64-bit PRBS data into main and one-UI-delayed paths. [Architecture and verification](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#lpddr-tx-top-architecture)

<table width="715">
<thead><tr><th align="center">FFE OFF</th><th align="center">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center"><a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#ffe-comparison"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_eye_ffe_off.png" alt="15.6-Gb/s low-voltage TX circuit-simulation eye with FFE disabled: width 37 ps, height 56.5 mV" width="330"></a></td>
<td align="center"><a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#ffe-comparison"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_eye_ffe_on.png" alt="15.6-Gb/s low-voltage TX circuit-simulation eye with FFE enabled: width 45.4 ps, height 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

<blockquote>
<strong>15.6&nbsp;Gb/s · Eye width 37 → 45.4&nbsp;ps · Height 56.5 → 75.1&nbsp;mV</strong><br>
<strong>My role:</strong> 28-nm TX circuit design and schematic/post-layout verification.<br>
Circuit simulation · 8.7-dB channel loss · ICEIC 2025 <strong>Co-first author</strong>
</blockquote>

[Circuit and results](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top) · [FFE off/on comparison](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#ffe-comparison) · [Paper](https://doi.org/10.1109/ICEIC64972.2025.10879746)

---

### [LPDDR Combo | TX design, modeling and 28-nm silicon evaluation](projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top)

#### Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="View full-size LPDDR Combo PHY architecture"><img src="projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" alt="LPDDR Combo PHY architecture with nine contributed TX blocks highlighted in orange" width="715"></a>

The PHY shares clock and phase-alignment resources across LPDDR4X/5/5X modes. Orange outlines mark all **nine TX blocks**: DQ0–DQ3, CA0/1, CK, WCK and (R)DQS. My work covers TX circuit design/verification and DQ TX Verilog modeling. [Architecture details](projects/high-speed-interface-research/docs/lpddr-combo.en.md#combo-top-architecture)

<table width="715">
<thead><tr><th align="center" width="50%">TX Eye</th><th align="center" width="50%">RX Shmoo</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="projects/high-speed-interface-research/docs/lpddr-combo.en.md#lpddr-combo-result"><img src="projects/high-speed-interface-research/assets/lpddr_combo_measured_tx_eye.svg?v=2" alt="LPDDR Combo TX eye at 14 Gb/s/pin with four DQs active: 0.41 UI, 65.3 mV" width="330"></a></td>
<td align="center" valign="top"><a href="projects/high-speed-interface-research/docs/lpddr-combo.en.md#lpddr-combo-result"><img src="projects/high-speed-interface-research/assets/lpddr_combo_measured_rx_shmoo.svg?v=2" alt="LPDDR Combo RX Shmoo at 14 Gb/s/pin with four DQs active: 0.25 UI, 25 mV" width="330"></a></td>
</tr></tbody>
</table>

<blockquote>
<strong>14&nbsp;Gb/s/pin · Four DQs active · TX eye 0.41&nbsp;UI / 65.3&nbsp;mV</strong><br>
<strong>My role:</strong> TX circuit design, DQ TX modeling, PCB design, HFSS analysis and joint chip measurements.<br>
28-nm silicon measurements · IEEE A-SSCC 2026 <strong>Co-author · Accepted</strong>
</blockquote>

[TX model and measurements](projects/high-speed-interface-research/docs/lpddr-combo.en.md#lpddr-combo-result) · [PCB/HFSS](projects/high-speed-interface-research/docs/lpddr-combo.en.md#si-pi-board-design) · [Paper](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

---

<a id="usb-research"></a>

### [USB&nbsp;PAM&#8209;3 | TX/RX modeling and TX silicon evaluation](projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top)

#### TX top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" title="View full-size USB PAM-3 TX architecture"><img src="projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" alt="USB PAM-3 TX architecture: 11B7S encoder, scrambler, serializers and four-tap FFE driver" width="715"></a>

Orange outlines mark the 11B7S encoder/scrambler RTL I designed and integrated with the electrical layer. [Architecture and contribution](projects/high-speed-interface-research/docs/usb4-pam3.en.md#usb-tx-top-architecture)

<p>
<a href="projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#pam3-ffe-result"><img src="projects/high-speed-interface-research/assets/pam3_measured_ffe_eye.png" alt="Measured PAM-3 eyes before and after FFE on the same CH3 channel" width="715"></a>
</p>

<blockquote>
<strong>32&nbsp;Gb/s · Eye height with FFE, upper 21.16&nbsp;mV / lower 19.80&nbsp;mV</strong><br>
<strong>My role:</strong> TX RTL, RX CTLE modeling and integrated verification; participation in differential TX silicon measurements.<br>
IEEE TVLSI 2026 <strong>Co-first author</strong>
</blockquote>

[Measurements and FFE](projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#pam3-ffe-result) · [TX model](projects/high-speed-interface-research/docs/usb-tx-modeling.en.md#page-top) · [RX CTLE](projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.en.md#page-top) · [Paper](https://doi.org/10.1109/TVLSI.2026.3701343)

<details>
<summary>Measurement conditions</summary>

CH3: 17.3-dB loss at 10.24&nbsp;GHz · PRBS15 · scrambler on. Upper and lower eyes are compared with FFE off/on on the same channel. [Setup and comparison](projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#page-top)

</details>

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
| [LPDDR Combo](projects/high-speed-interface-research/docs/lpddr-combo.en.md#lpddr-combo-result) | Voltage and timing margins from the TX eye and RX Shmoo |
| [USB PAM&#8209;3](projects/high-speed-interface-research/docs/pam3-differential-measurement.en.md#page-top) | Upper and lower eyes on the same channel with FFE off and on |
| [Automation](projects/high-speed-interface-research/docs/measurement-equipment.en.md#page-top) | Supply, BERT and I²C control for voltage and timing sweeps and boundary searches |

## Research publications

**6 papers · 1 as first author · 4 as co-first author · 1 as co-author** · [Full publication list](docs/publications.en.md#page-top)

<details>
<summary>Six papers and author roles</summary>

### DSP-based transceivers

- **IEEE A-SSCC 2026 · First author · Accepted:** [DS-SBM RFSoC PAM4 transceiver](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

### LPDDR interfaces

- **IEEE A-SSCC 2026 · Co-author · Accepted:** [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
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
