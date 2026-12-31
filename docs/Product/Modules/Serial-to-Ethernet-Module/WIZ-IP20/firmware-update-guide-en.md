---
id: firmware-update-guide-en
title: Firmware Upload & Update guide
date: 2026-12-30
---



-----



## WIZ-IP20 Firmware Upload & Update Overview



> **Note**: Some screenshots on this page were taken with another WIZnet S2E product. The menus are the same, but the product name and firmware version shown are different.

### Memory Map

  - Internal Flash
    - Main flash size: 2 Mbytes

```cpp
 Top Flash Memory Address /-------------------------------------------\  0x10200000
                          |                                           |
                          ~                                           ~
                          |             Reserved (832KB)              |
                          |-------------------------------------------|  0x10130000
                          |                                           |
                          |             Parameters (64KB)             |
                          |                                           |
                          |-------------------------------------------|  0x10120000
                          |                                           |
                          |                                           |
                          |                                           |
                          |                                           |
                          |        Firmware Binary Bank (512KB)       |
                          |                                           |
                          |                                           |
                          |                                           |
                          |-------------------------------------------|  0x100A0000
                          |                                           |
                          |                                           |
                          |                                           |
                          |                                           |
                          |        Application Bank (512KB)           |
                          |                                           |
                          |                                           |
                          |                                           |
                          |-------------------------------------------|  0x10020000
                          |                                           |
      Page 1 (256KB)      |                                           |
                          |             Bootloader (128KB)            |
      Page 0 (256KB)      |                                           |
                          |                                           |
                          \-------------------------------------------/  0x10000000
```



## How to upload or update the WIZ-IP20 firmware

The WIZ-IP20 provides three ways to upload or update the firmware.

- [Using Config-Tool](./firmware-update-guide-en.md#using-the-configuration-tool) **Application Bank Only**
- [Using Web-Config](./firmware-update-guide-en.md#using-web-config) **Application Bank Only**
- [Using USB](./firmware-update-guide-en.md#using-usb)


-----



## Using the Configuration Tool


### Update Sequence using Configuration Tool

|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/s2e_module/wiz5xxsr-rp/firmware_update_guide/firmware_update_sequence.png) |
| Figure: **Application Bank Update Sequence**                                                 |

**Firmware updates using the Configuration Tool can only update the Application area.**

### Required Hardware and Software


#### Hardware

  - WIZ-IP20
  - Cables (Ethernet / Serial)


#### Software

  - [WIZ-IP20 Firmware](https://github.com/WIZnet-ioNIC/W55RP20-S2E/releases) (**IP20_Bin_VXXX.zip**)
  - [WIZnet S2E Configuration Tool](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)


### Step 1: Run Config-tool

Run installed **'Config-tool'**

Firmware updates using Config-tool require the device and PC to be on the **same subnet.**<br />
(ex PC: 192.168.**11**.197, device: 192.168.**11**.2)


#### Step 2: Upload Firmware

1. Click the **Firmware Upload** button

|                                                                                                  |
| :----------------------------------------------------------------------------------------------: |
| ![](/img/products/s2e_module/wiz5xxsr-rp/firmware_update_guide/click_firmware_upload_button.png) |
| Figure: **Click Firmware Upload button**                                                         |

2. Select the uploaded firmware

When selecting firmware, you must select **App_linker.bin** in the IP20_Bin_VXXX folder.<br />
Config-tool can only update Application bank so **do not upload Boot.bin**<br />
|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/w55rp20-s2e/config-fw.png) |
| Figure: **Select uploaded firmware**                                                         |

3. Uploading the firmware

|                                                                                        |
| :------------------------------------------------------------------------------------: |
| ![](/img/products/s2e_module/wiz5xxsr-rp/firmware_update_guide/uploading_firmware.png) |
| Figure: **Uploading firmware**                                                         |



#### Step 3: Done

Firmware upload or update completed!

WIZ-IP20 is searched after about 5 seconds in the Configuration Tool after firmware upload or update completed.

|                                                                                                        |
| :----------------------------------------------------------------------------------------------------: |
| ![](/img/products/s2e_module/wiz5xxsr-rp/firmware_update_guide/firmware_upload_or_update_complete.png) |
| Figure: **Firmware upload or update complete**                                                         |

## Using Web config

### Update Sequence using Web config

|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/s2e_module/wiz5xxsr-rp/firmware_update_guide/firmware_update_sequence.png) |
| Figure: **Application Bank Update Sequence**                                                 |

**Firmware updates using the Web config can only update the Application area.**

### Required Hardware and Software


#### Hardware

  - WIZ-IP20
  - Cables (Ethernet / Serial)


#### Software

  - [WIZ-IP20 Firmware](https://github.com/WIZnet-ioNIC/W55RP20-S2E/releases) (**IP20_Bin_VXXX.zip**)
  - [WIZnet S2E Configuration Tool](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)


### Step 1: Check IP address of WIZ-IP20

You can check your device IP address **Config-tool** or **using AT command**<br />
Firmware updates using web config require the device and PC to be on the **same subnet.**<br />
(ex PC: 192.168.**11**.197, device: 192.168.**11**.2)

### Step 2: Access the web server 

Using a web browser (e.g., Chrome), connect to the web server at port 50003 of the S2E module address you have configured. The web server is available only when the Search ID is not set.<br />
You can see your device information after click **Get Settings**
|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/w55rp20-s2e/w55rp20-s2e-web-fw.png)                                        |
| Figure: **Web server config**                                                                |

### Step 3: Upload Firmware

Download **IP20_Bin_VXXX.zip** from the [release page](https://github.com/WIZnet-ioNIC/W55RP20-S2E/releases) and extract it.<br />
Select bin file(App_linker.bin).<br />
Web server can only update Application bank so **do not upload Boot.bin**
|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/w55rp20-s2e/w55rp20-s2e-web-up.png)                                        |
| Figure: **Select Bin file**                                                                  |

After select .bin file, click the **Module Update** and select **Confirm** 
|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/w55rp20-s2e/w55rp20-s2e-web-update.png)                                    |
| Figure: **Module Update**                                                                    |

