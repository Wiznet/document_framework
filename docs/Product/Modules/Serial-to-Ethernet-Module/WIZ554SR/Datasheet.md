---
id: datasheet
title: Datasheet
date: 2026-12-29
keywords: [wiznet, wiz554sr, wiz554sr datasheet, hardwired tcp/ip, serial-to-ethernet, w55rp20, w5500, rp2040]
description: WIZ554SR is a 4-port RS-232 serial to Ethernet module using the W55RP20 (RP2040 MCU with W5500 Ethernet chip)
---

## Hardware Specification

### Product Spec Table

| Category       |               | Description   |
|----------------|---------------|---------------|
| MCU (W55RP20)  | RP2040<br />ARM Cortex-M0+ Dual Core | 133Mhz maximum frequency<br />264KB on-chip SRAM<br />2MB flash (in package)<br />2 × UART, 2 × SPI controllers, 2 × I2C controllers, 16 × PWM channels<br />1 × USB 1.1 controller and PHY, with host and device support<br />8 × Programmable I/O (PIO) state machines for custom peripheral support |
| :::            | W5500<br />Hardwired TCP/IP With MAC and PHY | Support Hardwired Internet protocols<br />TCP, UDP, ICMP, IPv4, ARP, IGMP, PPPoE<br />Support 8 independent SOCKETs simultaneously<br />Internal 32Kbytes Memory for TX/RX Buffers<br />10BaseT/100BaseTX Ethernet PHY Integrated |
| Serial         | Interface     | RS232C × 4 (D-SUB9 Male)<br />USB CDC (J6) and Debug UART TX (J7) only for debug<br />SWD (J5) |
| :::            | Signal        | TXD, RXD, RTS/DTR, CTS/DSR, GND (per channel)<br />SWCLK, SWDIO |
| :::            | Parameters    | Parity: None, Odd, Even<br />Data bits: 7, 8 bit<br />Stop bits: 1, 2 bit<br />Flow control: None, RTS / CTS, XON / XOFF |
| :::            | Speed         | TBD           |
| :::            | Channel       | CH0 / CH1: RP2040 hardware UART<br />CH2 / CH3: RP2040 PIO UART |
| Connector type |               | **RJ-45(Ethernet Connector)**<br />D-sub9 Connector(RS-232C) x 4<br />2Ø DC Jack(Power) |
| Input Voltage  |               | DC 5V         |
| Temperature    |               | -40℃ ~ 85℃ (Operation) |


------------------------------------------------------------------------

### WIZ554SR indicators

<table>
<thead>
<tr class="header">
<th>Pin Number</th>
<th>Pin Name</th>
<th>Signal</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td>LD1</td>
<td>Power LED</td>
<td>Power on LED (3.3V rail)</td>
</tr>
<tr class="even">
<td>2</td>
<td>LD6</td>
<td>CH0 TCP_STATUS LED(Green)</td>
<td>ON : Connect<br />
OFF : Disconnect</td>
</tr>
<tr class="odd">
<td>3</td>
<td>LD4</td>
<td>CH1 TCP_STATUS LED(Green)</td>
<td>ON : Connect<br />
OFF : Disconnect</td>
</tr>
<tr class="even">
<td>4</td>
<td>LD3</td>
<td>CH2 TCP_STATUS LED(Green)</td>
<td>ON : Connect<br />
OFF : Disconnect</td>
</tr>
<tr class="odd">
<td>5</td>
<td>LD5</td>
<td>CH3 TCP_STATUS LED(Green)</td>
<td>ON : Connect<br />
OFF : Disconnect</td>
</tr>
<tr class="even">
<td>6</td>
<td>LD2</td>
<td>MCU_STATUS LED(Green)</td>
<td>Driven by the W55RP20 `MCU_STATUS` output (GPIO19)</td>
</tr>
<tr class="odd">
<td>7</td>
<td>RJ45 LINK</td>
<td>LINK LED(Green)</td>
<td>ON : Link established<br />
OFF : No link</td>
</tr>
<tr class="even">
<td>8</td>
<td>RJ45 ACT</td>
<td>ACT LED(Yellow)</td>
<td>Blink : TX / RX activity</td>
</tr>
</tbody>
</table>

