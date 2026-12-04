<a id="page-top"></a>

<p align="right"><a href="usb4-pam3.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# USB4 Gen4 PAM-3 | TX design and RX modeling

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top)

I designed the 11B7S encoder and scrambler RTL for the **32 Gb/s PAM-3 transmitter** and integrated the logic with the electrical layer after synthesis and place-and-route. On the receiver side, I modeled the CTLE and verified end-to-end data recovery.

<a id="usb-tx-top-architecture"></a>

## TX signal path

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" title="View full-size USB PAM-3 TX architecture"><img src="../assets/usb_pam3_top_architecture_contribution.png" alt="USB PAM-3 TX top architecture including logic, serialization, retimer, UI delays, four-tap FFE and clock path" width="715"></a>

Orange outlines mark the logic I implemented. Sixteen encoders map **176 bits to 112 PAM-3 symbols**. The scrambler output splits into MSB and LSB streams for serialization and delay alignment before the four-tap FFE driver. The gray RS-FEC and pre-coder blocks are omitted in this implementation. [IEEE TVLSI Fig. 1](https://doi.org/10.1109/TVLSI.2026.3701343)

## Verification results

| Stage | Rate | What I checked |
|---|---|---|
| [TX model](usb-tx-modeling.en.md#page-top) | 40 Gb/s/lane | Encoding, scrambling and serial bit order |
| [RX model](usb-rx-ctle-modeling.en.md#page-top) | 25.6 GBaud/lane | CTLE compensation and middle-level stability |
| [28 nm TX chip](pam3-differential-measurement.en.md#page-top) | 32 Gb/s | Eye openings with channel-specific FFE presets |

I compared the TX outputs from VCS and POSIM against independently calculated symbols. For the RX, I fixed the bias and input common-mode voltage before comparing frequency response and output eyes across CTLE resistance and capacitance settings.

## Channel-dependent silicon evaluation

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/pam3_measured_ffe_eye.png" title="View full-size measured PAM-3 eyes"><img src="../assets/pam3_measured_ffe_eye.png" alt="Measured PAM-3 eyes before and after FFE on the same channel" width="715"></a>

I helped measure the TX chip with **FFE off (left) and on (right)**. With PRBS15 on CH3 (17.3 dB loss at 10.24 GHz), the selected preset produced an upper eye height of **21.16 mV** and a lower eye height of **19.80 mV**.

[Presets, eyes and BER](pam3-differential-measurement.en.md#pam3-ffe-result) · [Instruments](measurement-equipment.en.md#page-top) · [PCB and HFSS](pcb-hfss-verification.en.md#page-top)

## Publications

**Co-first author** · SMACD 2025 [TX model](https://doi.org/10.1109/SMACD65553.2025.11092283) · [RX model](https://doi.org/10.1109/SMACD65553.2025.11092233) · [IEEE TVLSI 2026 TX silicon](https://doi.org/10.1109/TVLSI.2026.3701343)

[All papers and author roles](../../../docs/publications.en.md#page-top)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](usb4-pam3.md#page-top) · [Back to top](#page-top)
