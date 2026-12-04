<a id="page-top"></a>

# <a href="profile.md#page-top"><img align="right" src="../assets/readme/nav-ko.svg" width="66" alt="한국어"></a>Juhyeong Yun

**Research CV** · Kwangwoon University · M.S. expected Feb 2027<br>
[wngud1074@kw.ac.kr](mailto:wngud1074@kw.ac.kr) · [Portfolio](../README.en.md#page-top) · [Glossary](glossary.en.md#page-top)

I designed [LPDDR](concepts/interfaces.en.md#term-lpddr) transmitter circuits to JEDEC specifications and verified [USB4 Gen4](concepts/interfaces.en.md#term-usb4) transceiver models. My [DSP](concepts/hardware-workflow.en.md#term-dsp) transceiver research covers detector design and FPGA board validation.

[Education](#education) · [Awards](#awards) · [Projects](#project-participation) · [6&nbsp;papers](#selected-publications)

## Education

**Kwangwoon University** · M.S. in Electronics and Communications Engineering · **GPA&nbsp;4.35/4.50**<br>
Enrolled Sep 2024 · Completed coursework Aug 2026 · Expected graduation Feb 2027

**Kwangwoon University** · B.S. in Electronic Convergence Engineering · **GPA&nbsp;3.60/4.50**<br>
Transferred Mar 2022 · Graduated Aug 2024

**Baekseok University** · Information Security, ICT Division<br>
Enrolled Mar 2017 · Later transferred to Kwangwoon University

## Awards

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/assets/profile/award-2024-circuit-design-bronze.png" title="View full-size award certificate"><img align="right" src="../assets/profile/award-2024-circuit-design-bronze.png" alt="Bronze award certificate, 2024 Korean University Student Semiconductor Circuit Design Competition" width="18%"></a>

**Bronze Award · 2024 Korean University Student Semiconductor Circuit Design Competition**<br>
Team award · ISE (반도체공학회) · 11 Dec 2024

Our team designed a low-voltage, low-power NRZ transceiver in 28&nbsp;nm CMOS. I designed and verified the **[transmitter (TX)](concepts/interfaces.en.md#term-phy) circuit**.

[TX design and results](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top) · [View certificate](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/assets/profile/award-2024-circuit-design-bronze.png)<br clear="all">

<a id="project-participation"></a>

## Research projects

### DSP transceivers

**Semiconductor design technology for next-generation 200+&nbsp;Gb/s interfaces**<br>
Participation · 1 Apr 2026–31 Dec 2026 · Student researcher · In progress<br>
<sub>Funding administered by the Industry-Academic Cooperation Foundation at Sungkyunkwan University</sub>

**My work · [8&nbsp;Gb/s PAM4 transceiver design and FPGA validation](../projects/zcu208-pam4-dsp-portfolio/README.en.md#page-top)**<br>
I designed the [PAM4](concepts/pam-signaling.en.md#term-pam4) TX/RX filters and [MLSD](concepts/mlsd.en.md#page-top) detector in [RTL](concepts/hardware-workflow.en.md#term-rtl), integrated them on an [RFSoC](concepts/hardware-workflow.en.md#term-fpga-rfsoc) board and measured the bit error rate over a physical channel. I used [AI and MATLAB MCP](ai-assisted-dsp-workflow.en.md#page-top) to help write RTL, testbenches and measurement scripts.

---

### LPDDR interfaces

**Memory interface architecture exploration and validation**<br>
Participation · 1 Jan 2025–31 Dec 2026 · In progress

**My work · [LPDDR Combo PHY transmitter design](../projects/high-speed-interface-research/docs/lpddr-combo.en.md#page-top)**<br>
I designed and verified nine TX blocks and wrote a Verilog model of the DQ TX path. I designed the measurement PCB, analyzed its transmission characteristics in HFSS and helped measure the TX eye and RX Shmoo at 14&nbsp;Gb/s/pin.

**Next-generation LPDDR 5/6-class memory interface IP development**<br>
Participation · 4 Sep 2023–30 Aug 2024 · Undergraduate intern<br>
<sub>Commissioned by KEIT (한국산업기술평가관리원)</sub>

**My work · [15.6&nbsp;Gb/s low-voltage transmitter design](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.en.md#page-top)**<br>
I ran schematic and post-layout simulations and compared eye width and height on the same channel with FFE off and on.

---

### USB interfaces

**Terabit-scale light-field display system based on near-display processing (NDP)**<br>
Participation · 1 Apr 2024–31 Dec 2026 · Student researcher · In progress<br>
<sub>Funded by the National Research Foundation of Korea · Administered by Hanyang University</sub>

**My work · [USB4 Gen4 PAM&#8209;3 transceiver modeling and verification](../projects/high-speed-interface-research/docs/usb4-pam3.en.md#page-top)**<br>
I designed the TX 11B7S encoder and scrambler RTL, modeled the RX CTLE and verified the integrated signal path. I also helped measure the differential PAM&#8209;3 output of the 32&nbsp;Gb/s TX chip.

## Selected publications

**First author on 1 paper · Co-first author on 4 · Co-author on 1** &nbsp; [Full publication list](publications.en.md#page-top)

**DSP-based transceivers**

- [DS-SBM RFSoC PAM4 transceiver](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · IEEE A-SSCC 2026 · **First author** · Accepted for oral presentation

**LPDDR interfaces**

- [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · IEEE A-SSCC 2026 · Co-author · Accepted for oral presentation
- [15.6 Gb/s low-voltage NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · ICEIC 2025 · Co-first author

**USB interfaces**

- [PAM&#8209;3 TX with a 150-preset four-tap FFE](https://doi.org/10.1109/TVLSI.2026.3701343) · IEEE TVLSI 2026 · Co-first author
- [USB4 Gen4 PAM&#8209;3 TX model](https://doi.org/10.1109/SMACD65553.2025.11092283) · SMACD 2025 · Co-first author
- [PAM&#8209;3 RX model](https://doi.org/10.1109/SMACD65553.2025.11092233) · SMACD 2025 · Co-first author

## Ongoing papers and patent preparation

- [Master’s thesis · DS-SBM design and RFSoC validation](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.en.md#page-top) · Finalizing the manuscript
- [Journal article · DP-SMM design and verification](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top) · In preparation
- [DP-SMM patent application](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/docs/publications.en.md#page-top) · In preparation

---

[← Portfolio](../README.en.md#page-top) · [Back to top ↑](#page-top)
