<a id="page-top"></a>

<p align="right"><a href="pam3-differential-measurement.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# USB PAM-3 | 채널별 FFE 측정

<!-- page-navigation:top -->
<p>
  <a href="usb4-pam3.md#page-top" title="USB PAM-3 연구로 돌아가기"><img src="../../../assets/readme/nav-back-usb.svg" alt="USB PAM-3 연구로 돌아가기" width="122" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

28 nm TX 칩의 **32 Gb/s 차동 PAM-3 측정**에 참여했습니다. 채널에 따라 4-tap FFE 프리셋을 바꾸며 상단과 하단 Eye가 모두 열리는지 확인했습니다.

[측정 구성](#setup) · [채널별 FFE 계수](#ffe-presets) · [BER](#ber-results) · [Eye와 BER 읽는 법](../../../docs/concepts/measurements.md#page-top)

<a id="pam3-ffe-result"></a>

<a id="같은-채널에서-ffe-적용-전후-비교"></a>

## CH3 측정 · FFE OFF / ON

![CH3에서 PRBS15 신호의 FFE 적용 전(왼쪽)과 후(오른쪽)](../assets/pam3_measured_ffe_eye.png)

CH3의 경로 손실은 10.24 GHz에서 **17.3 dB**입니다. PRBS15 신호에서 왼쪽은 FFE를 꺼서 Eye가 닫힌 상태이고, 오른쪽은 CH3 프리셋을 적용해 두 Eye가 열린 상태입니다. [Fig. 13](https://doi.org/10.1109/TVLSI.2026.3701343)

CH3에서 속도(32 Gb/s), 스크램블러(ON), FFE 계수를 고정하고 입력 패턴만 바꿨습니다.

| 측정 항목 | PRBS15 | PRBS31 |
|---|---:|---:|
| 상단 Eye 폭 | 11.19 ps | 10.24 ps |
| 상단 Eye 높이 | **21.16 mV** | **20.94 mV** |
| 하단 Eye 폭 | 11.67 ps | 9.76 ps |
| 하단 Eye 높이 | **19.80 mV** | **17.12 mV** |

PRBS31에서 하단 Eye 높이는 2.68 mV 줄어 상단 감소량(0.22 mV)보다 차이가 컸습니다.

<a id="ffe-presets"></a>

## 채널별 프리셋을 선택한 과정

채널별로 150개 프리셋을 수동으로 스윕하며 출력 Eye를 비교했습니다. 아래 손실은 10.24 GHz에서 케이블과 balun을 포함한 전체 경로 기준입니다. [Section V-C](https://doi.org/10.1109/TVLSI.2026.3701343)

| 측정 경로 | CH1 | CH2 | CH3 |
|---|---:|---:|---:|
| 채널 보드 | 없음 | 9.05″ | 13.35″ |
| 경로 손실 | 8.46 dB | 14.8 dB | 17.3 dB |
| 2nd pre | 0 | 0.025 | 0.025 |
| 1st pre | 0 | 0.050 | 0 |
| Main | 0.950 | 0.725 | 0.725 |
| Post | 0.050 | 0.200 | 0.250 |

CH1은 PRBS15로, CH2와 CH3은 PRBS15와 PRBS31로 측정했습니다.

<details>
<summary>세 채널의 전체 경로 손실 곡선</summary>

![세 측정 경로의 주파수별 손실](../assets/pam3_measured_channel_losses.png)

[Fig. 10(c)](https://doi.org/10.1109/TVLSI.2026.3701343)

</details>

<a id="ber-results"></a>

## BER bathtub과 timing opening

BER 측정에서는 스크램블러를 끄고 PRBS7 한 주기 길이의 패턴을 사용했습니다. [Fig. 14](https://doi.org/10.1109/TVLSI.2026.3701343)

| 32 Gb/s | CH2 | CH3 |
|---|---:|---:|
| Timing opening @ BER 10⁻¹² | **0.43 UI** | **0.33 UI** |

![BER bathtub, 왼쪽 CH2와 오른쪽 CH3](../assets/pam3_measured_ber_bathtub.png)

<a id="setup"></a>

## 측정 구성과 관측 경로

![Eye 측정 구성(왼쪽)과 BER 측정 구성(오른쪽)](../assets/pam3_measurement_setup.jpeg)

VDD 1.0 V, VTT 1.2 V 조건에서 AWG로 TX 보드에 클록을 공급했습니다. 왼쪽 구성에서는 TXP/TXN 출력을 Keysight 86100D·86118A로 관측했고, 오른쪽 구성에서는 MP1800A로 패턴을 발생시키고 오류를 집계했습니다. [Fig. 10](https://doi.org/10.1109/TVLSI.2026.3701343)

## 관련 논문

[IEEE TVLSI 2026 · 공동 제1저자](https://doi.org/10.1109/TVLSI.2026.3701343) · [TX 모델링](usb-tx-modeling.md#page-top) · [RX CTLE](usb-rx-ctle-modeling.md#page-top) · [PCB·HFSS](pcb-hfss-verification.md#page-top) · [측정 장비](measurement-equipment.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="usb4-pam3.md#page-top" title="USB PAM-3 연구로 돌아가기"><img src="../../../assets/readme/nav-back-usb.svg" alt="USB PAM-3 연구로 돌아가기" width="122" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
