<a id="page-top"></a>

<p align="right"><a href="pcb-hfss-verification.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# PCB design and HFSS analysis

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](pcb-hfss-verification.md#page-top)

I designed the **LPDDR measurement PCB’s circuit, placement and routing** and analyzed its transmission characteristics in HFSS. For the USB TX board, I reviewed GND vias, power delivery and connector clearance, and participated in chip evaluation.

## Board and electromagnetic model

| Measurement PCB | Pad-to-connector HFSS model |
|---|---|
| <img src="../assets/pcb_hfss_lpddr_board_photo.png" alt="Fabricated LPDDR measurement PCB" width="280"> | <img src="../assets/pcb_hfss_lpddr_model.jpg" alt="LPDDR signal routing, ground and vias in HFSS" width="280"> |

The HFSS analysis workflow imports PADS ODB++, checks stackup/materials/thickness and ports/reference ground, and validates the model. I examined frequency-dependent loss and notches to review placement and routing.

## Transmission results

### LPDDR · Six pad-to-connector paths

I compared the HFSS transmission coefficients at 6.4&nbsp;GHz and checked the full sweep for narrow notches before revising the board layout.

| LPDDR · 6.4 GHz | Transmission |
|---|---:|
| Highest of six paths | −1.58 dB |
| Lowest of six paths | −2.14 dB |
| **Spread** | **0.56 dB** |

| Notches across paths | Markers at 6.4 GHz |
|---|---|
| ![Narrow notches in the LPDDR HFSS frequency sweep](../assets/pcb_hfss_lpddr_sparams_notch.jpg) | ![LPDDR HFSS transmission markers at 6.4 GHz](../assets/pcb_hfss_lpddr_sparams_6p4ghz.jpg) |

### USB TX · Clock and data paths

I reviewed the ground vias, VDDQ supply points, VBIAS connections and SMA clearance. The table lists the HFSS transmission coefficients for the port pairs in each plot.

| USB · 12.8 GHz | Red trace | Blue trace |
|---|---:|---:|
| **CLK** | S(3,1)<br>−1.12 dB | S(4,2)<br>−1.11 dB |
| **DATA** | S(1,4)<br>−1.25 dB | S(2,3)<br>−1.26 dB |

| USB CLK | USB DATA |
|---|---|
| ![Clock path transmission at 12.8 GHz](../assets/pcb_hfss_usb_clock_sparams.png) | ![Data path transmission at 12.8 GHz](../assets/pcb_hfss_usb_data_sparams.png) |

[LPDDR Combo silicon results](lpddr-combo.en.md#lpddr-combo-result) · [USB differential measurements](pam3-differential-measurement.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](pcb-hfss-verification.md#page-top) · [Back to top](#page-top)
