<a id="page-top"></a>

<p align="right"><a href="vitis-bringup.md#page-top"><img src="../../../assets/readme/nav-ko.svg" alt="한국어" width="96" height="30"></a></p>

# Vitis | ZCU208 startup and PS control

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](vitis-bringup.md#page-top)

I configured a **Cortex-A53 Standalone application** to control the PL transceiver. Vivado’s XSA supplies the hardware platform and addresses used by the Vitis 2022.2 BSP and application.

## PS control and PL data paths

<a href="https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/projects/zcu208-pam4-dsp-portfolio/assets/vitis_ps_pl_control.en.svg" title="View control and capture paths"><img src="../assets/vitis_ps_pl_control.en.svg" alt="The A53 sets up CLK104 and RFDC, updates PL mode and coefficients, and reads RX capture BRAM" width="864"></a>

The processing system (PS) sets the operating mode through GPIO and writes coefficients through BRAM. Programmable logic (PL) processes the data and stores RX samples in a separate capture buffer.

## JTAG startup

The XSCT sequence resets the system, loads the PL bitstream, runs the A53 FSBL to `XFsbl_Exit`, and downloads and runs the application ELF. The application prepares the DSP controls and coefficient memory, then initializes CLK104 and RFDC. UART status messages identify the initialization stage.

## Apply coefficients and collect data

The PS writes RX coefficients through AXI BRAM and reads them back before updating the commit sequence. The PL loader prepares a shadow bank and switches it to the active bank at a safe update point.

Received debug samples are read from capture BRAM and saved as UART CSV. For BER, I exported the **PL PRBS checker’s lock status, checked-bit count and error count** from the ILA and analyzed them in Python.

[Board measurements](validation.en.md#board-measurements) · [Automation harness](../../../docs/ai-assisted-dsp-workflow.en.md#zcu208-measurement-harness)

---

[Home](https://github.com/yunjuhyeong0916-glitch/jhyun/blob/main/README.en.md#page-top) · [Project](../README.en.md#page-top) · [Detailed notes (Korean)](vitis-bringup.md#page-top) · [Back to top](#page-top)
