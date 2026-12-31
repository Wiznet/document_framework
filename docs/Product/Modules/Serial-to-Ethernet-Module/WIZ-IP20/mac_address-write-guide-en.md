---
id: mac_address-write-guide-en
title: MAC Address write Guide
date: 2026-12-30
---



-----



## MAC Address write overview



The MAC address is stored in different memory address from the firmware area of the WIZ-IP20.<br />Therefore, reflashing the WIZ-IP20 firmware will not erase the MAC address input if only the firmware area is overwritten.

The WIZ-IP20 is supplied with a unique MAC address. This guide is needed only when no MAC address is stored in the module.

WIZnet’s MAC address OUI is **00:08:DC**:XX:XX:XX.
If you need to use a different OUI, please use the [firmware source](https://github.com/WIZnet-ioNIC/W55RP20-S2E) of version 1.1.2 or later. Set the board name to **IP20** in CMakeLists.txt,
modify the MAC_OUI0, MAC_OUI1, and MAC_OUI2 defines in **port/app/configuration/inc/ConfigData.h** with your desired OUI,
then build and download the new firmware before proceeding with the setup guide.<br />
<img src="/img/products/w55rp20-s2e/diff_oui.png" width="400" />

-----



## Required Hardware and Software

### Hardware

  - WIZ-IP20 with firmware downloaded
  - Cables (Ethernet / Serial)

### Software

  - [WIZMacTool](https://docs.wiznet.io/img/products/wiz750sr/developers/restore-mac/wizmactool_v20151127.zip)
  - [WIZnet S2E Configuration Tool](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)


## How to write MAC Address

> **Note**: Some screenshots on this page were taken with another WIZnet S2E product. The menus are the same, but the product name and firmware version shown are different.

There are two ways to write MAC Address
- [Using WIZMacTool](#using-wizmactool)
- [Using Serial Command](#using-serial-command)



## Using WIZMacTool

### Step 1: Connect UART of WIZ-IP20 to PC

At this step, you will need a separate UART to USB module. (3.3V TTL)

| UART to USB module | WIZ-IP20 | WIZ-IP20-IO board |
| :----------------: | :------: | :---------------: |
| RXD                | P5 (TXD) | J3-5              |
| TXD                | P3 (RXD) | J3-6              |
| GND                | P9 (GND) | J3-1              |


### Step 2: Run WIZMacTool

Run **WIZMacTool** and connect the COM port to which the WIZ-IP20 is connected.<br />
<img src="/img/products/w55rp20-s2e/mac-tool1.png" width="500" />

### Step 3: Check INPUT MAC

After connecting the COM port of the WIZ-IP20 to WIZMacTool, reset the WIZ-IP20 and verify that "INPUT MAC" is displayed in WIZMacTool.<br />
<img src="/img/products/w55rp20-s2e/mac-tool2.png" width="500" />

### Step 4: Write MAC Address

Set up WIZMacTool as shown in the picture, enter the MAC address you wish to input, and click Write.<br />
<img src="/img/products/w55rp20-s2e/mac-tool4.png" width="500" />

If the MAC address is successfully written, the WIZ-IP20 will respond with the letter R and the MAC address you entered.<br />
<img src="/img/products/w55rp20-s2e/mac-tool5.png" width="500" />
<br />
For convenience when entering consecutive MAC addresses, WIZMacTool increments the MAC address by 1 after clicking Write MAC.

### Step 5: Done

You can verify the changed MAC address by searching with the config-tool <br />
<img src="/img/products/w55rp20-s2e/config-mac.png" width="500" /> <br />
or checking it via AT commands.<br />
<img src="/img/products/w55rp20-s2e/at-mac.png" width="500" /> <br />


## Using Serial Command

### Step 1: Connect UART of WIZ-IP20 to PC

At this step, you will need a separate UART to USB module. (3.3V TTL)

| UART to USB module | WIZ-IP20 | WIZ-IP20-IO board |
| :----------------: | :------: | :---------------: |
| RXD                | P5 (TXD) | J3-5              |
| TXD                | P3 (RXD) | J3-6              |
| GND                | P9 (GND) | J3-1              |

### Step 2: Run serial program

Open the COM port connected to the WIZ-IP20 using a serial monitor program. In this manual, we used an open-source tool named Hercules.<br />
<img src="/img/products/w55rp20-s2e/hercul-open.png" width="500" />

### Step 3: Check INPUT MAC

After the COM port of the WIZ-IP20 is opened in the serial program, reset the WIZ-IP20 and verify that "INPUT MAC" is displayed.<br />
<img src="/img/products/w55rp20-s2e/hercul-input.png" width="500" />

### Step 4: Write MAC Address

Send the character 'S' followed by the MAC address you wish to input. Enter the MAC address as 12 hexadecimal digits without separators. (Ex> S0008DC000001) The WIZ-IP20 will respond with the character 'R' and the MAC address you sent, indicating that the MAC address has been successfully written.<br />
<img src="/img/products/w55rp20-s2e/hercul-write-mac.png" width="500" />

### Step 5: Done

You can verify the changed MAC address by searching with the config-tool <br />
<img src="/img/products/w55rp20-s2e/config-mac.png" width="500" /> <br />
or checking it via AT commands.<br />
<img src="/img/products/w55rp20-s2e/at-mac.png" width="500" /> <br />
