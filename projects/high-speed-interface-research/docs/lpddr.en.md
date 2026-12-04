<a id="page-top"></a>

<p align="right"><a href="lpddr.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# LPDDR interface research

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Interface research](../README.en.md#page-top)

I designed a **low-voltage TX driver** to compensate for channel loss. For the Combo PHY, I designed and verified **nine TX blocks** and built a Verilog behavioral model of the DQ transmitter.

<p>
  <a href="#lpddr-156-gbs-tx"><img src="../../../assets/readme/nav-lpddr-15p6.svg" alt="Jump to the 15.6 Gb/s transmitter" height="30"></a>
  <a href="#lpddr-combo-phy"><img src="../../../assets/readme/nav-lpddr-combo.svg" alt="Jump to the Combo PHY" height="30"></a>
</p>

## LPDDR 15.6 Gb/s TX

**28 nm circuit simulation** · [ICEIC 2025 · Co-first author](https://doi.org/10.1109/ICEIC64972.2025.10879746)

I added a two-tap FFE to the PI-LVSTL driver to compensate for channel loss at a 0.5 V driver supply. With 8.7 dB of channel loss, enabling the FFE increased the **eye width from 37 to 45.4 ps** and the **eye height from 56.5 to 75.1 mV**.

<table width="715">
<thead><tr><th align="center" width="50%">FFE OFF</th><th align="center" width="50%">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_off.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_off.png" alt="TX simulated eye before FFE: 37 ps, 56.5 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_on.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_on.png" alt="TX simulated eye after FFE: 45.4 ps, 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

[TX architecture and power analysis](lpddr-tx-circuit-verification.en.md#page-top) · [Original eye diagrams](../assets/lpddr_tx_simulated_eye.png)

## LPDDR Combo PHY

**Joint measurements on 28 nm silicon** · [IEEE A-SSCC 2026 · Co-author](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="View full-size LPDDR Combo PHY architecture"><img src="../assets/lpddr_combo_top_architecture_tx_scope.png" alt="LPDDR Combo PHY architecture with nine contributed TX blocks highlighted in orange" width="715"></a>

Orange outlines mark my TX blocks for **DQ0–DQ3, CA0/1, CK, WCK and (R)DQS**. Red and purple show the LPDDR4X and LPDDR5/5X paths, respectively. Light blue marks the shared clock path. [Paper, Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

I designed the measurement PCB and analyzed its transmission characteristics in HFSS. We evaluated the TX eye and RX margins with all four DQs active.

[Combo PHY architecture and measurements](lpddr-combo.en.md#page-top) · [DQ TX model](lpddr-combo.en.md#tx-modeling) · [PCB and HFSS](pcb-hfss-verification.en.md#page-top)

## Verification conditions and results

| Stage | Conditions and results |
|---|---|
| TX circuit simulation | **0.76 pJ/bit** at 15.6 Gb/s with a 1.05 V internal supply and 0.5 V VDDQ |
| Combo TX model | LPDDR5/5X, 20 Gb/s PRBS7, 12.5 dB loss at 10 GHz. Checked serialization, the one-UI delay and eyes across emphasis settings, then verified the four DQ outputs together. |
| Combo silicon | At 14 Gb/s/pin with all four DQs active, the TX eye measured **0.41 UI × 65.3 mV** and the RX margins were **0.25 UI and 25 mV**. |

## Measurement equipment

I used the 86100D and 86118A to observe eye diagrams, the M8195A to generate input signals and the E3631A to supply power. For the RX Shmoo, I linked I2C control with the power supply and MP1800A to log errors across voltage and timing settings.

[Equipment and automation](measurement-equipment.en.md#page-top) · [USB PAM-3](usb4-pam3.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Interface research](../README.en.md#page-top) · [Detailed notes (Korean)](lpddr.md#page-top) · [Back to top](#page-top)