-   LD2 ~ LD6 are driven by W55RP20 GPIO outputs (GPIO → LED → 330Ω → GND) and turn ON when the GPIO outputs High.
-   The RJ45 LINK / ACT LEDs are driven directly by the W5500 PHY `LINKLED` / `ACTLED` pins.

------------------------------------------------------------------------

### WIZ554SR Block Diagram

<img src="/img/products/wiz554sr/wiz554sr-block-diagram.png" width="800" alt="WIZ554SR Block Diagram" />

------------------------------------------------------------------------

## Pin Assignment

-   Pin numbers refer to the W55RP20 QFN-68 package, and `Signal` is the net name used in the WIZ554SR schematic.

### Serial Channel Pins

| Channel | Pin Number | GPIO | Signal                | I/O | Description |
|---------|-----------:|-----:|-----------------------|:---:|-------------|
| CH0     | 9          | 4    | DATA0_UART_TX         | O   | TX pin for Data0 UART transmission (Hardware UART1) |
| :::     | 10         | 5    | DATA0_UART_RX         | I   | RX pin for Data0 UART reception |
| :::     | 11         | 6    | DATA0_UART_CTS_DSR    | I   | CTS or DSR pin for Data0 UART control, selected by configuration |
| :::     | 12         | 7    | DATA0_UART_RTS_DTR    | O   | RTS or DTR pin for Data0 UART control, selected by configuration |
| CH1     | 65         | 0    | DATA1_UART_TX         | O   | TX pin for Data1 UART transmission (Hardware UART0) |
| :::     | 66         | 1    | DATA1_UART_RX         | I   | RX pin for Data1 UART reception |
| :::     | 67         | 2    | DATA1_UART_CTS_DSR    | I   | CTS or DSR pin for Data1 UART control, selected by configuration |
| :::     | 68         | 3    | DATA1_UART_RTS_DTR    | O   | RTS or DTR pin for Data1 UART control, selected by configuration |
| CH2     | 14         | 8    | DATA2_UART_TX         | O   | TX pin for Data2 UART transmission (PIO) |
| :::     | 15         | 9    | DATA2_UART_RX         | I   | RX pin for Data2 UART reception (PIO) |
| :::     | 16         | 10   | DATA2_UART_CTS_DSR    | I   | CTS or DSR pin for Data2 UART control (PIO), selected by configuration |
| :::     | 17         | 11   | DATA2_UART_RTS_DTR    | O   | RTS or DTR pin for Data2 UART control (PIO), selected by configuration |
| CH3     | 18         | 12   | DATA3_UART_TX         | O   | TX pin for Data3 UART transmission (PIO) |
| :::     | 19         | 13   | DATA3_UART_RX         | I   | RX pin for Data3 UART reception (PIO) |
| :::     | 20         | 14   | DATA3_UART_CTS_DSR    | I   | CTS or DSR pin for Data3 UART control (PIO), selected by configuration |
| :::     | 21         | 15   | DATA3_UART_RTS_DTR    | O   | RTS or DTR pin for Data3 UART control (PIO), selected by configuration |

### Status and Setting Pins

| Pin Number | GPIO | Signal              | I/O | Description |
|-----------:|-----:|---------------------|:---:|-------------|
| 46         | 26   | DATA0_STATUS_TCP    | O   | Output High when the Data0 TCP connection is active (LD6) |
| 47         | 27   | DATA1_STATUS_TCP    | O   | Output High when the Data1 TCP connection is active (LD4) |
| 48         | 28   | DATA2_STATUS_TCP    | O   | Output High when the Data2 TCP connection is active (LD3) |
| 49         | 29   | DATA3_STATUS_TCP    | O   | Output High when the Data3 TCP connection is active (LD5) |
| 41         | 19   | MCU_STATUS          | O   | MCU status output (LD2) |
| 40         | 18   | DEBUG_UART_TX       | O   | Debug UART transmit output (J7) |
| 30         | 16   | HW_TRIG             | I   | Hardware trigger (Active Low), 4.7kΩ pull-up (SW3) |
| 63         | —    | BOOT0               | I   | RP2040 BOOTSEL (Active Low), 4.7kΩ pull-up<br />Low during power-on or reset enters USB boot mode (SW2) |
| 29         | —    | NRST                | I   | Global reset `RUN` (Active Low), 4.7kΩ pull-up (SW1) |
| 27 / 28    | —    | SWCLK / SWD         | I/O | Serial Wire Debug (J5) |
| 57 / 58    | —    | U_N / U_P           | I/O | Native USB Full-Speed `USB_DM` / `USB_DP` (J6) |
| 37         | —    | LINK                | O   | W5500 `LINKLED` → RJ45 LINK LED |
| 39         | —    | ACT                 | O   | W5500 `ACTLED` → RJ45 ACT LED |

