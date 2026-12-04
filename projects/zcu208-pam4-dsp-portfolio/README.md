<a id="page-top"></a>

<p align="right"><a href="README.en.md#page-top"><img src="../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# 8&nbsp;Gb/s PAM4 송수신기

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="연구 목록으로 돌아가기"><img src="../../assets/readme/nav-back-research.svg" alt="연구 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[IEEE A-SSCC 2026](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · **제1저자** · 구두&nbsp;발표&nbsp;채택

송수신 필터와 [DS-SBM 검출기](../../docs/concepts/mlsd.md#term-research)를 RTL로 설계하고 ZCU208 RFSoC에 통합했습니다. 검출기는 수신 신호를 여러 구간으로 나눠 **한 클록에 32심볼**을 병렬로 처리하며 데이터를 복원합니다.

기존 검출기(RS-ACS)는 심볼마다 누적 오차를 갱신합니다. 검출기만 비교했을 때 DS-SBM은 [FPGA 논리 블록(LUT)과 저장 소자(FF)](../../docs/concepts/hardware-workflow.md#term-lut)를 각각 **35.7%**, **22.5%** 적게 사용했습니다.

[설계 구조](docs/architecture.md#page-top) · [측정 결과](#asscc-result) · [Vitis 구동](docs/vitis-bringup.md#page-top) · [자동화](#ai-활용검증-자동화)

<a id="asscc-top-architecture"></a>

## Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="A-SSCC PAM4 송수신기 전체 구조 확대 보기"><img src="assets/mlsd_paper_system_architecture.svg" alt="A-SSCC 논문의 PS 제어·PL TX/RX 데이터 경로·RF Data Converter·ISI 보드 연결 구조" width="715"></a>

TX 필터에서 나온 신호는 DAC와 ISI 보드를 거쳐 ADC, RX 필터, 검출기로 이어집니다. PS에서 필터 계수를 바꾸고 PL의 PRBS 검사기로 수신 오류를 집계했습니다. [블록별 동작](docs/architecture.md#asscc-top-architecture)

<a id="asscc-result"></a>

## 시스템 측정·FPGA 구현 결과

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_isi_measurement_setup.png" title="ZCU208·ISI 보드 측정 구성 확대 보기"><img src="assets/mlsd_paper_isi_measurement_setup.png" alt="ZCU208·XM655와 ISI 보드를 연결한 실제 측정 구성과 채널 응답" width="715"></a>

4 GS/s에서 8 Gb/s PAM4 신호를 전송했습니다. 2 GHz에서 DAC부터 ADC까지의 전체 경로 손실은 약 41 dB로 추정했습니다. 21-tap RX FFE와 3-tap PR 필터를 사용하고 패턴별로 PR 계수를 선택했습니다.

| 검증 범위 | 결과 |
|---|---|
| [RFSoC 실측 BER](docs/validation.md#isi-보드를-통한-rfsoc-측정) | PRBS7 **< 10⁻⁷** · PRBS15 **< 2×10⁻⁶** |
| [DS-SBM 검출기 단독](docs/validation.md#detector-resources) | LUT 166k · FF 62k |
| [송수신기 전체 배치](docs/validation.md#trx-placement) | LUT 189,108 · FF 188,846 · DSP 950 · BRAM 24.5 |
| [배선 후 타이밍](docs/validation.md#route-timing) | WNS +0.083 ns · WHS +0.010 ns |

<details>
<summary>PR 계수에 따른 BER 컨투어</summary>

![PRBS7과 PRBS15의 RFSoC 실측 BER 컨투어](assets/mlsd_paper_measured_ber_contours.png)

짙은 파란색일수록 BER이 낮습니다. 각 패턴의 **Best PR** 지점이 위 표에 해당합니다. [BER 읽는 방법](../../docs/concepts/measurements.md#term-ber)

</details>

## 설계·구현

### RX FFE와 PR 필터의 역할

![RX FFE의 채널 등화, PR 필터의 잔류 ISI 형성, MLSD의 경로 선택](assets/ds_sbm_ffe_pr_detection.jpg)

21-tap FFE로 채널 왜곡을 줄인 뒤, 3-tap PR 필터로 이전 심볼이 현재 샘플에 미치는 영향을 조절합니다. [MLSD](../../docs/concepts/mlsd.md#page-top)는 이 응답을 바탕으로 수신 파형을 가장 잘 설명하는 심볼열을 찾습니다.

DS-SBM은 32심볼을 네 심볼씩 여덟 구간으로 나눠 각 구간의 후보 경로를 병렬로 평가합니다. [후보 선택과 구간 결합](docs/design-decisions.md#page-top)

### 송수신 경로

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/pam4_signal_path.svg" title="PAM4 송수신 경로와 런타임 계수 제어 확대 보기"><img src="assets/pam4_signal_path.svg" alt="PAM4 송수신 경로와 런타임 계수 제어" width="1000"></a>

[ADC 캡처 파형·재생 분석](docs/capture-analysis.md#page-top) · [32심볼 병렬 처리](docs/architecture.md#병렬-데이터-경로)

## Vitis 기반 보드 구동

Cortex-A53에서 실행하는 Standalone 앱으로 CLK104와 RFDC를 초기화했습니다. RX 계수를 BRAM에 쓴 뒤 적용 시점을 제어하고 수신 샘플을 UART CSV로 수집했습니다. [계수 적용과 캡처 수집](docs/vitis-bringup.md#계수-적용과-캡처-수집)

## AI 활용·검증 자동화

계수별로 같은 측정을 반복하기 위해 Vitis 앱 빌드와 실행, UART 수집, ILA 카운터 분석을 연결했습니다. RTL·테스트벤치와 자동화 코드 작성에 AI를 활용했고, 모델과 RTL의 판정 결과를 대조한 뒤 보드에서 BER을 확인했습니다. [MATLAB MCP와 측정 자동화](../../docs/ai-assisted-dsp-workflow.md#page-top)

<details>
<summary>계수 설정부터 BER 분석까지의 자동화 구조</summary>

![PowerShell에서 Vitis·XSCT·UART 수집과 ILA CSV·Python BER 분석을 연결한 구조](../../assets/ai_measurement_harness_ko.svg)

</details>

## 관련 논문

[학위논문 · DS-SBM 설계와 RFSoC 검증](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top) · [후속 연구 · DP-SMM](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.md#page-top) · [전체 논문](../../docs/publications.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="연구 목록으로 돌아가기"><img src="../../assets/readme/nav-back-research.svg" alt="연구 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
