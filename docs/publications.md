<a id="page-top"></a>

<p align="right"><a href="publications.en.md#page-top"><img src="../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# 연구 성과 논문

<!-- page-navigation:top -->
<p>
  <a href="README.md#page-top" title="문서 목록으로 돌아가기"><img src="../assets/readme/nav-back-docs.svg" alt="문서 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

**논문 6편** · 제1저자 1편 · 공동 제1저자 4편 · 공동저자 1편

## DSP 기반 송수신기

**[8 Gb/s PAM4 송수신기](../projects/zcu208-pam4-dsp-portfolio/README.md#page-top)**<br>
IEEE A-SSCC 2026 · **제1저자 · 구두 발표 채택**<br>
TX·RX 필터와 DS-SBM 검출기를 RTL로 설계하고 RFSoC 보드에서 검증했습니다. [설계 구조](../projects/zcu208-pam4-dsp-portfolio/docs/architecture.md#page-top) · [보드 측정과 FPGA 구현](../projects/zcu208-pam4-dsp-portfolio/docs/validation.md#page-top)

[An FPGA-Verified DAC/ADC-DSP-Based PAM4 Transceiver with Dual-Survivor Segmented Branch Metric-Matrix-Based Reduced-State MLSD](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

## LPDDR 인터페이스

**[14 Gb/s/pin Combo PHY](../projects/high-speed-interface-research/docs/lpddr-combo.md#page-top)**<br>
IEEE A-SSCC 2026 · **공동저자 · 구두 발표 채택**<br>
TX 9개 블록을 설계·검증하고 DQ TX를 Verilog로 모델링했습니다. 측정용 PCB를 설계하고 칩 측정에 참여했습니다.

[A 14-Gb/s/pin LPDDR4X/5/5X Backward-Compatible Combo Controller PHY with Pipelined Sub-LSB ZQ Calibration and Preamble-Aware Fast-Settling Phase Interpolator](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

---

**[15.6 Gb/s 저전압 TX](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top)**<br>
ICEIC 2025 · **공동 제1저자**<br>
28 nm 송신 회로를 설계하고 레이아웃 전후 시뮬레이션으로 동작을 검증했습니다.

[A 1.05-V/0.5-V 15.6-Gb/s NRZ Transmitter Achieving 0.76-pJ/bit Energy Efficiency for Low-Power Memory Interfaces](https://doi.org/10.1109/ICEIC64972.2025.10879746)

## USB 인터페이스

**[32 Gb/s PAM-3 TX 칩](../projects/high-speed-interface-research/docs/usb4-pam3.md#page-top)**<br>
IEEE TVLSI 2026 · **공동 제1저자**<br>
11B7S 인코더와 스크램블러 RTL을 설계하고 차동 PAM-3 측정에 참여했습니다. [채널별 FFE 비교](../projects/high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result)

[A 0.0549-pJ/bit/pin/dB PAM-3 Transmitter With Reconfigurable 150-Preset Four-Tap FFE for Various Channel Environments](https://doi.org/10.1109/TVLSI.2026.3701343)

---

**[40 Gb/s/lane TX 모델](../projects/high-speed-interface-research/docs/usb-tx-modeling.md#page-top)**<br>
SMACD 2025 · **공동 제1저자**<br>
TX 논리 모델을 전기 계층에 연결해 심볼 순서와 직렬화 동작을 검증했습니다.

[SystemVerilog-Based Modeling and Verification of 40-Gb/s/Lane PAM-3 Transmitter for USB4.0 Gen4](https://doi.org/10.1109/SMACD65553.2025.11092283)

---

**[25.6 GBaud/lane RX 모델](../projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.md#page-top)**<br>
SMACD 2025 · **공동 제1저자**<br>
RX CTLE를 모델링하고 송수신 통합 환경에서 채널 보상과 데이터 복원을 검증했습니다.

[SystemVerilog-Based Modeling and Verification of 25.6-GBaud/Lane PAM-3 Receiver](https://doi.org/10.1109/SMACD65553.2025.11092233)

## 준비 중인 연구

- [석사 학위논문 · DS-SBM 설계와 RFSoC 검증](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top)
- [DP-SMM 저널 논문과 특허 출원 준비](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/docs/publications.md#page-top)

## 관련 설계·결과

[LPDDR·USB 연구 개요](../projects/high-speed-interface-research/README.md#page-top) · [측정 장비·자동화](../projects/high-speed-interface-research/docs/measurement-equipment.md#page-top) · [논문별 검증 자료](../projects/high-speed-interface-research/docs/evidence.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="README.md#page-top" title="문서 목록으로 돌아가기"><img src="../assets/readme/nav-back-docs.svg" alt="문서 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
