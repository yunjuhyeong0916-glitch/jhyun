<a id="page-top"></a>

<p align="right"><a href="lpddr-tx-circuit-verification.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# LPDDR 15.6 Gb/s | 저전압 TX 회로 설계

<!-- page-navigation:top -->
<p>
  <a href="lpddr.md#page-top" title="LPDDR 연구로 돌아가기"><img src="../../../assets/readme/nav-back-lpddr.svg" alt="LPDDR 연구로 돌아가기" width="94" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

**28 nm CMOS · 회로 시뮬레이션** · [ICEIC 2025 · 공동 제1저자](https://doi.org/10.1109/ICEIC64972.2025.10879746)

0.5 V 드라이버에서 채널 손실을 보상하기 위해 **2-tap FFE**를 적용했습니다. TX 회로를 설계하고 회로도와 배선 기생성분을 반영한 netlist를 각각 시뮬레이션했습니다.

[FFE 전후 비교](#ffe-comparison) · [전력 검증](#post-layout-verification) · [Combo PHY 칩 측정](lpddr.md#검증-결과와-조건)

<a id="lpddr-tx-top-architecture"></a>
<a id="1-main-데이터와-1-ui-지연-데이터를-함께-사용하는-tx"></a>
<a id="top-architecture"></a>

## TX 구조와 신호 경로

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" title="LPDDR TX 전체 구조 확대 보기"><img src="../assets/lpddr_tx_circuit_architecture.jpg" alt="64-bit PRBS, 직렬화, main/1-UI 지연 FFE 경로와 클록·ZQ를 포함한 LPDDR TX 전체 구조" width="715"></a>

64-bit PRBS 입력은 64:4와 4:1 직렬화 단계를 거칩니다. PI-LVSTL 드라이버는 현재 데이터와 **1 UI 전 데이터**를 결합해 de-emphasis를 적용합니다. 드라이버 세그먼트와 FFE 계수로 보상 크기를 조절하고, ZQ 시험에서는 외부 코드로 출력 임피던스를 설정했습니다.

<a id="ffe-comparison"></a>
<a id="2-ffe-적용-전후의-eye로-보상-효과-확인"></a>

## FFE 적용 전후의 Eye

내부 전원 1.05 V, VDDQ 0.5 V, 채널 손실 8.7 dB에서 15.6 Gb/s 신호를 비교했습니다.

<table width="715">
<thead><tr><th align="center" width="50%">FFE OFF</th><th align="center" width="50%">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_off.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_off.png" alt="FFE 적용 전 TX 시뮬레이션 Eye, 37 ps, 56.5 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_tx_circuit_eye_ffe_on.png"><img src="../assets/lpddr_tx_circuit_eye_ffe_on.png" alt="FFE 적용 후 TX 시뮬레이션 Eye, 45.4 ps, 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

| 시뮬레이션 | FFE OFF | FFE ON |
|---|---:|---:|
| Eye 폭 | 37 ps | **45.4 ps** |
| Eye 높이 | 56.5 mV | **75.1 mV** |

<a id="post-layout-verification"></a>
<a id="3-pex-이후-데이터율전력-검증"></a>

## Post-Layout 데이터율과 전력

DRC와 LVS를 거쳐 회로도와 레이아웃의 연결이 일치하는지 확인하고, 기생성분을 추출한 netlist를 FineSim에서 시뮬레이션했습니다.

| 항목 | 산출 근거 | 결과 |
|---|---|---:|
| 데이터율 | PRBS7 한 주기, 127 bit ÷ 8.14 ns | **15.6 Gb/s** |
| TX 전력 | 두 전원 레일의 평균전류로 계산 | **11.93 mW** |
| 비트당 에너지 | 11.93 mW ÷ 15.6 Gb/s | **0.76 pJ/bit** |

<details>
<summary>PRBS7 주기와 전원별 평균전류 파형</summary>

![PRBS7 한 주기 127 bit가 8.14 ns에 반복되는 출력 파형](../assets/lpddr_tx_circuit_prbs7_period.png)

![내부 전원과 드라이버 전원의 시뮬레이션 전류 및 평균값](../assets/lpddr_tx_circuit_supply_current.png)

전압원 기준 방향 때문에 전류가 음수로 표시됩니다. 선택 구간의 평균전류 크기를 사용하면 VDD2H에서 9.86 mA × 1.05 V, VDDQ에서 3.16 mA × 0.5 V로 두 전력의 합은 약 11.93 mW입니다.

</details>

<a id="4-시험자료의-갱신값과-논문공동-측정의-구분"></a>
<a id="4-추가-회로-시뮬레이션"></a>

<details>
<summary>추가 시뮬레이션의 Eye와 TX 면적</summary>

추가 시뮬레이션에서는 Eye 폭 **46 ps**, 높이 **75.7 mV**를 확인했습니다. PRBS·데이터·드라이버·ZQ·클록 경로를 포함한 TX 면적은 **0.0201 mm²**입니다.

![추가 시뮬레이션의 TX Eye, 폭 46 ps와 높이 75.7 mV](../assets/lpddr_tx_circuit_updated_eye.png)

</details>

## 관련 논문

- [ICEIC 2025 · 저전압 NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · 15.6 Gb/s TX 회로 시뮬레이션
- [IEEE A-SSCC 2026 · LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · 14 Gb/s/pin 칩 측정

[Combo TX Verilog 모델](lpddr-tx-modeling.md#page-top) · [측정 장비](measurement-equipment.md#page-top) · [논문·담당 역할](evidence.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="lpddr.md#page-top" title="LPDDR 연구로 돌아가기"><img src="../../../assets/readme/nav-back-lpddr.svg" alt="LPDDR 연구로 돌아가기" width="94" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
