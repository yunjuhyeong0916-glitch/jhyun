<a id="page-top"></a>

<p align="right"><a href="lpddr.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# LPDDR 인터페이스 연구

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

저전압 TX에서는 **채널 손실을 보상하는 드라이버**를 설계했습니다. Combo PHY에서는 세대에 따라 달라지는 클록에 맞춰 **TX 9개 블록**을 설계·검증하고, DQ TX의 동작을 Verilog로 모델링했습니다.

<p>
  <a href="#lpddr-156-gbs-tx"><img src="../../../assets/readme/nav-lpddr-15p6.svg" alt="LPDDR 15.6 Gb/s 섹션으로 이동" height="30"></a>
  <a href="#lpddr-combo-phy"><img src="../../../assets/readme/nav-lpddr-combo.svg" alt="LPDDR Combo PHY 섹션으로 이동" height="30"></a>
</p>

## LPDDR 15.6 Gb/s TX

**28 nm 회로 시뮬레이션** · [ICEIC 2025 · 공동 제1저자](https://doi.org/10.1109/ICEIC64972.2025.10879746)

드라이버 전압이 0.5 V인 조건에서 채널 손실을 보상하기 위해 PI-LVSTL 드라이버에 2-tap FFE를 적용했습니다. 8.7 dB 손실 채널에서 FFE를 켜면 **Eye 폭은 37 → 45.4 ps, 높이는 56.5 → 75.1 mV**로 증가했습니다.

<table width="715">
<thead><tr><th align="center" width="50%">FFE OFF</th><th align="center" width="50%">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_off.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_off.png" alt="FFE 적용 전 TX 시뮬레이션 Eye, 37 ps, 56.5 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_on.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_on.png" alt="FFE 적용 후 TX 시뮬레이션 Eye, 45.4 ps, 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

[TX 구조와 전력 검증](lpddr-tx-circuit-verification.md#page-top) · [논문 원본 Eye](../assets/lpddr_tx_simulated_eye.png)

## LPDDR Combo PHY

**28 nm 칩 측정 참여** · [IEEE A-SSCC 2026 · 공동저자](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="LPDDR Combo PHY 전체 구조 확대 보기"><img src="../assets/lpddr_combo_top_architecture_tx_scope.png" alt="담당한 DQ·CA·CK·WCK·DQS TX 9개 블록을 주황색으로 강조한 LPDDR Combo PHY 전체 구조" width="715"></a>

주황색으로 표시한 **DQ0–DQ3, CA0/1, CK, WCK, (R)DQS**가 제가 담당한 TX 블록입니다. LPDDR4X와 LPDDR5/5X의 신호 경로는 각각 빨간색과 보라색, 공통 클록 경로는 하늘색입니다. [논문 Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

측정용 PCB를 설계하고 HFSS로 신호 전달 특성을 분석했습니다. 칩 측정에서는 DQ 4개를 동시에 구동해 출력 Eye와 수신 마진을 확인했습니다.

[Combo PHY 구조와 측정 결과](lpddr-combo.md#page-top) · [DQ TX 모델](lpddr-tx-modeling.md#page-top) · [SI·PI 설계](lpddr-combo-si-pi.md#page-top) · [PCB·HFSS](pcb-hfss-verification.md#page-top)

## 검증 결과와 조건

| 검증 단계 | 조건과 결과 |
|---|---|
| TX 회로 시뮬레이션 | 15.6 Gb/s, 내부 전원 1.05 V, VDDQ 0.5 V에서 **0.76 pJ/bit** |
| Combo TX 모델 | LPDDR5/5X 모드, 20 Gb/s PRBS7, 10 GHz에서 손실 12.5 dB. 직렬화와 1 UI 지연, 코드별 Eye를 확인하고 4-DQ 통합 출력을 검증 |
| Combo 칩 측정 | 14 Gb/s/pin, 4-DQ 활성 시 TX Eye **0.41 UI · 65.3 mV**, RX 마진 **0.25 UI · 25 mV** |

## 측정 장비와 사용 목적

86100D·86118A로 Eye를 관측했습니다. M8195A로 입력 신호를 만들고 E3631A로 전원을 공급했습니다. RX Shmoo는 I2C 제어와 전원 공급기, MP1800A를 연동해 전압과 타이밍에 따른 오류를 기록했습니다.

[장비·Shmoo 자동화](measurement-equipment.md#page-top) · [Eye·Shmoo 비교](verification-figures.md#lpddr-tx-ffe-적용-전후의-시뮬레이션) · [논문·담당 역할](evidence.md#page-top) · [USB PAM-3](usb4-pam3.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