------------------------------------------------------------------------

## Electrical Characteristics

### Operating Conditions

<table>
<thead>
<tr class="header">
<th>Symbol</th>
<th>Parameter</th>
<th>Pins</th>
<th>Min</th>
<th>Typ</th>
<th>Max</th>
<th>Unit</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>V<em>IN</em></td>
<td><strong>Input Voltage</strong></td>
<td>P1 (DC Jack)</td>
<td></td>
<td>5</td>
<td></td>
<td>V</td>
</tr>
<tr class="even">
<td>V<em>cc</em></td>
<td><strong>Operating Voltage (regulated)</strong></td>
<td>3V3 rail</td>
<td>2.97</td>
<td>3.3</td>
<td>3.63</td>
<td>V</td>
</tr>
<tr class="odd">
<td>V<em>ss</em></td>
<td><strong>Ground</strong></td>
<td>ALL</td>
<td></td>
<td>0</td>
<td>50</td>
<td>mV</td>
</tr>
<tr class="even">
<td>f<em>FCLK</em></td>
<td><strong>Internal CPU clock frequency</strong></td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>133</td>
<td>MHz</td>
</tr>
<tr class="odd">
<td>T<em>A</em></td>
<td><strong>Ambient operating temperature</strong></td>
<td>ALL</td>
<td>-40</td>
<td></td>
<td>85</td>
<td>℃</td>
</tr>
<tr class="even">
<td>V<em>RS232</em></td>
<td><strong>RS-232 driver output voltage (SP3232E, loaded)</strong></td>
<td>J1 ~ J4</td>
<td>±5.0</td>
<td>±5.4</td>
<td></td>
<td>V</td>
</tr>
<tr class="odd">
<td>f<em>RS232</em></td>
<td><strong>RS-232 data rate (SP3232E)</strong></td>
<td>J1 ~ J4</td>
<td></td>
<td></td>
<td>235</td>
<td>kbps</td>
</tr>
</tbody>
</table>

