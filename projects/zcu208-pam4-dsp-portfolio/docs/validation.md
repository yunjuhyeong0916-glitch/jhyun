<a id="page-top"></a>

<p align="right"><a href="validation.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# PAM4 보드 측정과 FPGA 구현 결과

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[RFSoC 실측](#isi-보드를-통한-rfsoc-측정) · [검출기 비교](#detector-resources) · [전체 자원](#trx-placement) · [타이밍](#route-timing)

## ISI 보드를 통한 RFSoC 측정

ZCU208에서 **8 Gb/s PAM4** 신호를 4 GS/s로 송수신했습니다. 2 GHz에서 DAC → ISI 보드 → ADC 전체 경로의 추정 손실은 약 **41 dB**입니다.

![ZCU208·XM655와 ISI 보드 연결 및 전체 경로의 주파수 응답](../assets/mlsd_paper_isi_measurement_setup.png)

21-tap RX FFE와 3-tap PR 필터를 사용했습니다. 패턴별로 PR 계수를 선택해 PL의 PRBS 검사기가 동기화된 뒤 검사한 비트 수와 오류 수로 BER을 산출했습니다.

| 실측 BER | PRBS7 | PRBS15 |
|---|---:|---:|
| DS-SBM 수신기 | **< 10⁻⁷** | **< 2×10⁻⁶** |

[BER와 PRBS 읽는 법](../../../docs/concepts/measurements.md#term-ber) · [IEEE A-SSCC 2026 · Fig. 5–6](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

<a id="21-tap-ffe3-tap-pr-통계-컨투어"></a>

## PR 응답에 따른 BER 컨투어

![PRBS7과 PRBS15에서 PR 계수에 따라 달라지는 BER](../assets/mlsd_paper_measured_ber_contours.png)

가로축과 세로축은 각각 첫 번째와 두 번째 post-cursor 계수입니다. 색은 log₁₀(BER)를 나타내며 짙은 파란색일수록 오류율이 낮습니다. 두 패턴에서 **Best PR** 위치가 달라 패턴별로 선택한 지점의 BER을 위 표에 표시했습니다.

## FPGA 자원·타이밍

<a id="detector-resources"></a>

### 검출기 단독 자원 비교

| 검출기 | LUT | FF |
|---|---:|---:|
| RS-ACS | 258k | 80k |
| DS-SBM | 166k | 62k |
| **RS-ACS 대비 감소율** | **35.7%** | **22.5%** |

[분기 선택과 구간 결합](architecture.md#ds-sbm-메트릭) · [학위논문의 검출기 자원 비교](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/docs/validation.md#검출기-단독-자원-비교)

<a id="trx-placement"></a>

### 전체 송수신기 자원과 타이밍

[IEEE A-SSCC 2026 Fig. 7](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)의 전체 송수신기 자원은 2026년 6월 14일 배치 결과입니다. RX 경로가 전체 LUT의 96.49%, FF의 98.57%를 사용했습니다.

![FPGA의 TX·RX 배치와 송수신기 경로별 자원 사용량](../assets/mlsd_paper_fpga_resources_layout.jpg)

| 전체 자원 | 6월 14일 배치 | 6월 29일 배치 |
|---|---:|---:|
| LUT | 189,108 | 204,436 |
| FF | 188,846 | 217,999 |
| DSP | 950 | 940 |
| BRAM tiles | 24.5 | 24.5 |

TX·RX FFE와 PR 필터에 전치형 FIR를 적용해 직접형 FIR 대비 LUT를 79.93%, CARRY8을 70.95% 줄였습니다.

<a id="route-timing"></a>

### 배선 후 타이밍

2026년 6월 29일 배선 후 최적화 단계에서 확인한 값입니다. 배선 대상 419,666개 넷을 모두 연결했고 배선 오류는 0건이었습니다.

| 검사 | 최악 여유 시간 | 음수 여유 시간 합계 |
|---|---:|---:|
| Setup | WNS +0.083 ns | TNS 0 ns |
| Hold | WHS +0.010 ns | THS 0 ns |

[타이밍 지표 읽는 법](../../../docs/concepts/hardware-workflow.md#term-timing) · [Vitis 초기화·제어](vitis-bringup.md#page-top)

<a id="adc-캡처-파형채널-응답"></a>
<a id="adc-캡처-재생통계-분석"></a>

## 캡처·재생 분석 자료

[ADC 파형·SBR·캡처 재생·통계 추정](capture-analysis.md#page-top) · [MLSD 설계 판단](design-decisions.md#page-top)

## 관련 연구

[학위논문 · DS-SBM 설계·검증](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top) · [후속 연구 · DP-SMM](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.md#page-top) · [전체 논문](../../../docs/publications.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
