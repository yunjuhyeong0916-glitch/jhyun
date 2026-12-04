<a id="page-top"></a>

<p align="right"><a href="pcb-hfss-verification.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

<a id="pcbhfss-검증-보드-배선에서-실제-측정-경로까지"></a>

# PCB 설계·HFSS 분석

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[LPDDR](lpddr.md#page-top) · [Combo SI·PI 설계](lpddr-combo-si-pi.md#page-top) · [USB PAM-3](usb4-pam3.md#page-top) · [측정 장비](measurement-equipment.md#page-top) · [논문·담당 역할](evidence.md#page-top)

LPDDR 측정용 PCB의 회로·배치·배선을 설계하고 HFSS로 전달 특성을 분석했습니다. 제작 보드의 COB 실장·측정에 참여했으며, USB TX 보드에서는 GND via와 전원 공급 경로를 검토했습니다.

<a id="1-제작-보드와-설계-화면에서-같은-신호-경로-확인"></a>

## 1. PCB·COB 실장

고속 데이터·클록, 전원·제어 경로를 배치했습니다. 중앙 칩 실장부에서 외곽 커넥터까지의 배선과 COB 연결입니다.

| PCB 배치·배선 | 제작 보드 | COB·와이어 본딩 |
|---|---|---|
| <img src="../assets/pcb_hfss_lpddr_layout.png" alt="칩 실장부와 커넥터 및 전원 제어 연결이 배치된 PCB 설계 화면" width="260"> | <img src="../assets/pcb_hfss_lpddr_board_photo.png" alt="측정용 PCB의 실제 제작 사진" width="260"> | <img src="../assets/pcb_hfss_lpddr_wirebond_photo.png" alt="칩 패드와 PCB 사이의 와이어 본딩 확대 사진" width="260"> |

<a id="2-hfss에는-분석할-배선과-기준-조건을-함께-반영"></a>

## 2. HFSS 모델

칩 패드–커넥터 구간의 배선·접지·via를 HFSS 모델에 반영하고 포트·적층·재료 조건을 설정했습니다.

<details>
<summary>LPDDR 신호 경로의 HFSS 모델 보기</summary>

![칩 쪽 패드에서 커넥터 방향으로 이어지는 배선과 주변 접지 및 via를 포함한 HFSS 해석 모델](../assets/pcb_hfss_lpddr_model.jpg)

</details>

HFSS 해석 흐름은 PADS → ODB++ import → 적층·재료·두께 확인 → 포트·기준 접지 설정 → validation입니다. Validation에서 누락된 재료·두께·포트를 점검합니다.

| 항목 | 설정·검토 |
|---|---|
| 분석 구간 | 칩 패드–커넥터 배선 |
| 적층·재료 | 도체·유전체의 층·두께·재료 |
| 포트·기준 접지 | 신호·접지 위치와 포트 구성 |
| 모델·경계 | 보드·유전체 범위, 커넥터 접촉·연결 |

<a id="3-한-주파수의-손실과-대역-중간의-notch를-함께-검토"></a>

## 3. LPDDR S-parameter

칩 패드에서 커넥터까지 이어지는 여섯 경로를 HFSS로 해석했습니다. 6.4&nbsp;GHz에서 경로별 전달계수를 비교하고, 대역 내에서 신호가 급격히 약해지는 구간(notch)을 찾아 배치·배선을 수정했습니다.

| LPDDR · 6.4 GHz | 전달계수 |
|---|---:|
| 여섯 경로 중 최댓값 | −1.58 dB |
| 여섯 경로 중 최솟값 | −2.14 dB |
| **최대·최소 차이** | **0.56 dB** |

| 경로별 notch | 6.4 GHz 전달계수 |
|---|---|
| ![여러 전달 경로 중 일부에서 좁은 대역의 notch가 보이는 HFSS S-parameter 곡선](../assets/pcb_hfss_lpddr_sparams_notch.jpg) | ![6.4GHz에서 여섯 전달 경로의 값이 표시된 HFSS S-parameter 곡선](../assets/pcb_hfss_lpddr_sparams_6p4ghz.jpg) |

<a id="4-usb-보드에서는-신호-경로와-전원-공급-경로를-함께-검토"></a>

## 4. USB PCB·전달 특성

USB TX 보드에서는 GND via 배치와 VDDQ 공급 위치, VBIAS 연결, SMA 커넥터 주변 여유 공간을 검토했습니다. 아래는 CLK와 DATA 경로의 HFSS 전달계수입니다.

| USB · 12.8 GHz | 빨간색 곡선 | 파란색 곡선 |
|---|---:|---:|
| **CLK** | S(3,1)<br>−1.12 dB | S(4,2)<br>−1.11 dB |
| **DATA** | S(1,4)<br>−1.25 dB | S(2,3)<br>−1.26 dB |

<details>
<summary>USB TX 보드의 배치·배선 화면 보기</summary>

![고속 신호의 커넥터 방향 배선과 전원 영역을 함께 보여주는 USB TX PCB 배치 화면](../assets/pcb_hfss_usb_layout.png)

**USB TX 보드:** 179.5 × 108 mm, GND via·전원 공급 경로·SMA 공간 배치 검토.

</details>

| USB CLK 경로 | USB DATA 경로 |
|---|---|
| ![USB TX PCB의 CLK 전달 경로 S-parameter 곡선](../assets/pcb_hfss_usb_clock_sparams.png) | ![USB TX PCB의 DATA 전달 경로 S-parameter 곡선](../assets/pcb_hfss_usb_data_sparams.png) |

<a id="5-실제-장비-연결에서-회로보드계측의-역할-구분"></a>

## 5. 측정 연결

PPG·BERT의 입력·오류 검출 경로, 전원공급기와 오실로스코프를 TX 보드에 연결했습니다.

<details>
<summary>실제 측정 환경 사진 보기</summary>

![PPG와 BERT, 전원공급기, DCA-X 오실로스코프 및 TX 보드가 표시된 측정 환경](../assets/pcb_hfss_measurement_setup.jpg)

**측정 환경:** 사진에는 Anritsu MU183020·MU183040 PPG·BERT 모듈, RIGOL DP832·Keysight E3631A 전원공급기, Keysight DCA-X 86100D와 TX 보드의 배치가 표시되어 있습니다.

</details>

[장비·제어](measurement-equipment.md#page-top) · [LPDDR TX Eye·RX Shmoo·USB FFE Eye](verification-figures.md#page-top)

## 관련 논문

- [LPDDR4X/5/5X Combo PHY](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · IEEE A-SSCC 2026 · TX Eye와 RX 마진 측정
- [150-preset FFE를 적용한 PAM-3 TX](https://doi.org/10.1109/TVLSI.2026.3701343) · IEEE TVLSI 2026 · USB TX 칩 측정

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
