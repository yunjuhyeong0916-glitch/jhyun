<a id="page-top"></a>

<a id="프로젝트"></a>

# 연구 프로젝트

<!-- page-navigation:top -->
<p>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[논문](../docs/publications.md#page-top)

<a id="dsp-transceiver-research"></a>

## DSP 기반 송수신기 연구

**[8 Gb/s PAM4 송수신기](zcu208-pam4-dsp-portfolio/README.md#page-top)** · IEEE A-SSCC 2026 · 제1저자 · 구두 발표 채택

TX·RX 필터와 DS-SBM 검출기를 RTL로 설계하고 ZCU208 RFSoC에서 검증했습니다. [검출기만 비교했을 때](zcu208-pam4-dsp-portfolio/docs/validation.md#detector-resources) RS-ACS 대비 FPGA 논리 자원(LUT)을 35.7% 줄였습니다.

[보드 측정과 FPGA 구현](zcu208-pam4-dsp-portfolio/docs/validation.md#page-top) · [학위논문·저널 연구](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research#page-top)

## LPDDR·USB 인터페이스 연구

**[LPDDR 15.6 Gb/s 저전압 TX](high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top)** · 회로 시뮬레이션

저전압 TX 회로를 설계하고 레이아웃 전후의 동작을 검증했습니다. 15.6 Gb/s에서 에너지 효율은 0.76 pJ/bit입니다.

**[LPDDR Combo PHY](high-speed-interface-research/docs/lpddr-combo.md#page-top)** · 14 Gb/s/pin 칩 측정

TX 9개 블록을 설계·검증하고 DQ TX를 Verilog로 모델링했습니다. 측정용 PCB를 설계하고 [TX Eye와 RX Shmoo 측정](high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result)에 참여했습니다.

**[USB PAM-3](high-speed-interface-research/docs/usb4-pam3.md#page-top)** · 송수신 모델 검증과 32 Gb/s 칩 측정

11B7S 인코더와 스크램블러 RTL을 설계하고 RX CTLE를 모델링했습니다. TX 모델은 40 Gb/s/lane, RX 모델은 25.6 GBaud/lane에서 검증했습니다. [TX 칩의 차동 신호 측정](high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result)에도 참여했습니다.

[인터페이스 연구 개요](high-speed-interface-research/README.md#page-top) · [PCB·HFSS 분석](high-speed-interface-research/docs/pcb-hfss-verification.md#page-top) · [측정 장비·자동화](high-speed-interface-research/docs/measurement-equipment.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
