<a id="page-top"></a>

<p align="right"><a href="lpddr-tx-circuit-verification.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# LPDDR 15.6 Gb/s | Low-voltage TX circuit design

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [LPDDR](lpddr.en.md#page-top)

**28 nm CMOS · Circuit simulation** · [ICEIC 2025 · Co-first author](https://doi.org/10.1109/ICEIC64972.2025.10879746)

I designed the TX with a **two-tap FFE** to compensate for channel loss at a 0.5 V driver supply. I simulated both the schematic and the extracted post-layout netlist.

[FFE comparison](#ffe-comparison) · [Power analysis](#post-layout-verification) · [Combo PHY measurements](lpddr-combo.en.md#lpddr-combo-result)

<a id="lpddr-tx-top-architecture"></a>
<a id="top-architecture"></a>

## TX architecture and signal path

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" title="View full-size LPDDR TX architecture"><img src="../assets/lpddr_tx_circuit_architecture.jpg" alt="LPDDR TX top architecture with 64-bit PRBS, serializers, main/FFE drivers, clocks and ZQ calibration" width="715"></a>

The 64-bit PRBS input passes through 64:4 and 4:1 serializers. The PI-LVSTL driver combines the current bit with the bit from **one UI earlier** for de-emphasis. Driver segments and FFE coefficients set the compensation level. For the ZQ test, I set the output impedance with an external code. [ICEIC 2025, Fig. 2](https://doi.org/10.1109/ICEIC64972.2025.10879746)

<a id="ffe-comparison"></a>

## Eye opening with and without FFE

I compared the two settings at 15.6 Gb/s with a 1.05 V internal supply, 0.5 V VDDQ and 8.7 dB of channel loss.

<table width="715">
<thead><tr><th align="center" width="50%">FFE OFF</th><th align="center" width="50%">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_off.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_off.png" alt="TX simulated eye before FFE: 37 ps, 56.5 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_on.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_on.png" alt="TX simulated eye after FFE: 45.4 ps, 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

| Simulated eye | FFE off | FFE on |
|---|---:|---:|
| Width | 37 ps | **45.4 ps** |
| Height | 56.5 mV | **75.1 mV** |

## Post-layout verification

After DRC and LVS, I extracted the layout parasitics and simulated the resulting netlist in FineSim.

| Metric | Basis | Result |
|---|---|---:|
| Data rate | One PRBS7 period, 127 bits ÷ 8.14 ns | **15.6 Gb/s** |
| TX power | Average currents on both rails | **11.93 mW** |
| Energy per bit | 11.93 mW ÷ 15.6 Gb/s | **0.76 pJ/bit** |

<details>
<summary>PRBS7 period and supply current waveforms</summary>

![One 127-bit PRBS7 period spanning 8.14 ns](../assets/lpddr_tx_circuit_prbs7_period.png)

![Simulated currents and average values for the two supplies](../assets/lpddr_tx_circuit_supply_current.png)

The negative signs reflect the voltage sources’ current reference directions. Using the average current magnitudes over the selected interval gives 9.86 mA × 1.05 V for VDD2H and 3.16 mA × 0.5 V for VDDQ, or about 11.93 mW in total.

</details>

<details>
<summary>Additional eye simulation and TX area</summary>

A separate simulation gave an eye width of **46 ps** and height of **75.7 mV**. The TX occupies **0.0201 mm²**, including PRBS, data, driver, ZQ and clock circuitry.

![Additional simulated TX eye with a width of 46 ps and height of 75.7 mV](../assets/lpddr_tx_circuit_updated_eye.png)

</details>

## Related papers

- [ICEIC 2025 · Low-voltage NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · 15.6 Gb/s circuit simulation
- [IEEE A-SSCC 2026 · LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · 14 Gb/s/pin silicon measurements

[LPDDR Combo silicon evaluation](lpddr-combo.en.md#page-top) · [Measurement equipment](measurement-equipment.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [LPDDR](lpddr.en.md#page-top) · [Detailed notes (Korean)](lpddr-tx-circuit-verification.md#page-top) · [Back to top](#page-top)
