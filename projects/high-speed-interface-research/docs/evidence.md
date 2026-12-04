<a id="page-top"></a>

# 연구 성과와 담당 역할

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[LPDDR](lpddr.md#page-top) · [USB PAM-3](usb4-pam3.md#page-top) · [측정 장비](measurement-equipment.md#page-top) · [전체 논문 목록](../../../docs/publications.md#page-top)

## 연구별 성과

| 논문과 저자 역할 | 검증 범위와 결과 |
|---|---|
| [ICEIC 2025](https://doi.org/10.1109/ICEIC64972.2025.10879746)<br>공동 제1저자 | [LPDDR 저전압 TX](lpddr-tx-circuit-verification.md#page-top) · 회로 시뮬레이션에서 15.6 Gb/s, 0.76 pJ/bit |
| [IEEE A-SSCC 2026](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)<br>공동저자 · 구두 발표 채택 | [LPDDR Combo PHY](lpddr-combo.md#lpddr-combo-result) · DQ 4개를 활성화하고 14 Gb/s/pin에서 TX Eye와 RX 마진 측정 |
| [SMACD 2025](https://doi.org/10.1109/SMACD65553.2025.11092283)<br>공동 제1저자 | [USB TX 모델](usb-tx-modeling.md#page-top) · 40 Gb/s/lane 시뮬레이션 |
| [SMACD 2025](https://doi.org/10.1109/SMACD65553.2025.11092233)<br>공동 제1저자 | [USB RX 모델](usb-rx-ctle-modeling.md#page-top) · 25.6 GBaud/lane 통합 시뮬레이션 |
| [IEEE TVLSI 2026](https://doi.org/10.1109/TVLSI.2026.3701343)<br>공동 제1저자 | [USB PAM-3 TX 칩](pam3-differential-measurement.md#pam3-ffe-result) · 32 Gb/s 차동 신호 측정과 4-tap FFE 프리셋 150개 비교 |

## 담당 역할과 검증 자료

### LPDDR

- **저전압 TX** · 28 nm TX 회로를 설계하고 [레이아웃 전후의 회로 동작과 FFE 적용 효과](lpddr-tx-circuit-verification.md#page-top)를 검증했습니다.
- **Combo PHY** · [TX 9개 블록](lpddr-combo.md#combo-top-architecture)을 설계·검증하고 DQ TX를 Verilog로 모델링했습니다. [단일 DQ TX의 20 Gb/s 시뮬레이션](lpddr-tx-modeling.md#page-top)에서 직렬화·위상 정렬·출력 보상을 확인하고, 4-DQ 통합 모델에서 각 출력의 순서를 검증했습니다.
- **칩 평가** · [측정용 PCB를 설계하고 HFSS로 전달 특성을 분석](pcb-hfss-verification.md#page-top)했습니다. Combo PHY 칩의 TX Eye와 RX Shmoo 측정에도 참여했습니다.

### USB PAM-3

- **TX** · [11B7S 인코더와 스크램블러 RTL](usb-tx-modeling.md#page-top)을 설계하고 합성·배치배선 후 전기 계층에 연결했습니다. 직접 계산한 심볼과 VCS·POSIM 출력을 대조했습니다.
- **RX** · [CTLE 모델의 동작점과 주파수 응답](usb-rx-ctle-modeling.md#page-top)을 조정하고 통합 모델에서 샘플러 연결과 데이터 복원을 확인했습니다.
- **칩 평가** · [USB 보드의 접지·전원 경로](pcb-hfss-verification.md#4-usb-보드에서는-신호-경로와-전원-공급-경로를-함께-검토)를 검토하고 [차동 PAM-3 측정](pam3-differential-measurement.md#page-top)에 참여했습니다. 채널별로 FFE를 바꿔 가며 상·하단 Eye를 비교했습니다.

### 측정 장비와 자동화

LPDDR·USB 평가에는 86100D·86118A, M8195A, E3631A, MP1800A를 사용했습니다. 실험에 따라 M8049A-003 채널 보드와 DPO5204B·DSA72004B 실시간 오실로스코프를 사용했습니다.

2025년 3~5월 RX 평가에서는 [AWG 파형과 샘플레이트를 맞추고 전원·BERT·I²C 제어를 연동](measurement-equipment.md#page-top)했습니다. 오류가 발생하면 해당 조건의 측정을 조기에 종료하고 동작 경계를 탐색해 결과를 CSV로 기록했습니다.

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
