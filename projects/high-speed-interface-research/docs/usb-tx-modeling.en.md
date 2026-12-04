<a id="page-top"></a>

<p align="right"><a href="usb-tx-modeling.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# USB TX | Logic RTL and electrical-layer modeling

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](usb4-pam3.en.md#page-top) · [Detailed notes (Korean)](usb-tx-modeling.md#page-top)

## TX signal path

Sixteen 11B7S encoders map 176 bits to 112 PAM-3 symbols. Each symbol uses two bits internally. The serializer must keep the two 112-bit streams in the same symbol order all the way to the driver.

<img src="../assets/usb_tx_model_electrical_architecture.png" width="715" alt="Parallel MSB and LSB streams pass through serializers and aligners to the four-tap PAM-3 driver">

I implemented the encoder and scrambler RTL, integrated the logic with the XMODEL electrical path and checked the serializer outputs against independently calculated symbol codes.

<a id="usb-tx-ffe-result"></a>

## FFE comparison through the same channel

<table>
<thead><tr><th align="center" width="50%">FFE OFF · Preset 0</th><th align="center" width="50%">FFE ON · Preset 7</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/usb_tx_model_channel_ffe_off.png"><img src="../assets/usb_tx_model_channel_ffe_off.png" alt="TX model eye with main tap only" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/usb_tx_model_channel_ffe_preset7.png"><img src="../assets/usb_tx_model_channel_ffe_preset7.png" alt="TX model eye with pre/post-cursor compensation" width="330"></a></td>
</tr></tbody>
</table>

**Model conditions:** 25.6 GBaud, 1 UI = 39.0625 ps, VDD 1 V, tail-current setting 5 mA, channel loss 9.89 dB at 12.8 GHz. The model uses ideal current sources and manually selected coefficients.

<details>
<summary>FFE coefficients</summary>

Order: `C[-2], C[-1], C[0], C[1]`.

- **Preset 0:** `0, 0, 1, 0`
- **Preset 7:** `0, -0.05, 0.8, -0.15`

</details>

## Verification approach

I traced the MSB and LSB streams in VCS and POSIM to check that the symbol order matched across the RTL, the placed-and-routed netlist and the electrical model.

[SMACD TX model paper](https://doi.org/10.1109/SMACD65553.2025.11092283) · [TX silicon measurements](pam3-differential-measurement.en.md#page-top) · [RX CTLE](usb-rx-ctle-modeling.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](usb4-pam3.en.md#page-top) · [Detailed notes (Korean)](usb-tx-modeling.md#page-top) · [Back to top](#page-top)
