# LoFive Documentation Home

![](lofive.png)
LoFive is a lightweight SiFive Freedom E310 open source SoC evaluation kit. The E310 leverages the Free and Open RISC-V Instruction Set Architecture originally developed by UC Berkeley and now has wide industry support via the RISC-V Foundation.

## Specifications
* MCU – SiFive Freedom E310 (FE310) 32-bit RV32IMAC processor @ up to 320+ MHz (1.61 DMIPS/MHz)
* Storage - 128-Mbit SPI flash (ISSI IS25LP128)
* Expansion - 2x 14-pin headers with JTAG, GPIO, PWM, SPI, UART, 5V, 3.3V and GND
* Misc - 1x reset button, 16 MHz crystal
* Power Supply - 5V via pin 1 on header; Operating Voltage: 3.3 V and 1.8 V
* Dimensions - 38 x 18 mm (estimated)
* License - CERN Open Hardware Licence v1.2

## Programming using FTDI UART
The on-board flash is programmed via JTAG and a special RISC-V version of OpenOCD built into the Freedom-E SDK.
LoFive currently supports using the FT2232H-56Q FTDI breakout adapter.

Wire the breakout adapter as follows:

| LoFive Pin | FT2232H-56Q Breakout Pin |
|:----------:|:------------------------:|
| +5Vin      | VBS                      |
| GND        | GND                      |
| TRSTN      | AD5                      |
| TCK        | AD0                      |
| TDO        | AD2                      |
| TMS        | AD3                      |
| TDI        | AD1                      |
| UART0.TX   | BD1                      |
| UART0.RX   | BD0                      |

This will power the board and allow you to program it with an updated Freedom-E SDK. 