#### Step 4: Done

When the firmware update succeeds, you can see **'F/W Update Complete. Device Reboot Please wait a few seconds.'** message.<br />
The web-config page does not refresh automatically, so reconnect to 'your IP address:50003'

## Using USB

### Required Hardware and Software


#### Hardware

  - WIZ-IP20
  - Cables (Ethernet / USB)


#### Software

  - [WIZ-IP20 Firmware](https://github.com/WIZnet-ioNIC/W55RP20-S2E/releases) (**IP20_Bin_VXXX.zip**)

### Step 1: Connect WIZ-IP20 and PC with USB cable

Connect the USB signals of the WIZ-IP20 to the PC and supply power to the module.

| USB signal | WIZ-IP20 | WIZ-IP20-IO board |
| :--------: | :------: | :---------------: |
| D+         | P2 (USB_P) | J3-7 |
| D-         | P4 (USB_N) | J3-8 |
| GND        | P9 (GND)   | J3-1 |
| Power      | P11 (VCC, 3.3V) | J3-2 (5V) |

### Step 2: Enter Boot mode

Hold the BOOT pin (P12) low and pull the RESET pin (P8) low shortly. Then release the BOOT pin.<br />
On the [WIZ-IP20-IO](./ip20-io/ip20-io.md) board, hold **SW2** (BOOT), press and release **SW1** (RESET), and then release SW2.<br />
You can see Mass Storage Device named RPI-RP2.

|                                                                                              |
| :------------------------------------------------------------------------------------------: |
| ![](/img/products/w55rp20-s2e/w55rp20-s2e-rpi-rp2.png)                                       |
| Figure: **RPI-RP2**                                                                   |

### Step 3: Flash WIZ-IP20 Firmware

Download **IP20_Bin_VXXX.zip** from the [release page](https://github.com/WIZnet-ioNIC/W55RP20-S2E/releases) and extract it.<br />
Drag and drop **Boot-App_linker_Merged.uf2**, which contains both Boot and App, from the IP20_Bin_VXXX folder.<br />
You can also drag and drop Boot.uf2 and App_linker.uf2 one by one. In this case, enter Boot mode again before the second file.<br />
<img src="/img/products/w55rp20-s2e/drag-drop.png" width="400" />

### Step 4: Done

Firmware upload or update completed!

WIZ-IP20 is searched after about 5 seconds in the Configuration Tool after firmware upload or update completed.

The MAC address is not erased by the firmware upload. If the MAC address is not stored in the MAC address memory, an additional MAC address entry is required.<br />
[How to write MAC Address](./mac_address-write-guide-en.md)


-----
