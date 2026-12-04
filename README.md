<a id="page-top"></a>

# <a href="README.en.md#page-top"><img align="right" src="assets/readme/nav-en.svg" width="86" alt="English"></a>[윤주형](docs/profile.md#page-top)

**High-Speed Interface · DSP&nbsp;Transceiver&nbsp;연&#8288;구**<br>
광운대학교 전자통신공학 석사과정 · 2027.02&nbsp;졸&#8288;업&nbsp;예&#8288;정

[JEDEC LPDDR](projects/high-speed-interface-research/docs/lpddr.md#page-top)·[USB4 Gen4](projects/high-speed-interface-research/docs/usb4-pam3.md#page-top) 인터페이스와 초고속 [DSP&nbsp;송&#8288;수&#8288;신&#8288;기](projects/zcu208-pam4-dsp-portfolio/README.md#page-top)를 연구합니다.

저전압 송신 회로와 PAM4 송수신기 RTL을 설계했습니다. FPGA에서 8&nbsp;Gb/s 링크를 검증하고, 직접 설계한 PCB로 LPDDR Combo 칩 측정에 참여했습니다.

[연구 이력](docs/profile.md#page-top) · [논문 6편](docs/publications.md#page-top) · [측정·검증](#측정검증) · [용어집](docs/glossary.md#page-top)

## 대표 성과

<p align="center">
<a href="projects/zcu208-pam4-dsp-portfolio/README.md#page-top"><img width="370" src="assets/readme/card-pam4.svg" alt="PAM4 DSP · 8 Gb/s · FPGA 보드 검증 · 수신 검출기 RTL 설계·FPGA 통합 · 검출기 논리 블록(LUT) 35.7% 절감 · RS-ACS 대비 검출기 단독 비교 · IEEE A-SSCC 2026 · 제1저자"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top"><img width="370" src="assets/readme/card-lpddr.svg" alt="LPDDR TX · 15.6 Gb/s · 회로 시뮬레이션 · 저전압 송신 회로 설계·검증 · 신호 보상으로 Eye 폭 22.7% 증가 · FFE 적용 전후 37 ps에서 45.4 ps로 증가 · ICEIC 2025 · 공동 제1저자"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.md#page-top"><img width="370" src="assets/readme/card-combo.svg" alt="LPDDR Combo PHY · 14 Gb/s/pin · 28 nm 칩 측정 · 송신 블록 9개 설계·칩 측정 참여 · 4개 데이터 라인 동시 동작 검증 · DQ 4개 활성 시 TX Eye 0.41 UI, 65.3 mV · IEEE A-SSCC 2026 · 공동저자"></a>
<a href="projects/high-speed-interface-research/docs/usb4-pam3.md#page-top"><img width="370" src="assets/readme/card-usb.svg" alt="USB PAM-3 · 32 Gb/s · 28 nm 칩 측정 · TX 논리 설계·RX 모델링·칩 측정 참여 · 17.3 dB 손실에서 상·하단 Eye 확보 · CH3, PRBS15, FFE 적용 후 Eye 높이 21.16 / 19.80 mV · IEEE TVLSI 2026 · 공동 제1저자"></a>
</p>

<details>
<summary><h2 id="dsp-기반-송수신기-연구">DSP 기반 송수신기 연구</h2></summary>

<a id="dsp-research"></a>
<a id="asscc-top-architecture"></a>

[FPGA 구조](projects/zcu208-pam4-dsp-portfolio/docs/architecture.md#asscc-top-architecture) · [보드 측정과 오류율](projects/zcu208-pam4-dsp-portfolio/docs/validation.md#isi-보드를-통한-rfsoc-측정) · [검출기 자원 비교](projects/zcu208-pam4-dsp-portfolio/docs/validation.md#detector-resources) · [MLSD 동작 예제](docs/concepts/mlsd.md#page-top)

기존 검출기(RS-ACS)와 비교해 DS-SBM은 FPGA 논리 블록(LUT) 수를 **25만 8천 개에서 16만 6천 개로** 줄였습니다. 두 수치 모두 검출기에 사용된 자원만 집계했습니다.

<a id="학위논문-연구--ds-sbmdp-smm-비교-진행-중"></a>
<a id="journal-준비--dp-smm-설계검증-진행-중"></a>

[석사 학위논문](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top)은 DS-SBM의 설계와 보드 검증을 다룹니다. [후속 연구 DP-SMM](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.md#page-top)에서는 행렬 원소마다 두 경로를 보존하는 구조를 연구하고 있습니다.

<a id="ai-활용-범위"></a>

최근 설계 트렌드에 맞춰 [AI와 MATLAB MCP](docs/ai-assisted-dsp-workflow.md#page-top)를 RTL·테스트벤치 작성과 반복 측정 자동화에 활용했습니다.

</details>

<details>
<summary><h2 id="lpddrusb-인터페이스-연구">LPDDR·USB 인터페이스 연구</h2></summary>

<a id="lpddrusb-연구"></a>
<a id="interface-research"></a>

**[LPDDR](projects/high-speed-interface-research/docs/lpddr.md#page-top)**

- [저전압 TX](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#lpddr-tx-top-architecture) · 15.6 Gb/s 회로 시뮬레이션에서 [신호 보상 전후의 Eye 폭](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#2-ffe-적용-전후의-eye로-보상-효과-확인)이 37 ps에서 45.4 ps로 늘었습니다.
- [Combo PHY](projects/high-speed-interface-research/docs/lpddr-combo.md#combo-top-architecture) · 송신 블록 9개를 설계·검증하고 [DQ TX를 Verilog로 모델링](projects/high-speed-interface-research/docs/lpddr-combo.md#tx-modeling)했습니다. [PCB 설계와 SI·PI 분석](projects/high-speed-interface-research/docs/lpddr-combo-si-pi.md#page-top)

<a id="usb-research"></a>

**[USB4 Gen4 PAM&#8209;3](projects/high-speed-interface-research/docs/usb4-pam3.md#usb-tx-top-architecture)**

[11B7S 인코더·스크램블러 RTL](projects/high-speed-interface-research/docs/usb-tx-modeling.md#page-top)을 설계하고 [수신 신호 보상 회로(CTLE)](projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.md#page-top)를 모델링했습니다. [TX 칩 측정](projects/high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result)에 참여해 같은 채널에서 보상 전후의 Eye를 비교했습니다.

</details>

## 측정·검증

<a id="fpga-측정검증"></a>

**FPGA 구현과 보드 검증**

| 항목 | 확인한 내용 |
|---|---|
| [Vivado 구현](projects/zcu208-pam4-dsp-portfolio/docs/validation.md#fpga-자원타이밍) | 검출기의 LUT·FF 사용량과 FPGA 전체 설계의 타이밍 여유 |
| [Vitis 구동](projects/zcu208-pam4-dsp-portfolio/docs/vitis-bringup.md#page-top) | JTAG 실행, 클록·RFDC 초기화, RX 계수 적용 |
| [RFSoC 측정](projects/zcu208-pam4-dsp-portfolio/docs/validation.md#isi-보드를-통한-rfsoc-측정) | DAC → ISI 보드 → ADC 경로에서 PRBS 검사기로 BER 평가 |
| [측정 자동화](docs/ai-assisted-dsp-workflow.md#zcu208-측정-harness) | 조건별 앱 빌드·실행, UART 기록과 ILA 집계값 분석 |

<a id="pcbhfss-기반-28-nm-실리콘-칩-검증"></a>
<a id="28-nm-칩-측정pcbhfss-분석"></a>

**28 nm 칩 측정과 PCB·HFSS 분석**

| 항목 | 확인한 내용 |
|---|---|
| [PCB·HFSS](projects/high-speed-interface-research/docs/pcb-hfss-verification.md#page-top) | LPDDR 측정 보드의 전달 특성과 USB TX의 접지·전원 경로 |
| [LPDDR&nbsp;Combo](projects/high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result) | TX Eye와 RX Shmoo로 확인한 전압·타이밍 마진 |
| [USB&nbsp;PAM&#8209;3](projects/high-speed-interface-research/docs/pam3-differential-measurement.md#page-top) | 같은 채널에서 FFE 적용 전후의 상·하단 Eye 비교 |
| [계측 자동화](projects/high-speed-interface-research/docs/measurement-equipment.md#page-top) | 전원·BERT·I²C를 연동한 전압·타이밍 스윕과 경계 탐색 |

## 연구 성과 논문

**제1저자 1편 · 공동 제1저자 4편 · 공동저자 1편** · [전체 논문 목록](docs/publications.md#page-top)

<details>
<summary>논문 6편과 저자 역할 보기</summary>

### DSP 기반 송수신기

- **IEEE A-SSCC 2026 · 제1저자 · 구두 발표 채택:** [DS-SBM 기반 RFSoC PAM4 송수신기](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

### LPDDR 인터페이스

- **IEEE A-SSCC 2026 · 공동저자 · 구두 발표 채택:** [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
- **ICEIC 2025 · 공동 제1저자:** [15.6-Gb/s 저전압 NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746)

### USB 인터페이스

- **IEEE TVLSI 2026 · 공동 제1저자:** [150-preset 4-tap FFE를 적용한 PAM&#8209;3 TX](https://doi.org/10.1109/TVLSI.2026.3701343)
- **SMACD 2025 · 공동 제1저자:** [USB4 Gen4 PAM&#8209;3 TX 모델](https://doi.org/10.1109/SMACD65553.2025.11092283)
- **SMACD 2025 · 공동 제1저자:** [PAM&#8209;3 RX 모델](https://doi.org/10.1109/SMACD65553.2025.11092233)

</details>

---

[연구 이력](docs/profile.md#page-top) · [용어집](docs/glossary.md#page-top) · [문서 지도](docs/repository-map.md#page-top) · [검증 상태](docs/validation-status.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