※ T*A* and V*cc* follow the [W55RP20 datasheet](/Product/Chip/MCU/W55RP20/documents_md#w55rp20-datasheet), section *5.4.3 Thermal Performance* (case temperature) and *5.4.5 Power Supplies* (VDD / AVDD).



------------------------------------------------------------------------

## Connector Specification

### Magnetic RJ45 modular jack (P2)

| Item               | Description |
|--------------------|-------------|
| Connector          | RB1-ZZ-0049, RJ45 with integrated magnetics and LEDs |
| Interface          | 10/100Mbps Ethernet, connected directly to the W55RP20 integrated PHY (no external PHY) |
| MDI pairs          | `TD_P` / `TD_N`, `RD_P` / `RD_N` — 3.3Ω series, 49.9Ω termination to 3V3A |
| Center taps        | `TCT` to 3V3A, `RCT` to 3V3A through 49.9Ω (10nF to GND) |
| LEDs               | Green (LINK) ← W5500 `LINKLED`, Yellow (ACT) ← W5500 `ACTLED`, 330Ω series from 3V3 |
| PoE taps           | `VC1` / `VC2` not connected — PoE is not supported |
| Shield             | `CHGND` connected to `CH_GND` (chassis ground) |

### 2Ø DC-JACK (P1)

-   5V input
-   Reverse-polarity protection through a Schottky diode (D1, SS14)

### DB9M Serial Interface (J1, J2, J3, J4)

| Pin Number | Signal  | I/O | Description                                   |
| ---------- | ------- | :-: | --------------------------------------------- |
| 1          | DCD     | -   | NC                                            |
| 2          | RXD     | I   | Receive Data                                  |
| 3          | TXD     | O   | Transmit Data                                 |
| 4          | DTR     | O   | NC                                            |
| 5          | GND     | P   | System Ground(Signal Ground)                  |
| 6          | DSR     | I   | NC                                            |
| 7          | RTS/DTR | O   | Request To Send, or Data Terminal Ready (selected by configuration) |
| 8          | CTS/DSR | I   | Clear To Send, or Data Set Ready (selected by configuration) |
| 9          | RI      | -   | NC                                            |

-   All four connectors use the same pin assignment. J1 = CH0, J2 = CH1, J3 = CH2, J4 = CH3.
-   RXD, TXD, GND: These are all you need if the device does not use hardware handshaking.
-   RXD, TXD, GND, RTS, CTS: These are the signals used when the serial device uses hardware handshaking.
-   Pin 7 / Pin 8 can be configured as DTR / DSR instead of RTS / CTS. Pins 4 and 6 (the standard DTR / DSR positions) are not connected.
-   DCD, RI: Not used
-   The connector shell is connected to `CH_GND` (chassis ground).

### 1x5 SWD (J5)

<table>
<thead>
<tr class="header">
<th>Pin Number</th>
<th>Signal</th>
<th>I/O</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td>GND</td>
<td>P</td>
<td>System Ground</td>
</tr>
<tr class="even">
<td>2</td>
<td>SWDIO</td>
<td>I/O</td>
<td>SWD Data I/O</td>
</tr>
<tr class="odd">
<td>3</td>
<td>SWCLK</td>
<td>I</td>
<td>SWD Clock</td>
</tr>
<tr class="even">
<td>4</td>
<td>NRST</td>
<td>I</td>
<td>Global reset (`RUN`)</td>
</tr>
<tr class="odd">
<td>5</td>
<td>3V3</td>
<td>P</td>
<td>System Power (3.3V)</td>
</tr>
</tbody>
</table>


### 1x4 USB (J6)

<table>
<thead>
<tr class="header">
<th>Pin Number</th>
<th>Signal</th>
<th>I/O</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td>GND</td>
<td>P</td>
<td>System Ground</td>
</tr>
<tr class="even">
<td>2</td>
<td>USB_DP</td>
<td>I/O</td>
<td>USB D+ signal for RP2040</td>
</tr>
<tr class="odd">
<td>3</td>
<td>USB_DM</td>
<td>I/O</td>
<td>USB D- signal for RP2040</td>
</tr>
<tr class="even">
<td>4</td>
<td>5V</td>
<td>P</td>
<td>5V input, tied to the DC jack rail</td>
</tr>
</tbody>
</table>

-   The USB interface provides the USB CDC debug port and is used for firmware upload in BOOTSEL mode.

### 1x2 Debug UART (J7)

<table>
<thead>
<tr class="header">
<th>Pin Number</th>
<th>Signal</th>
<th>I/O</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td>GND</td>
<td>P</td>
<td>System Ground</td>
</tr>
<tr class="even">
<td>2</td>
<td>DEBUG_UART_TX</td>
<td>O</td>
<td>Debug message output from the W55RP20 (GPIO18)</td>
</tr>
</tbody>
</table>

-   Transmit only. There is no receive line on this header.

------------------------------------------------------------------------

## Switch Specification

### Reset Switch (SW1)

-   Pressing SW1 will initiate a reset of the WIZ554SR device.

### BOOTSEL Switch (SW2)

-   Pressing SW2 and resetting (or powering on) will cause the RP2040 to enter USB Mass Storage Device mode through J6. This enables the W55RP20 to be reprogrammed.

### HW TRIG Switch (SW3)

-   SW3 drives the `HW_TRIG` input (GPIO16, Active Low, 4.7kΩ pull-up).
