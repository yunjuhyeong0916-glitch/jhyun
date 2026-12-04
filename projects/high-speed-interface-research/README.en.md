<a id="page-top"></a>

<p align="right"><a href="README.md#page-top"><img src="../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# LPDDR and USB high-speed interfaces

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top)

[LPDDR designs](docs/lpddr.en.md#page-top) · [USB PAM-3 architecture](docs/usb4-pam3.en.md#page-top) · [PCB and HFSS](docs/pcb-hfss-verification.en.md#page-top) · [Instruments](docs/measurement-equipment.en.md#page-top)

## LPDDR circuits

I designed a low-voltage transmitter and nine TX blocks for the Combo PHY. I also modeled the Combo DQ TX path in Verilog and participated in silicon measurements.

| Project | Evaluation | Result |
|---|---|---|
| [Low-voltage TX](docs/lpddr-tx-circuit-verification.en.md#page-top) | Circuit simulation | 15.6 Gb/s · 0.76 pJ/bit |
| [Combo PHY](docs/lpddr-combo.en.md#page-top) | 28 nm silicon | 14 Gb/s/pin · TX eye of 0.41 UI and 65.3 mV |

## USB4 Gen4

I implemented the TX encoder and scrambler RTL, modeled the RX CTLE and verified data recovery in the integrated model. I also helped measure the TX chip.

| Project | Evaluation | Result |
|---|---|---|
| [TX logic](docs/usb-tx-modeling.en.md#page-top) | Modeling and RTL checks | 40 Gb/s/lane |
| [RX CTLE](docs/usb-rx-ctle-modeling.en.md#page-top) | Integrated RX simulation | 25.6 GBaud/lane |
| [TX silicon](docs/pam3-differential-measurement.en.md#page-top) | Differential PAM-3 eyes | 32 Gb/s with channel-specific FFE |

## Board design and measurements

- [LPDDR signal and power integrity](docs/lpddr-combo.en.md#si-pi-board-design) · [PCB layout and HFSS analysis](docs/pcb-hfss-verification.en.md#page-top)
- [TX eye and RX Shmoo](docs/lpddr-combo.en.md#lpddr-combo-result) · [Equipment and automated sweeps](docs/measurement-equipment.en.md#page-top)

## Publications

- **LPDDR** · [ICEIC 2025 low-voltage TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · [IEEE A-SSCC 2026 Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
- **USB** · SMACD 2025 [TX model](https://doi.org/10.1109/SMACD65553.2025.11092283) · [RX model](https://doi.org/10.1109/SMACD65553.2025.11092233) · [IEEE TVLSI 2026 PAM-3 TX](https://doi.org/10.1109/TVLSI.2026.3701343)

[All papers and author roles](../../docs/publications.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Detailed notes (Korean)](README.md#page-top) · [Back to top](#page-top)
