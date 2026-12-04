<a id="page-top"></a>

<p align="right"><a href="architecture.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# PAM4 송수신기 구조 · DS-SBM

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[IEEE A-SSCC 2026 · Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · [MLSD 개념](../../../docs/concepts/mlsd.md#page-top) · [Vitis 제어](vitis-bringup.md#page-top) · [측정·구현 결과](validation.md#page-top)

<a id="논문-전체-구조"></a>
<a id="asscc-top-architecture"></a>

## Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="A-SSCC PAM4 송수신기 전체 구조 확대 보기"><img src="../assets/mlsd_paper_system_architecture.svg" alt="A-SSCC 논문의 FPGA 기반 PAM4 송수신기 PS·PL·RF Data Converter와 ISI 보드 연결 구조" width="715"></a>

ZCU208의 프로세서(PS)는 GPIO와 BRAM으로 모드와 계수를 설정합니다. FPGA 로직(PL)은 TX 필터 출력을 DAC로 보내고, ISI 보드를 통과해 ADC로 돌아온 신호에서 심볼을 복원합니다.

## 병렬 데이터 경로

4 GS/s로 동작하는 ADC의 출력을 125 MHz 클록으로 처리하려면 **한 클록에 32개 샘플**을 받아야 합니다. ZCU208의 XCZU48DR-FSVG1517-2-E에 이 병렬 경로를 구현했습니다. DAC의 샘플링 속도도 4 GS/s이며 송신 데이터 경로는 500 MHz로 동작합니다.

| 단계 | 데이터 처리 방식 |
|---|---|
| TX | PRBS를 PAM4 레벨로 매핑하고 8-tap FIR로 송신 파형을 보상합니다. |
| RFDC·FIFO | 레인 순서를 유지하며 valid·ready 신호로 데이터를 전달합니다. |
| RX | 21-tap FFE로 채널 왜곡을 보상하고 3-tap PR 필터로 잔류 ISI를 조절합니다. |
| 검출·검사 | 복원한 심볼과 valid 신호의 지연을 맞추고 PRBS 검사기가 동기화된 뒤 오류를 집계합니다. |

## DS-SBM 메트릭

심볼마다 이전 경로 비용을 갱신해야 하는 ACS 연산을 32단으로 직렬 연결하면 한 클록에 처리할 조합 경로가 길어집니다. DS-SBM은 구간별 비용을 병렬로 계산한 뒤 합칩니다.

![왼쪽은 네 상태에서 후보를 유지하는 과정, 오른쪽은 여덟 구간의 메트릭 행렬을 결합하는 과정](../assets/mlsd_paper_architecture.png)

1. **후보 선택** — 왼쪽 그림처럼 네 개의 축소 상태마다 두 분기를 남깁니다. 시작 상태와 도착 상태에 따른 비용을 4×4 행렬로 나타냅니다.
2. **구간 결합** — 오른쪽 위에서 32심볼을 네 심볼씩 여덟 구간으로 나눕니다. 인접한 두 구간을 연결할 때 중간 상태별 비용 합의 최솟값을 택해 행렬을 8 → 4 → 2 → 1개로 줄입니다.
3. **경로 복원** — 마지막 행렬로 경로 비용을 갱신하고 선택된 분기의 이력을 따라 수신 심볼을 복원합니다. 고정소수점 연산의 포화와 파이프라인 지연을 고려해 비용·경로 이력·valid를 정렬했습니다.

[후보 선택과 행렬 결합식](design-decisions.md#page-top) · [RS-ACS 대비 검출기 자원](validation.md#detector-resources)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
