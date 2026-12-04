<a id="page-top"></a>

<p align="right"><a href="lpddr-combo.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# LPDDR Combo PHY | TX design and 28 nm silicon validation

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [LPDDR](lpddr.en.md#page-top)

**14 Gb/s/pin · Four active DQs** · [IEEE A-SSCC 2026 · Co-author](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

[LPDDR4X and LPDDR5/5X](../../../docs/concepts/interfaces.en.md#term-lpddr) use different write strobes. The Combo PHY switches signal paths by mode so both generations can share the clock and phase-alignment circuitry.

[Silicon results](#lpddr-combo-result) · [DQ TX model](#tx-modeling) · [PCB and HFSS](#si-pi-board-design)

<a id="combo-top-architecture"></a>
<a id="top-architecture"></a>

## PHY architecture and my contribution

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="View full-size LPDDR Combo PHY architecture"><img src="../assets/lpddr_combo_top_architecture_tx_scope.png" alt="LPDDR Combo PHY architecture with nine contributed TX blocks highlighted in orange" width="715"></a>

Orange outlines mark the **nine TX blocks** I designed and verified for DQ0–DQ3, CA0/1, CK, WCK and (R)DQS. I also built the Verilog behavioral model for the DQ transmitter.

Red, purple and light blue show the LPDDR4X, LPDDR5/5X and shared clock paths, respectively. The same phase-alignment circuits serve DQS in LPDDR4X mode and WCK in LPDDR5/5X mode. A phase interpolator and delay line adjust the timing between DQ and the strobe. [Paper, Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

<a id="lpddr-combo-result"></a>

## Silicon results

I designed the measurement PCB and took part in the TX eye and RX Shmoo measurements. We drove **all four DQs at 14 Gb/s/pin** to observe the TX output, then connected the TX to the RX to evaluate the receiver margins.

<table width="715">
<thead><tr><th align="center" width="50%">TX Eye</th><th align="center" width="50%">RX Shmoo</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_tx_eye.svg?v=2" alt="Measured Combo TX eye: 0.41 UI, 65.3 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_rx_shmoo.svg?v=2" alt="Measured Combo RX Shmoo: 0.25 UI, 25 mV" width="330"></a></td>
</tr></tbody>
</table>

| Measurement | Timing | Voltage |
|---|---:|---:|
| TX eye opening | **0.41 UI** | **65.3 mV** |
| RX margin (TX to RX) | **0.25 UI** | **25 mV** |

[Paper, Fig. 5](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · [Reading eyes and Shmoo plots](../../../docs/concepts/measurements.en.md#page-top) · [Equipment and automation](measurement-equipment.en.md#page-top)

## Clock and data paths by mode

| Signal | LPDDR4X | LPDDR5/5X |
|---|---|---|
| Write strobe | DQS | WCK |
| Read strobe | DQS | RDQS |
| CA relative to CK | SDR | DDR |
| Write leveling | DQS to CK | WCK to CK |
| WCK:CK frequency ratio | — | 2:1 or 4:1 |

<details>
<summary>Measured CA, CK and WCK waveforms</summary>

![SDR and DDR CA timing, with WCK:CK ratios of 2:1 and 4:1](../assets/lpddr_combo_measured_clock_modes.png)

The upper plots compare CA with CK. The lower plots show the WCK and CK frequencies in the two LPDDR5/5X modes. [Paper, Fig. 5](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

</details>

## TX modeling

A timing offset in the delayed path could apply pre-emphasis to the wrong transition. I aligned the main and delayed paths before combining their outputs so I could check bit order and **one UI of delay** on the same waveform.

![The DQ model serializes the input, aligns the two paths and applies pre-emphasis](../assets/lpddr_combo_tx_model_path.svg)

The model serializes the 32-bit input in stages down to four bits, then uses a 4:1 serializer on each path. Mode selection sets the voltage swing, and level codes control the emphasis applied to transitions.

I simulated a single TX with **20 Gb/s PRBS7** in LPDDR5/5X mode, using a channel with 12.5 dB loss at 10 GHz.

![Main data, one-UI-delayed data, pre-emphasis output and channel output, from top to bottom](../assets/lpddr_combo_tx_model_waveform_vcs.png)

The traces show the main data, delayed data, pre-emphasis output and channel output, from top to bottom. [Level codes and eye diagrams (Korean)](lpddr-tx-modeling.md#page-top)

## Four-DQ write verification

I drove each transmitter with 32-bit parallel PRBS7 data and checked that all four serial outputs preserved the pattern under the shared clock and mode settings.

![Integrated write simulation showing the four PRBS7 outputs, DQ0 to DQ3](../assets/lpddr_combo_tx_model_dq4_prbs.png)

[Per-DQ delay settings and WCK alignment (Korean)](lpddr-tx-modeling.md#dq별-지연-설정과-wck의-상대-위상)

<a id="si-pi-board-design"></a>

## PCB and HFSS

I designed the measurement PCB, including placement and routing. I modeled the DQ and strobe paths from the chip pads to the connectors in HFSS, including the ground vias. For power delivery, I reviewed the supply and ground connections for each block and the wire bonds between the chip and board.

| Measurement PCB | Chip-on-board assembly |
|---|---|
| <img src="../assets/pcb_hfss_lpddr_board_photo.png" alt="LPDDR Combo measurement board" width="280"> | <img src="../assets/pcb_hfss_lpddr_wirebond_photo.png" alt="Wire bonds from chip pads to PCB" width="280"> |

[Board layout and transmission results](pcb-hfss-verification.en.md#page-top) · [IEEE A-SSCC paper](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · [Low-voltage TX circuit](lpddr-tx-circuit-verification.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [LPDDR](lpddr.en.md#page-top) · [Detailed notes (Korean)](lpddr-combo.md#page-top) · [Back to top](#page-top)
