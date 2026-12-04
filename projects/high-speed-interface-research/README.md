<a id="page-top"></a>

<p align="right"><a href="README.en.md#page-top"><img src="../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# LPDDR·USB 고속 인터페이스 연구

<!-- page-navigation:top -->
<p>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[LPDDR 설계](docs/lpddr.md#page-top) · [USB PAM&#8209;3 구조](docs/usb4-pam3.md#page-top) · [PCB·HFSS](docs/pcb-hfss-verification.md#page-top) · [측정 장비](docs/measurement-equipment.md#page-top)

## 설계·결과

**LPDDR**에서는 저전압 TX 회로를 설계하고, Combo PHY의 TX 9개 블록과 [DQ TX Verilog 모델](docs/lpddr-tx-modeling.md#page-top)을 맡았습니다.

| 프로젝트 | 검증 방법 | 주요 결과 |
|---|---|---|
| [저전압 TX](docs/lpddr-tx-circuit-verification.md#page-top) | 회로 시뮬레이션 | 15.6 Gb/s · 0.76 pJ/bit |
| [Combo PHY](docs/lpddr-combo.md#page-top) | 28 nm 칩 측정 참여 | 14 Gb/s/pin · TX Eye 0.41 UI, 65.3 mV |

**USB4 Gen4**에서는 TX 인코더·스크램블러 RTL과 RX CTLE 모델을 구현했습니다. 송수신 모델을 통합해 데이터 복원을 검증하고, TX 칩 측정에 참여했습니다.

| 설계·측정 | 검증 방법 | 주요 결과 |
|---|---|---|
| [TX 논리 경로](docs/usb-tx-modeling.md#page-top) | 모델·RTL 검증 | 40 Gb/s/lane |
| [RX CTLE](docs/usb-rx-ctle-modeling.md#page-top) | RX 통합 시뮬레이션 | 25.6 GBaud/lane |
| [TX 칩](docs/pam3-differential-measurement.md#page-top) | 차동 PAM&#8209;3 측정 | 32 Gb/s · 채널별 FFE 비교 |

## PCB·계측

- [LPDDR Combo SI·PI 설계](docs/lpddr-combo-si-pi.md#page-top) · [PCB 배선과 HFSS 전달 특성](docs/pcb-hfss-verification.md#page-top)
- [TX Eye·RX Shmoo](docs/verification-figures.md#page-top) · [계측기 연동과 Shmoo 자동화](docs/measurement-equipment.md#page-top)

## 연구 성과 논문

- **LPDDR** · [ICEIC 2025 저전압 TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · [IEEE A-SSCC 2026 Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
- **USB** · SMACD 2025 [TX 모델](https://doi.org/10.1109/SMACD65553.2025.11092283) · [RX 모델](https://doi.org/10.1109/SMACD65553.2025.11092233) · [IEEE TVLSI 2026 PAM-3 TX](https://doi.org/10.1109/TVLSI.2026.3701343)

[논문별 담당 역할](docs/evidence.md#page-top) · [전체 논문 목록](../../docs/publications.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
