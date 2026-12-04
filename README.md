<a id="page-top"></a>

# <a href="README.en.md#page-top"><img align="right" src="assets/readme/nav-en.svg" width="86" alt="English"></a>[윤주형](docs/profile.md#page-top)

**High-Speed Interface·DSP Transceiver 연구**<br>
광운대학교 전자통신공학 석사과정 · 2027.02&nbsp;졸&#8288;업&nbsp;예&#8288;정

[JEDEC LPDDR](projects/high-speed-interface-research/docs/lpddr.md#page-top)·[USB4 Gen4](projects/high-speed-interface-research/docs/usb4-pam3.md#page-top) 규격에 맞춘 고속 인터페이스와 초고속 통신용 [DSP 기반 송수신기](projects/README.md#dsp-transceiver-research)를 연구합니다.

[연구 이력](docs/profile.md#page-top) · [논문 6편](docs/publications.md#page-top) · [측정·검증](#측정검증) · [용어 안내](docs/glossary.md#page-top)

## 대표 성과

<p align="center">
<a href="projects/zcu208-pam4-dsp-portfolio/README.md#page-top"><img width="410" src="assets/readme/card-pam4.svg" alt="PAM4 DSP · 8 Gb/s · RFSoC 보드 검증 · DS-SBM 검출기 RTL 설계 및 RFSoC 통합 · RS-ACS 대비 검출기 LUT 35.7% 감소"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top"><img width="410" src="assets/readme/card-lpddr.svg" alt="LPDDR TX · 15.6 Gb/s · 회로 시뮬레이션 · 저전압 TX 설계 및 Post-Layout 검증 · FFE 적용 후 Eye 폭 37 → 45.4 ps"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.md#page-top"><img width="410" src="assets/readme/card-combo.svg" alt="LPDDR Combo · 14 Gb/s/pin · 28 nm 칩 측정 · TX 9개 블록 설계 및 칩 측정 참여 · DQ 4개 활성 시 TX Eye 0.41 UI · 65.3 mV"></a>
<a href="projects/high-speed-interface-research/docs/usb4-pam3.md#page-top"><img width="410" src="assets/readme/card-usb.svg" alt="USB PAM-3 · 32 Gb/s · 28 nm 칩 측정 · TX RTL·RX CTLE 모델링 및 칩 측정 참여 · FFE 적용 후 Eye 높이 21.16 / 19.80 mV"></a>
</p>

[DSP 기반 송수신기](#user-content-dsp-research) · [LPDDR·USB 인터페이스](#user-content-interface-research) · [AI·측정 자동화](docs/ai-assisted-dsp-workflow.md#page-top)

<details>
<summary><h2 id="dsp-기반-송수신기-연구">DSP 기반 송수신기 연구</h2></summary>

<a id="dsp-research"></a>

### [IEEE A-SSCC 2026 | DS-SBM 기반 PAM4 송수신 DSP](projects/zcu208-pam4-dsp-portfolio/README.md#page-top)

<a id="asscc-top-architecture"></a>

#### Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" title="A-SSCC PAM4 송수신기 전체 구조 확대 보기"><img src="projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_system_architecture.svg" alt="A-SSCC 논문의 PS 제어·PL TX/RX 데이터 경로·DAC–ISI 보드–ADC 연결 구조" width="715"></a>

PS 제어와 PL의 TX/RX 데이터 경로, DAC → ISI 보드 → ADC 연결을 보여줍니다. [설계 구조](projects/zcu208-pam4-dsp-portfolio/docs/architecture.md#asscc-top-architecture)

#### 보드 측정 구성

<p>
<a href="projects/zcu208-pam4-dsp-portfolio/README.md#asscc-result"><img src="projects/zcu208-pam4-dsp-portfolio/assets/mlsd_paper_isi_measurement_setup.png" alt="ZCU208·XM655·ISI 보드를 연결한 PAM4 물리채널 검증 환경" width="715"></a>
</p>

<blockquote>
<strong>PAM4 8&nbsp;Gb/s 물리채널 검증 · <a href="projects/zcu208-pam4-dsp-portfolio/docs/validation.md#detector-resources">검출기 LUT 35.7% 감소</a></strong><br>
LUT 감소율: RS-ACS 대비, 검출기 단독 집계.<br>
<strong>담당:</strong> TX·RX 필터와 DS-SBM 검출기 RTL 설계, RFSoC 통합·제어·보드 검증.<br>
IEEE A-SSCC 2026 · <strong>제1저자 · 채택</strong>
</blockquote>

[측정·구현 결과](projects/zcu208-pam4-dsp-portfolio/README.md#asscc-result) · [설계 구조](projects/zcu208-pam4-dsp-portfolio/docs/architecture.md#page-top) · [Vitis 구동](projects/zcu208-pam4-dsp-portfolio/docs/vitis-bringup.md#page-top) · [논문](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

<details>
<summary>측정 조건·BER 보기</summary>

4&nbsp;GS/s, 2&nbsp;GHz에서 추정 전체 경로 손실 약 41&nbsp;dB. 선정 PR 응답 조건의 BER은 **PRBS7 < 10⁻⁷**, **PRBS15 < 2×10⁻⁶**입니다. 검출기 FF는 RS-ACS 대비 **22.5% 감소**했습니다. [측정·자원 결과](projects/zcu208-pam4-dsp-portfolio/docs/validation.md#page-top)

</details>

<a id="학위논문-연구--ds-sbmdp-smm-비교-진행-중"></a>
<a id="journal-준비--dp-smm-설계검증-진행-중"></a>

[학위논문](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top)에서는 DS-SBM 구조와 RFSoC 검증 결과를 다룹니다. [Journal의 DP-SMM](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.md#page-top)은 행렬 원소에 두 경로를 보존하도록 확장한 <strong>후속 연구 (진행 중)</strong>입니다.

<a id="ai-활용-범위"></a>

최근 설계 트렌드에 맞춰 [AI와 MATLAB MCP](docs/ai-assisted-dsp-workflow.md#page-top)를 RTL·테스트벤치 작성과 반복 측정 자동화에 활용했습니다. [MLSD 동작 예제](docs/concepts/mlsd.md#page-top)

</details>

<details>
<summary><h2 id="lpddrusb-인터페이스-연구">LPDDR·USB 인터페이스 연구</h2></summary>

<a id="lpddrusb-연구"></a>
<a id="interface-research"></a>

<p>
<a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top" title="LPDDR 15.6 Gb/s TX 회로 설계·검증"><img src="assets/readme/nav-lpddr-15p6.svg" alt="LPDDR 15.6 Gb/s TX 회로 설계·검증" width="147" height="30"></a>
<a href="projects/high-speed-interface-research/docs/lpddr-combo.md#page-top" title="LPDDR Combo PHY 구조·TX 설계·모델링·칩 검증"><img src="assets/readme/nav-lpddr-combo.svg" alt="LPDDR Combo PHY 구조·TX 설계·모델링·칩 검증" width="132" height="30"></a>
<a href="projects/high-speed-interface-research/docs/usb-tx-modeling.md#page-top" title="USB TX 모델링·RTL 검증"><img src="assets/readme/nav-usb-tx.svg" alt="USB TX 모델링·RTL 검증" width="90" height="30"></a>
<a href="projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.md#page-top" title="USB RX CTLE 모델링"><img src="assets/readme/nav-usb-rx.svg" alt="USB RX CTLE 모델링" width="90" height="30"></a>
<a href="projects/high-speed-interface-research/docs/pam3-differential-measurement.md#page-top" title="USB TX 칩 측정·차동 PAM-3·FFE 검증"><img src="assets/readme/nav-usb-tx-measurement.svg" alt="USB TX 칩 측정·차동 PAM-3·FFE 검증" width="142" height="30"></a>
</p>

### [LPDDR 15.6&nbsp;Gb/s | 저전압 TX 설계](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top)

#### TX top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" title="LPDDR 15.6 Gb/s TX 구조 확대 보기"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_architecture.jpg" alt="LPDDR 15.6 Gb/s TX의 PRBS·직렬화·main/FFE 드라이버·클록·ZQ 구조" width="715"></a>

64-bit PRBS를 직렬화하고 main·1-UI 지연 경로를 드라이버에 연결한 TX 구조입니다. [구조·검증](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#lpddr-tx-top-architecture)

<table width="715">
<thead><tr><th align="center">FFE OFF</th><th align="center">FFE ON</th></tr></thead>
<tbody><tr>
<td align="center"><a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#2-ffe-적용-전후의-eye로-보상-효과-확인"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_eye_ffe_off.png" alt="15.6 Gb/s 저전압 TX의 FFE 적용 전 회로 시뮬레이션 Eye: 폭 37 ps, 높이 56.5 mV" width="330"></a></td>
<td align="center"><a href="projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#2-ffe-적용-전후의-eye로-보상-효과-확인"><img src="projects/high-speed-interface-research/assets/lpddr_tx_circuit_eye_ffe_on.png" alt="15.6 Gb/s 저전압 TX의 FFE 적용 후 회로 시뮬레이션 Eye: 폭 45.4 ps, 높이 75.1 mV" width="330"></a></td>
</tr></tbody>
</table>

<blockquote>
<strong>15.6&nbsp;Gb/s · Eye 폭 37 → 45.4&nbsp;ps · 높이 56.5 → 75.1&nbsp;mV</strong><br>
<strong>담당:</strong> 28&nbsp;nm TX 회로 설계와 Schematic·Post-Layout 검증.<br>
회로 시뮬레이션 · 채널 손실 8.7&nbsp;dB · ICEIC 2025 <strong>공동 제1저자</strong>
</blockquote>

[회로 구조·검증 결과](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top) · [FFE 적용 전후 비교](projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#2-ffe-적용-전후의-eye로-보상-효과-확인) · [논문](https://doi.org/10.1109/ICEIC64972.2025.10879746)

---

### [LPDDR Combo | TX 설계·모델링과 28&nbsp;nm 칩 평가](projects/high-speed-interface-research/docs/lpddr-combo.md#page-top)

#### Top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="LPDDR Combo PHY 전체 구조 확대 보기"><img src="projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" alt="담당한 DQ·CA·CK·WCK·DQS TX 9개 블록을 주황색으로 강조한 LPDDR Combo PHY 전체 구조" width="715"></a>

LPDDR4X·5/5X의 클록·위상 조정 자원을 공유하는 구조입니다. 주황색 테두리는 DQ0–DQ3·CA0/1·CK·WCK·(R)DQS의 **TX 9개 블록**입니다. TX 회로 설계·검증과 DQ TX Verilog 모델링을 담당했습니다. [구조 설명](projects/high-speed-interface-research/docs/lpddr-combo.md#combo-top-architecture)

<table width="715">
<thead><tr><th align="center" width="50%">TX Eye</th><th align="center" width="50%">RX Shmoo</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="projects/high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result"><img src="projects/high-speed-interface-research/assets/lpddr_combo_measured_tx_eye.svg?v=2" alt="14 Gb/s/pin·4-DQ 활성 조건의 LPDDR Combo TX Eye: 0.41 UI, 65.3 mV" width="330"></a></td>
<td align="center" valign="top"><a href="projects/high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result"><img src="projects/high-speed-interface-research/assets/lpddr_combo_measured_rx_shmoo.svg?v=2" alt="14 Gb/s/pin·4-DQ 활성 조건의 LPDDR Combo RX Shmoo: 0.25 UI, 25 mV" width="330"></a></td>
</tr></tbody>
</table>

<blockquote>
<strong>14&nbsp;Gb/s/pin · 4-DQ 활성 · TX Eye 0.41&nbsp;UI / 65.3&nbsp;mV</strong><br>
<strong>담당:</strong> TX 회로·DQ TX Verilog 모델, 측정용 PCB 설계·HFSS 분석. 칩 측정 참여.<br>
28&nbsp;nm 칩 측정 · IEEE A-SSCC 2026 <strong>공&#8288;동&#8288;저&#8288;자 · 채택</strong>
</blockquote>

[TX 모델·측정 결과](projects/high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result) · [PCB·HFSS](projects/high-speed-interface-research/docs/lpddr-combo-si-pi.md#page-top) · [논문](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

---

<a id="usb-research"></a>

### [USB&nbsp;PAM&#8209;3 | TX·RX 모델링과 TX 칩 평가](projects/high-speed-interface-research/docs/usb4-pam3.md#page-top)

#### TX top architecture

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" title="USB PAM-3 TX 전체 구조 확대 보기"><img src="projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" alt="11B7S 인코더·스크램블러·직렬화·4-tap FFE 드라이버를 포함한 USB PAM-3 TX 전체 구조" width="715"></a>

주황색의 11B7S 인코더·스크램블러가 담당한 TX RTL입니다. 직렬화·4-tap FFE 드라이버와 연결됩니다. [구조·담당 범위](projects/high-speed-interface-research/docs/usb4-pam3.md#usb-tx-top-architecture)

<p>
<a href="projects/high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result"><img src="projects/high-speed-interface-research/assets/pam3_measured_ffe_eye.png" alt="같은 CH#3의 FFE off/on 실측 PAM-3 Eye 비교" width="715"></a>
</p>

<blockquote>
<strong>32&nbsp;Gb/s · FFE 적용 후 Eye 높이 상단 21.16&nbsp;mV / 하단 19.80&nbsp;mV</strong><br>
<strong>담당:</strong> TX RTL·RX CTLE 모델링과 통합 검증, TX 칩의 차동 신호 측정 참여.<br>
IEEE TVLSI 2026 <strong>공동 제1저자</strong>
</blockquote>

[측정 결과·FFE 설정](projects/high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result) · [TX 모델](projects/high-speed-interface-research/docs/usb-tx-modeling.md#page-top) · [RX CTLE](projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.md#page-top) · [논문](https://doi.org/10.1109/TVLSI.2026.3701343)

<details>
<summary>측정 조건 보기</summary>

CH#3 손실 17.3&nbsp;dB @ 10.24&nbsp;GHz · PRBS15 · scrambler on. 같은 채널에서 FFE off/on의 상·하단 Eye를 비교했습니다. [측정 구성·조건별 비교](projects/high-speed-interface-research/docs/pam3-differential-measurement.md#page-top)

</details>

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
| [LPDDR Combo](projects/high-speed-interface-research/docs/verification-figures.md#page-top) | TX Eye와 RX Shmoo로 확인한 전압·타이밍 마진 |
| [USB PAM&#8209;3](projects/high-speed-interface-research/docs/pam3-differential-measurement.md#page-top) | 같은 채널에서 FFE 적용 전후의 상·하단 Eye 비교 |
| [계측 자동화](projects/high-speed-interface-research/docs/measurement-equipment.md#page-top) | 전원·BERT·I²C를 연동한 전압·타이밍 스윕과 경계 탐색 |

## 연구 성과 논문

**제1저자 1편 · 공동 제1저자 4편 · 공동저자 1편** · [전체 논문 목록](docs/publications.md#page-top)

<details>
<summary>논문 6편과 저자 역할 보기</summary>

### DSP 기반 송수신기

- **IEEE A-SSCC 2026 · 제1저자 · 채택:** [DS-SBM 기반 RFSoC PAM4 송수신기](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351)

### LPDDR 인터페이스

- **IEEE A-SSCC 2026 · 공동저자 · 채택:** [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)
- **ICEIC 2025 · 공동 제1저자:** [15.6-Gb/s 저전압 NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746)

### USB 인터페이스

- **IEEE TVLSI 2026 · 공동 제1저자:** [150-preset 4-tap FFE를 적용한 PAM&#8209;3 TX](https://doi.org/10.1109/TVLSI.2026.3701343)
- **SMACD 2025 · 공동 제1저자:** [USB4 Gen4 PAM&#8209;3 TX 모델](https://doi.org/10.1109/SMACD65553.2025.11092283)
- **SMACD 2025 · 공동 제1저자:** [PAM&#8209;3 RX 모델](https://doi.org/10.1109/SMACD65553.2025.11092233)

</details>

---

[연구 이력](docs/profile.md#page-top) · [용어 안내](docs/glossary.md#page-top) · [문서 지도](docs/repository-map.md#page-top) · [검증 상태](docs/validation-status.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
