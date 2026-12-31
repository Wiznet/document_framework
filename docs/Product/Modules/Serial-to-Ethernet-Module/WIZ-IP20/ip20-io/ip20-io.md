---
id: ip20-io
title: WIZ-IP20-IO
date: 2026-02-04

---

# WIZ-IP20-io
<div className="main-card">
<img src="/img/products/wiz-ip20/ip20-io/wizip20_io_cross.png" alt="Wiz-ip20-io" /> 
  <div>
    <h3>WIZ-IP20-io</h3>
    <br />
    <p>
      wizip20-io is an interface board for the WIZ-IP20 ioPort Serial-to-Ethernet Mag Jack module, providing easy access to UART, power, and control signals for rapid prototyping and evaluation.
    </p>
  </div>
</div>

### WIZnet S2E Solution

  - WIZnet 'Serial to Ethernet' product is a protocol converter that
    transmits data sent by serial equipment as TCP/IP data and converts
    the TCP/IP data received through the network back into serial data
    to the serial equipment.



  - With this product, it is possible to **easily add an Ethernet networking function to a device supporting UART interface**, the
    devices can be controlled via an Ethernet network - Internet.

 
  - We also provide **[Customization Services](https://docs.google.com/forms/d/e/1FAIpQLSeCPWT3H8xomuhpqjs4HJ1GzPzSn3e0yEKtTvW3RjVjMWpe1g/viewform)** such as change / add functions by customer request.

### TOP&BOTTOM

|                                                                      |                                                                         |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| ![](/img/products/wiz-ip20/ip20-io/wizip20_io_front.png) | ![](/img/products/wiz-ip20/ip20-io/wizip20_io_back.png) |
| **TOP**                                                              | **BOTTOM**                                                              |

## Features

**The following key features are included with the wizip20-io board.**
  - 10/100Mbps Ethernet & Up to 8Mbps serial speed (firmware v1.2.1 or later)
  - Easy to add Ethernet networking function through UART interface
        of any device / MCU
  - Support **RS-232C** and **RS-422/485** if an external circuit is configured.
  - Support multiple protocols
    - TCP Server
    - TCP Client
    - SSL TCP Client
    - TCP Mixed
    - Modbus RTU/ASCII (available only in TCP Server or UDP mode)
    - UDP (multicast supported)
    - MQTT Client
    - MQTTS Client
  - Support custom protocols (Please submit custom protocol requests via [**this link**](https://direct.wiznet.io/custom-firmware-request).)
    - HTTP
    - HTTPS
    - CoAP
    - External device OTA
  - Support serial data packing
  - Support TCP connection password
  - Configuration is possible via serial AT commands, Configuration tool or web page
  - Unique **MAC Address** (WIZnet OUI)

---

### Pin-out
<img src="/img/products/wiz-ip20/ip20-io/wizip20_io_pinout.png" width="400" />


The UART, USB, reset and power signals of the WIZ-IP20 module are connected to the pin headers of the WIZ-IP20-IO board.

### I/O Signals

| I/O | Pin Name     | Description                                                                 |
|:---:|--------------|-----------------------------------------------------------------------------|
|  O  | TXD          | Data UART TX from WIZ-IP20 (connect to RX of external MCU/device)          |
|  I  | RXD          | Data UART RX to WIZ-IP20 (connect to TX of external MCU/device)            |
|  I  | RESETn       | Active-low reset input for WIZ-IP20                                        |
|  -  | VBUS         | 5V power input to wizip20-io board                                         |
|  -  | 3V3          | 3.3V power rail generated on-board and used to power WIZ-IP20              |
|  -  | GND          | Ground reference                                                           |

### UART/USB & Power Connector (J3)

| Pin No. | Signal  | I/O | Description                                                     |
|:-------:|---------|:---:|-----------------------------------------------------------------|
| J3-1    | GND     |  -  | Ground                                                          |
| J3-2    | 5V      |  -  | 5V power input                                                  |
| J3-3    | CTS     |  I  | UART CTS input to wizip20-io (Clear To Send)                   |
| J3-4    | RTS     |  O  | UART RTS output from wizip20-io (Request To Send)              |
| J3-5    | TXD     |  O  | UART TX output from wizip20-io (connect to RX of external MCU/device) |
| J3-6    | RXD     |  I  | UART RX input to wizip20-io (connect to TX of external MCU/device)     |
| J3-7    | USB_P   |  I/O| USB D+ signal (for firmware upload)                             |
| J3-8    | USB_N   |  I/O| USB D− signal (for firmware upload)                             |


On-board 3.3V Power Supply

- wizip20-io uses an on-board 3.3V buck-boost converter (SGM62112-3.3) to generate the 3.3V rail from the 5V input.  
The 5V line is filtered and fed into U1, and the regulated 3.3V output (3V3) powers the WIZ-IP20 module and related logic.

## Operation Condition

| Item                     | Description                                   |
|--------------------------|-----------------------------------------------|
| Operation Temperature MAX| 85°C (including self-heating)                 |
| Operation Temperature MIN| -40°C                                         |
| VBUS                     | DC 5V (±10%) input                            |
| VCC_3V3 Min              | DC 3.0V                                       |
| VCC_3V3 Typ              | DC 3.3V                                       |
| VCC_3V3 Max              | DC 3.6V                                       |


---

## Manuals
- [How to use Config-tool](../Config-tool-Guide-en.md)
- [How to use Web config](../Web_Config_Guide_EN.md)
- [How to use AT CMD](../command-manual-en.md)
- [How to connect MQTT](../mqtt-connection-guide-en.md)
- [How to connect SSL](../ssl-connection-guide-en.md)
- [How to connect Modbus](../modbus-connection-guide-en.md)
- [How to upload/update FW](../firmware-update-guide-en.md)
- [How to do factory reset](../factory-rst-guide-en.md)
- [How to write MAC Address](../mac_address-write-guide-en.md)
- How to design hardware: <a href="/img/products/wiz-ip20/WIZ-IP20_Datasheet_V1.0.pdf" target="_blank">Datasheet</a>, <a href="/img/products/wiz-ip20/ip20-io/WIZIP20-io_reference_schematic.pdf" target="_blank">WIZ-IP20-IO reference schematic</a>

---

## Hardware Resources

This section provides essential hardware resources, including schematics, 3D models, and part lists for your reference.

| Title | Description | Download | Notes |
|-------|-------------|----------|-------|
| Schematic | Circuit diagram for hardware design reference | ![download](/img/products/w5500/w5500_evb/icons/download.png)[download](/img/products/wiz-ip20/ip20-io/WIZIP20-io_reference_schematic.pdf) |  |
| PCB layout| 	PCB design source for Altium |![download](/img/products/w5500/w5500_evb/icons/download.png)[download](/img/products/wiz-ip20/ip20-io/wizip20-io-v100.PcbDoc)|  |
| 3D File | 3D model for mechanical design and visualization |![download](/img/products/w5500/w5500_evb/icons/download.png) [download](/img/products/wiz-ip20/ip20-io/wizip20-io.step)|  |
| Part list | List of components used in the hardware |![download](/img/products/w5500/w5500_evb/icons/download.png)[download](/img/products/wiz-ip20/ip20-io/bom-wizip20-io.xlsx)| |



---

## Dimensions
![WIZip20-io Dimensions](/img/products/wiz-ip20/wizip20_io_demension.png)


