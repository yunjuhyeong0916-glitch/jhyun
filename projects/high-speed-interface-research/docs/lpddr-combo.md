<a id="page-top"></a>

<p align="right"><a href="lpddr-combo.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# LPDDR Combo PHY | TX 설계와 28 nm 칩 검증

<!-- page-navigation:top -->
<p>
  <a href="lpddr.md#page-top" title="LPDDR 연구로 돌아가기"><img src="../../../assets/readme/nav-back-lpddr.svg" alt="LPDDR 연구로 돌아가기" width="94" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

**14 Gb/s/pin · 4-DQ 활성** · [IEEE A-SSCC 2026 · 공동저자](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

[LPDDR4X와 LPDDR5/5X](../../../docs/concepts/interfaces.md#term-lpddr)는 데이터를 전송할 때 사용하는 클록이 다릅니다. Combo PHY는 모드에 따라 신호 경로를 바꿔 두 세대가 클록과 위상 조정 회로를 공유하도록 설계했습니다.

[칩 측정 결과](#lpddr-combo-result) · [DQ TX 모델](#tx-modeling) · [PCB와 SI·PI 설계](#si-pi-board-design)

<a id="combo-top-architecture"></a>
<a id="top-architecture"></a>

## PHY 구조와 담당 블록

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/lpddr_combo_top_architecture_tx_scope.png" title="LPDDR Combo PHY 전체 구조 확대 보기"><img src="../assets/lpddr_combo_top_architecture_tx_scope.png" alt="담당한 DQ·CA·CK·WCK·DQS TX 9개 블록을 주황색으로 강조한 LPDDR Combo PHY 전체 구조" width="715"></a>

제가 설계·검증한 **TX 9개 블록**은 주황색 테두리로 표시했습니다. DQ0–DQ3, CA0/1, CK, WCK, (R)DQS의 송신 경로입니다. 이 중 DQ TX는 Verilog 동작 모델도 작성했습니다.

빨간색은 LPDDR4X, 보라색은 LPDDR5/5X, 하늘색은 공통 클록 경로입니다. LPDDR4X의 DQS와 LPDDR5/5X의 WCK는 위상 조정 회로를 공유합니다. Phase interpolator와 delay line으로 DQ와 strobe의 상대 타이밍을 조정합니다. [논문 Fig. 2](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

<a id="lpddr-combo-result"></a>
<a id="제작-보드에서-확인한-28-nm-combo-phy의-동작"></a>
<a id="tx-eyerx-shmoo"></a>

## 28 nm 칩 측정 결과

측정용 PCB를 설계하고 TX Eye와 RX Shmoo 측정에 참여했습니다. **14 Gb/s/pin에서 DQ 4개를 동시에 구동**해 TX 출력을 관측하고, TX와 RX를 연결해 수신 마진을 확인했습니다.

<table width="715">
<thead><tr><th align="center" width="50%">TX Eye</th><th align="center" width="50%">RX Shmoo</th></tr></thead>
<tbody><tr>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_tx_eye.svg?v=2" alt="Combo TX Eye 측정값, 0.41 UI, 65.3 mV" width="330"></a></td>
<td align="center" valign="top"><a href="../assets/lpddr_combo_measured_eye_shmoo.png"><img src="../assets/lpddr_combo_measured_rx_shmoo.svg?v=2" alt="Combo RX Shmoo 측정값, 0.25 UI, 25 mV" width="330"></a></td>
</tr></tbody>
</table>

| 측정 항목 | 시간 | 전압 |
|---|---:|---:|
| TX Eye opening | **0.41 UI** | **65.3 mV** |
| RX 마진 (TX–RX 연결) | **0.25 UI** | **25 mV** |

[논문 Fig. 5](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141) · [Eye와 Shmoo 읽는 법](../../../docs/concepts/measurements.md#page-top) · [측정 장비·자동화](measurement-equipment.md#page-top)

## 세대에 따라 달라지는 클록·데이터 경로

| 신호 관계 | LPDDR4X | LPDDR5/5X |
|---|---|---|
| Write 데이터 strobe | DQS | WCK |
| Read 데이터 strobe | DQS | RDQS |
| CA와 CK의 관계 | SDR CA | DDR CA |
| Write leveling 대상 | DQS와 CK | WCK와 CK |
| WCK:CK 주파수 비 | 해당 없음 | 2:1 또는 4:1 |

<details>
<summary>LPDDR4X·5/5X 모드별 CA·CK·WCK 측정 파형</summary>

![LPDDR4X의 SDR CA와 LPDDR5의 DDR CA, WCK:CK 2:1 및 4:1 모드에서 측정한 신호 파형](../assets/lpddr_combo_measured_clock_modes.png)

위는 CA·CK, 아래는 WCK·CK 파형입니다. 모드에 따라 CA의 SDR/DDR 관계와 WCK:CK 주파수 비가 바뀌는 것을 확인한 실측 결과입니다. [논문 Fig. 5](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

</details>

<a id="tx-modeling"></a>

<a id="tx-모델에서-데이터-순서위상출력-보상을-연결"></a>

## DQ TX 모델과 1 UI 지연 검증

main 데이터와 지연 데이터의 간격이 1 UI에서 벗어나면 pre-emphasis가 다른 전이에 적용될 수 있습니다. 두 데이터 경로를 함께 생성하고 위상 정렬한 뒤 출력 보상 모델에 연결해, **비트 순서와 보상 시점을 같은 파형에서 확인**하도록 구성했습니다.

![32-bit 입력에서 단계별 직렬화, main·1UI 지연 데이터의 위상 정렬, pre-emphasis와 실수값 출력으로 이어지는 TX 동작 모델](../assets/lpddr_combo_tx_model_path.svg)

32→16→8→4 직렬화 이후 main·1-UI 지연 경로를 클록 위상에 맞춰 정렬하고, 각각의 4:1 직렬 출력을 pre-emphasis에 입력합니다. `mode_sel`은 세대별 swing을, 레벨 코드는 전이 구간의 강조 크기를 제어합니다.

단일 TX는 **20 Gb/s PRBS7**으로 시뮬레이션했습니다. LPDDR5/5X 모드에서 채널 손실은 10 GHz 기준 12.5 dB입니다.

![단일 DQ TX 모델의 직렬 데이터·1UI 지연 데이터·pre-emphasis 출력·채널 출력 파형](../assets/lpddr_combo_tx_model_waveform_vcs.png)

위부터 **직렬 main 데이터 → 1-UI 지연 데이터 → pre-emphasis 출력 → 채널 출력**입니다. 입력 패턴의 직렬화, 두 데이터의 시간 관계와 전이 방향에 따른 출력 레벨 변화를 확인했습니다. [VCS·Questa 파형·레벨 코드별 Eye](lpddr-tx-modeling.md#page-top)

## 4-DQ 통합 환경에서 Write 출력 확인

통합 모델에서는 공통 클록과 모드 설정이 연결된 네 DQ의 출력을 관찰했습니다. 각 TX에 32-bit 병렬 PRBS7 데이터를 인가하고, **DQ0–DQ3 모두에서 직렬 출력 패턴이 유지되는지** 확인했습니다.

![Combo PHY 통합 모델의 Write 동작에서 확인한 DQ0부터 DQ3까지의 PRBS7 출력](../assets/lpddr_combo_tx_model_dq4_prbs.png)

위부터 DQ0–DQ3입니다. DQ별 지연 코드에 따른 WCK와 데이터 에지의 상대 위치도 [통합 검증 파형](lpddr-tx-modeling.md#dq별-지연-설정과-wck의-상대-위상)에서 확인했습니다.

<a id="si-pi-board-design"></a>

## SI·PI를 고려한 측정용 PCB 설계

DQ와 strobe의 신호 경로는 칩 패드부터 커넥터까지 배선과 GND via를 포함해 HFSS로 분석했습니다. 기능별 전원·GND 배치와 COB 연결을 검토하고 와이어 본딩으로 칩과 PCB를 연결했습니다.

| 측정용 PCB | COB 실장 |
|---|---|
| <img src="../assets/pcb_hfss_lpddr_board_photo.png" alt="LPDDR Combo 측정용 PCB" width="280"> | <img src="../assets/pcb_hfss_lpddr_wirebond_photo.png" alt="칩 패드와 PCB의 COB·와이어 본딩" width="280"> |

![LPDDR Combo 측정용 PCB의 신호·전원 경로와 칩 평가 구성](../assets/lpddr_combo_si_pi_overview.svg)

[PCB 배치·SI·PI 설계](lpddr-combo-si-pi.md#page-top) · [HFSS 전달 특성](pcb-hfss-verification.md#page-top)

## 관련 논문과 설계 자료

[A 14-Gb/s/pin LPDDR4X/5/5X Backward-Compatible Combo Controller PHY with Pipelined Sub-LSB ZQ Calibration and Preamble-Aware Fast-Settling Phase Interpolator — IEEE A-SSCC 2026](https://epapers2.org/asscc2026/ESR/paper_details.php?paper_id=1141)

[인터페이스 연구](../README.md#page-top) · [15.6 Gb/s TX 회로](lpddr-tx-circuit-verification.md#page-top) · [TX 모델 상세](lpddr-tx-modeling.md#page-top) · [논문·담당 역할](evidence.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="lpddr.md#page-top" title="LPDDR 연구로 돌아가기"><img src="../../../assets/readme/nav-back-lpddr.svg" alt="LPDDR 연구로 돌아가기" width="94" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
