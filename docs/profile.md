<a id="page-top"></a>

# <a href="profile.en.md#page-top"><img align="right" src="../assets/readme/nav-en.svg" width="86" alt="English"></a>윤주형 <sub>연구 이력</sub>

**광운대학교 전자통신공학과** · 석사과정<br>
[wngud1074@kw.ac.kr](mailto:wngud1074@kw.ac.kr) · [홈](https://github.com/yunjuhyeong0916-glitch/jhyun#page-top) · [용어 안내](glossary.md#page-top)

[JEDEC LPDDR](concepts/interfaces.md#term-lpddr) 송신 회로를 설계하고 [USB4 Gen4](concepts/interfaces.md#term-usb4) 송수신 모델을 검증했습니다. 초고속 통신용 [DSP](concepts/hardware-workflow.md#term-dsp) 송수신기에서는 검출기 설계와 FPGA 보드 검증을 맡았습니다.

[학력](#학력) · [수상](#수상-내역) · [참여 연구과제](#참여-프로젝트) · [논문 6편](#주요-논문)

## 학력

**광운대학교 전자통신공학과** · 석사과정 · **평점&nbsp;4.35/4.50**<br>
2024.09 입학 · 2026.08 수료 · 2027.02&nbsp;졸&#8288;업&nbsp;예&#8288;정

**광운대학교 전자융합공학과** · 학사 · **평점&nbsp;3.60/4.50**<br>
2022.03 편입 · 2024.08 졸업

**백석대학교 ICT학부** · 정보보호학전공<br>
2017.03 입학 · 이후 광운대학교 편입

## 수상 내역

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/assets/profile/award-2024-circuit-design-bronze.png" title="상장 확대 보기"><img align="right" src="../assets/profile/award-2024-circuit-design-bronze.png" alt="2024 한국 대학생 반도체 회로설계 경진대회 동상 상장" width="18%"></a>

**2024 한국 대학생 반도체 회로설계 경진대회 동상** · 팀 수상<br>
사단법인 반도체공학회 · 2024.12.11

팀에서 설계한 28&nbsp;nm CMOS 저전압·저전력 NRZ 송수신기 중 **[송신부(TX)](concepts/interfaces.md#term-phy) 회로 설계와 검증**을 맡았습니다.

[TX 설계·검증 결과](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top) · [상장 확대 보기](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/assets/profile/award-2024-circuit-design-bronze.png)<br clear="all">

<a id="참여-프로젝트"></a>

## 참여 연구과제

### DSP 기반 송수신기 연구

**200+Gbps급 차세대 초고속 인터페이스 반도체 설계 기술**<br>
참여기간 · 2026.04.01–2026.12.31 · 학생연구원 · 진행 중<br>
<sub>연구비 주관 · 성균관대학교 산학협력단</sub>

**담당 연구 · [8&nbsp;Gb/s PAM4 송수신기 설계와 FPGA 검증](../projects/zcu208-pam4-dsp-portfolio/README.md#page-top)**<br>
[PAM4](concepts/pam-signaling.md#term-pam4) 송수신 필터와 [MLSD](concepts/mlsd.md#page-top) 검출기를 [RTL](concepts/hardware-workflow.md#term-rtl)로 설계하고, [RFSoC](concepts/hardware-workflow.md#term-fpga-rfsoc) 보드에 통합해 실제 채널에서 오류율을 측정했습니다. RTL·테스트벤치 작성과 반복 측정 자동화에 [AI와 MATLAB MCP](ai-assisted-dsp-workflow.md#page-top)를 활용했습니다.

---

### LPDDR 인터페이스 연구

**Memory Interface Architecture 탐구 및 검증**<br>
참여기간 · 2025.01.01–2026.12.31 · 진행 중

**담당 연구 · [LPDDR Combo PHY 송신 회로 설계](../projects/high-speed-interface-research/docs/lpddr-combo.md#page-top)**<br>
TX 9개 블록을 설계·검증하고 이 중 DQ TX의 동작을 Verilog로 모델링했습니다. 칩 측정용 PCB를 설계하고 HFSS로 신호 전달 특성을 분석한 뒤, 14&nbsp;Gb/s/pin에서 TX Eye와 RX Shmoo 측정에 참여했습니다.

**차세대 LPDDR 5/6급 메모리 인터페이스 IP 기술 개발**<br>
참여기간 · 2023.09.04–2024.08.30 · 학부 인턴<br>
<sub>발주처 · 한국산업기술평가관리원</sub>

**담당 연구 · [15.6&nbsp;Gb/s 저전압 송신 회로 설계](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top)**<br>
레이아웃 전후에 회로를 시뮬레이션하고, 같은 채널에서 FFE 적용 전후의 Eye 폭과 높이를 비교했습니다.

---

### USB 인터페이스 연구

**Near-display processing (NDP) 기반의 테라급 라이트 필드 디스플레이 시스템 개발**<br>
참여기간 · 2024.04.01–2026.12.31 · 학생연구원 · 진행 중<br>
<sub>연구비 지원 · 한국연구재단 &nbsp; / &nbsp; 연구비 주관 · 한양대학교</sub>

**담당 연구 · [USB4 Gen4 PAM&#8209;3 송수신 모델 검증](../projects/high-speed-interface-research/docs/usb4-pam3.md#page-top)**<br>
TX의 11B7S 인코더와 스크램블러 RTL을 설계하고 RX CTLE를 모델링해 송수신 경로를 통합 검증했습니다. 32&nbsp;Gb/s TX 칩의 차동 PAM&#8209;3 신호 측정에도 참여했습니다.

## 주요 논문

**제1저자 1편 · 공동 제1저자 4편 · 공동저자 1편** &nbsp; [전체 논문 목록](publications.md#page-top)

**DSP 기반 송수신기**

- [DS-SBM 기반 RFSoC PAM4 송수신기](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1351) · IEEE A-SSCC 2026 · **제1저자** · 구두 발표 채택

**LPDDR 인터페이스**

- [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · IEEE A-SSCC 2026 · 공동저자 · 구두 발표 채택
- [15.6 Gb/s 저전압 NRZ TX](https://doi.org/10.1109/ICEIC64972.2025.10879746) · ICEIC 2025 · 공동 제1저자

**USB 인터페이스**

- [150-preset 4-tap FFE를 적용한 PAM&#8209;3 TX](https://doi.org/10.1109/TVLSI.2026.3701343) · IEEE TVLSI 2026 · 공동 제1저자
- [USB4 Gen4 PAM&#8209;3 TX 모델](https://doi.org/10.1109/SMACD65553.2025.11092283) · SMACD 2025 · 공동 제1저자
- [PAM&#8209;3 RX 모델](https://doi.org/10.1109/SMACD65553.2025.11092233) · SMACD 2025 · 공동 제1저자

## 진행 중인 논문·특허

- [석사 학위논문 · DS-SBM 설계와 RFSoC 검증](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/pam4-mlsd-thesis/README.md#page-top) · 원고 마무리 중
- [학술지 논문 · DP-SMM 설계와 검증](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.md#page-top) · 준비 중
- [DP-SMM 특허](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/docs/publications.md#page-top) · 출원 준비 중

---

[← 포트폴리오](https://github.com/yunjuhyeong0916-glitch/jhyun#page-top) · [맨 위로 ↑](#page-top)
