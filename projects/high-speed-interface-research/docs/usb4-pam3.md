<a id="page-top"></a>

<p align="right"><a href="usb4-pam3.en.md#page-top"><img src="../../../assets/readme/nav-en.svg" alt="English" width="96" height="30"></a></p>

# USB4 Gen4 PAM-3 | TX 설계와 RX 모델링

<!-- page-navigation:top -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

**32 Gb/s PAM-3 TX**의 11B7S 인코더와 스크램블러 RTL을 설계하고, 합성·배치배선 후 전기 계층에 연결했습니다. RX에서는 CTLE를 모델링해 송수신 데이터 복원을 검증했습니다.

<a id="usb-tx-top-architecture"></a>
<a id="논리-경로를-제작-tx에-연결"></a>
<a id="논리-경로를-tx-칩에-연결"></a>

## TX 신호 경로

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/usb_pam3_top_architecture_contribution.png" title="USB PAM-3 TX 전체 구조 확대 보기"><img src="../assets/usb_pam3_top_architecture_contribution.png" alt="논리계층·직렬화·Retimer·UI 지연·4-tap FFE 및 클록 경로를 포함한 USB PAM-3 TX 전체 구조" width="715"></a>

주황색이 제가 구현한 논리 블록입니다. 16개 인코더가 **176 bit를 PAM-3 심볼 112개**로 변환합니다. 스크램블러 출력은 MSB와 LSB로 나뉘어 직렬화된 뒤, 지연 경로를 거쳐 4-tap FFE 드라이버에 전달됩니다. 회색의 RS-FEC와 pre-coder는 이 구현에서 제외했습니다. [IEEE TVLSI Fig. 1](https://doi.org/10.1109/TVLSI.2026.3701343)

<a id="모델과-실리콘-결과의-구분"></a>
<a id="모델로-논리전기-계층의-동작을-연결"></a>

## 검증 결과

| 검증 단계 | 동작 속도 | 확인한 내용 |
|---|---|---|
| [TX 모델](usb-tx-modeling.md#page-top) | 40 Gb/s/lane | 인코딩·스크램블링과 직렬화 순서 |
| [RX 통합 모델](usb-rx-ctle-modeling.md#page-top) | 25.6 GBaud/lane | CTLE 보상과 PAM-3 중간 레벨 안정성 |
| [28 nm TX 칩](pam3-differential-measurement.md#page-top) | 32 Gb/s | 채널별 FFE 설정에 따른 Eye 변화 |

<a id="tx-모델링과-검증-과정"></a>
<a id="rx-ctle-모델링과-보상-조정"></a>

[TX 모델과 RTL](usb-tx-modeling.md#page-top)은 직접 계산한 심볼을 기준으로 VCS와 POSIM 출력을 대조했습니다. [RX CTLE](usb-rx-ctle-modeling.md#page-top)는 바이어스와 입력 공통전압을 먼저 정한 뒤 R·C에 따른 주파수 응답과 출력 Eye를 비교했습니다.

<a id="채널별-ffe-효과를-차동-신호로-확인"></a>

## 차동 PAM-3 측정과 채널별 FFE 효과 검증

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/high-speed-interface-research/assets/pam3_measured_ffe_eye.png" title="차동 PAM-3 실측 Eye 확대"><img src="../assets/pam3_measured_ffe_eye.png" alt="CH3에서 FFE 적용 전후의 차동 PAM-3 실측 Eye" width="715"></a>

TX 칩 측정에 참여해 같은 채널에서 <strong>FFE OFF(왼쪽)와 ON(오른쪽)</strong>을 비교했습니다. CH3 손실 17.3 dB @ 10.24 GHz, PRBS15 조건에서 FFE 적용 후 상단 Eye 높이는 **21.16 mV**, 하단은 **19.80 mV**였습니다.

[프리셋·Eye·BER 비교](pam3-differential-measurement.md#pam3-ffe-result) · [측정 장비](measurement-equipment.md#page-top) · [PCB·HFSS](pcb-hfss-verification.md#4-usb-보드에서는-신호-경로와-전원-공급-경로를-함께-검토)

## 관련 논문

**공동 제1저자** · SMACD 2025 [TX 모델](https://doi.org/10.1109/SMACD65553.2025.11092283) · [RX 모델](https://doi.org/10.1109/SMACD65553.2025.11092233) · [IEEE TVLSI 2026 TX 칩](https://doi.org/10.1109/TVLSI.2026.3701343)

[논문별 담당 역할](evidence.md#page-top) · [전체 논문 목록](../../../docs/publications.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="../README.md#page-top" title="LPDDR·USB 인터페이스 연구로 돌아가기"><img src="../../../assets/readme/nav-back-interface.svg" alt="LPDDR·USB 인터페이스 연구로 돌아가기" width="146" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../../../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../../../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
