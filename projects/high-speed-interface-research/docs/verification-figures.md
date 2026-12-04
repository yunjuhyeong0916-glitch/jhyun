<a id="page-top"></a>

# LPDDR·USB 검증 그림과 해석

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[LPDDR TX](#lpddr-tx-ffe-적용-전후의-시뮬레이션) · [Combo PHY](#combo-eye) · [USB PAM-3](#usb-eye) · [AWG](#awg-check)

## LPDDR TX: FFE 적용 전후의 시뮬레이션

28 nm TX 회로를 **15.6 Gb/s**에서 시뮬레이션했습니다. 내부 전원은 1.05 V, 드라이버 전원은 0.5 V, 채널 손실은 8.7 dB입니다.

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

[ICEIC 2025, Fig. 6](https://doi.org/10.1109/ICEIC64972.2025.10879746) · [원본 그림](../assets/lpddr_tx_simulated_eye.png) · [TX 회로](lpddr-tx-circuit-verification.md#page-top) · [LPDDR 연구](lpddr.md#page-top)

<a id="lpddr-combo-phy-공동-칩의-eye와-rx-shmoo"></a>
<a id="lpddr-combo-phy-제작-칩의-eye와-rx-shmoo"></a>
<a id="combo-eye"></a>

## LPDDR Combo PHY | TX Eye와 RX Shmoo

28 nm 칩에서 DQ 4개를 동시에 구동하고 **14 Gb/s/pin**에서 TX 출력과 RX 마진을 측정했습니다.

<table width="715">
<thead><tr><th align="center" width="50%">TX Eye</th><th align="center" width="50%">RX Shmoo</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_tx_eye.svg?v=2" alt="Combo TX Eye 측정값, 0.41 UI, 65.3 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_rx_shmoo.svg?v=2" alt="Combo RX Shmoo 측정값, 0.25 UI, 25 mV" width="330"></a></td>
</tr></tbody>
</table>

| 측정 항목 | 시간 | 전압 |
|---|---:|---:|
| TX Eye opening | **0.41 UI** | **65.3 mV** |
| RX 마진 (TX–RX 연결) | **0.25 UI** | **25 mV** |

[IEEE A-SSCC 2026, Fig. 5](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · [TX 설계·측정 참여 범위](lpddr-combo.md#page-top) · [TX 모델](lpddr-tx-modeling.md#page-top) · [PCB·HFSS](pcb-hfss-verification.md#page-top)

<a id="usb-eye"></a>

## USB PAM-3: 같은 채널·패턴에서 FFE 효과 확인

**32 Gb/s**, CH#3, PRBS15, scrambler on 조건에서 FFE 설정만 바꿔 비교했습니다. 채널 손실은 10.24 GHz에서 17.3 dB입니다.

![USB PAM-3 TX의 차동 Eye 측정. 왼쪽은 FFE OFF, 오른쪽은 FFE ON](../assets/pam3_measured_ffe_eye.png)

왼쪽은 FFE를 꺼서 Eye가 닫힌 상태입니다. 오른쪽은 FFE를 적용한 결과로, 상단과 하단 Eye에서 각각 폭과 높이를 읽었습니다.

| FFE ON | Eye 폭 | Eye 높이 |
|---|---:|---:|
| 상단 | **11.19 ps** | **21.16 mV** |
| 하단 | **11.67 ps** | **19.80 mV** |

[IEEE TVLSI 2026, Fig. 13](https://doi.org/10.1109/TVLSI.2026.3701343) · [채널별 FFE 설정](pam3-differential-measurement.md#page-top) · [USB 연구](usb4-pam3.md#page-top) · [TX 모델](usb-tx-modeling.md#page-top) · [RX CTLE](usb-rx-ctle-modeling.md#page-top)

<a id="awg-check"></a>

## AWG 속도 변경: 설정값과 실제 입력을 맞추기

| 샘플레이트 연동 수정 전 | 샘플레이트 연동 수정 후 |
|---|---|
| ![샘플레이트 불일치 상태의 장비 화면](../assets/awg_sample_rate_before.png) | ![샘플레이트 수정 후 장비 화면](../assets/awg_sample_rate_after.png) |

이 구성에서는 13.2 Gb/s 데이터 속도의 1/16인 **825 MHz**를 AUX 입력으로 사용했습니다. BIN 파일을 교체한 뒤 주파수가 달라져 파일과 샘플레이트를 함께 설정하도록 수정하고, 계측기에서 AWG 출력 주파수를 확인했습니다.

[AWG 제어 수정](measurement-equipment.md#awg-파일-전송-이후의-실제-출력까지-확인) · [장비 활용](measurement-equipment.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
