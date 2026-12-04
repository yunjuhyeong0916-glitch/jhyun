<a id="page-top"></a>

# 검증 상태

<!-- page-navigation:top -->
<p>
  <a href="README.md#page-top" title="문서 목록으로 돌아가기"><img src="../assets/readme/nav-back-docs.svg" alt="문서 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
</p>
<!-- /page-navigation:top -->

[논문](publications.md#page-top)

<a id="a-sscc-2026--ds-sbm-pam4-dsp"></a>

## IEEE A-SSCC 2026 | DS-SBM PAM4 DSP

**8 Gb/s RFSoC 보드 측정** · 2 GHz에서 DAC부터 ISI 보드를 거쳐 ADC까지의 추정 손실은 약 41 dB입니다. 패턴별로 PR 계수를 선택하고 PRBS 검사기로 BER을 측정했습니다.

| 검증 범위 | 결과 |
|---|---|
| [보드 실측 BER](../projects/zcu208-pam4-dsp-portfolio/docs/validation.md#isi-보드를-통한-rfsoc-측정) | PRBS7 < 10⁻⁷ · PRBS15 < 2×10⁻⁶ |
| [검출기 단독](../projects/zcu208-pam4-dsp-portfolio/docs/validation.md#detector-resources) | RS-ACS 대비 LUT 35.7%, FF 22.5% 감소 |
| [전체 송수신기 배치](../projects/zcu208-pam4-dsp-portfolio/docs/validation.md#trx-placement)<br>2026.06.14 | LUT 189,108 · FF 188,846 · DSP 950 · BRAM 24.5 |
| [배선 후 최적화](../projects/zcu208-pam4-dsp-portfolio/docs/validation.md#route-timing)<br>2026.06.29 | WNS +0.083 ns · WHS +0.010 ns · 배선 오류 0 |

## LPDDR·USB 인터페이스 연구

| 대상 | 검증 방법과 결과 |
|---|---|
| [LPDDR 저전압 TX](../projects/high-speed-interface-research/docs/lpddr-tx-circuit-verification.md#page-top) | 회로 시뮬레이션 · 15.6 Gb/s, 0.76 pJ/bit |
| [Combo DQ TX 모델](../projects/high-speed-interface-research/docs/lpddr-tx-modeling.md#page-top) | 단일 TX 시뮬레이션 · 20 Gb/s에서 직렬화와 출력 보상 확인 |
| [Combo PHY 칩](../projects/high-speed-interface-research/docs/lpddr-combo.md#lpddr-combo-result) | 14 Gb/s/pin 실측 · TX Eye 0.41 UI, 65.3 mV · RX 마진 0.25 UI, 25 mV |
| [USB TX 모델](../projects/high-speed-interface-research/docs/usb-tx-modeling.md#page-top) | 송신 모델 시뮬레이션 · 40 Gb/s/lane |
| [USB RX 모델](../projects/high-speed-interface-research/docs/usb-rx-ctle-modeling.md#page-top) | 수신 모델 시뮬레이션 · 25.6 GBaud/lane |
| [USB PAM-3 TX 칩](../projects/high-speed-interface-research/docs/pam3-differential-measurement.md#pam3-ffe-result) | 32 Gb/s 실측 · 4-tap FFE 프리셋 150개 비교 |

[논문별 결과·담당 역할](../projects/high-speed-interface-research/docs/evidence.md#page-top) · [측정 그림](../projects/high-speed-interface-research/docs/verification-figures.md#page-top)

<a id="학위논문--ds-sbmdp-smm-비교-진행-중"></a>
<a id="journal-준비--dp-smm-진행-중"></a>

[학위논문·저널 논문 검증 현황](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/docs/validation-status.md#page-top)

<!-- page-navigation:bottom -->
<p>
  <a href="README.md#page-top" title="문서 목록으로 돌아가기"><img src="../assets/readme/nav-back-docs.svg" alt="문서 목록으로 돌아가기" width="110" height="30"></a>
  <a href="https://github.com/yunjuhyeong0916-glitch/jhyun#page-top" title="홈으로 돌아가기"><img src="../assets/readme/nav-home.svg" alt="홈으로 돌아가기" width="70" height="30"></a>
  <a href="#page-top" title="페이지 맨 위로 이동"><img src="../assets/readme/nav-top.svg" alt="페이지 맨 위로 이동" width="100" height="30"></a>
</p>
<!-- /page-navigation:bottom -->
