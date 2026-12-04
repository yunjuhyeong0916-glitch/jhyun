<a id="page-top"></a>

<p align="right"><a href="vitis-bringup.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# Vitis 기반 ZCU208 구동·PS 제어

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[DSP 설계 구조](architecture.md#page-top) · [FPGA 자원·타이밍 결과](validation.md#fpga-자원타이밍) · [RFSoC 보드 측정·BER](validation.md#isi-보드를-통한-rfsoc-측정)

ZCU208의 Cortex-A53에서 실행하는 Standalone 앱으로 송수신 DSP를 제어했습니다. Vitis에서 JTAG으로 앱을 실행한 뒤 RX 계수를 바꿔 가며 수신 샘플을 수집했습니다.

## PS 제어와 PL 데이터 경로

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/vitis_ps_pl_control.svg" title="PS 제어와 PL 데이터 경로 확대 보기"><img src="../assets/vitis_ps_pl_control.svg" alt="PS 제어와 PL 데이터 경로" width="1000"></a>

PS가 GPIO·BRAM으로 모드와 계수를 설정하고, PL이 병렬 송수신 연산을 수행합니다. 수신 디버그 데이터는 별도 캡처 BRAM을 통해 PS로 전달합니다.

Vivado의 `design_1_wrapper.xsa`를 Vitis 2022.2 플랫폼으로 가져와 하드웨어 주소와 BSP를 연결했습니다. `DSP_based_TRX` 앱은 `psu_cortexa53_0`의 64-bit Standalone 환경에서 실행하도록 구성했습니다. RFDC·클록 제어에는 AMD/Xilinx 드라이버를 사용했습니다. [AMD의 XSA·Standalone 플랫폼 구성 안내](https://xilinx.github.io/Embedded-Design-Tutorials/docs/2022.2/build/html/docs/Introduction/ZynqMPSoC-EDT/4-build-sw-for-ps-subsystems.html)

## JTAG 로드 순서

XSCT 스크립트에 **시스템 리셋 → PL bitstream 다운로드 → A53 FSBL 실행 → 앱 ELF 다운로드·실행** 순서를 구성했습니다. FSBL은 `XFsbl_Exit`까지 실행한 뒤 앱으로 전환합니다.

PL 회로와 A53 앱을 함께 준비해, 앱의 AXI 접근이 실제 GPIO·BRAM·RFDC 하드웨어와 연결되도록 했습니다.

## 클록·RFDC 초기화

앱은 GPIO·RX 계수 BRAM의 기본 상태를 먼저 준비한 뒤 CLK104와 RFDC를 초기화합니다.

| 단계 | 설정과 확인 내용 |
|---|---|
| DSP | GPIO로 모드와 필터를 선택하고 RX 계수 BRAM과 판정 임계값을 설정합니다. |
| CLK104 | `XRFClk_Init` 호출 후 클록을 리셋하고 LMK·LMX를 설정해 ADC·DAC 기준 클록을 준비합니다. |
| RFDC | `metal_init`과 `XRFdc_CfgInitialize`로 드라이버를 초기화하고 ADC·DAC 타일을 기동합니다. |
| UART | 단계별 반환값과 타일 상태를 기록해 초기화가 멈춘 지점을 확인합니다. |

## 계수 적용과 캡처 수집

RX 계수는 PS에서 AXI BRAM Controller를 통해 쓰고, 메모리 값을 다시 읽어 비교합니다. 쓰기가 끝나면 **commit sequence**를 갱신합니다. PL 계수 로더는 shadow bank에 읽어 둔 값을 적용 가능 시점에 active bank로 전환하도록 구성해, 설정 중간값이 DSP 연산에 들어가지 않도록 했습니다.

수신 디버그 데이터는 캡처 완료 상태를 확인한 뒤 BRAM에서 읽어 UART CSV로 출력합니다. 저장한 샘플로 내부 신호를 분석했습니다. BER은 PL PRBS 검사기의 lock 상태를 확인한 뒤 ILA에서 검사 비트 수와 오류 수를 내보내 Python으로 계산했습니다. [ADC 캡처·시스템 측정 결과](validation.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="A-SSCC 프로젝트로 돌아가기"><img src="../../../assets/readme/nav-back-asscc.svg" alt="A-SSCC 프로젝트로 돌아가기" width="156" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
