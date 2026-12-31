---
id: factory-rst-guide-en
title: Factory Reset Guide
date: 2026-12-30
---



-----



## Factory reset overview

A factory reset will return the settings on the **WIZ-IP20** to their factory state.



-----



## Required Hardware and Software



### Hardware

  - WIZ-IP20
  - Cables (Ethernet / Serial)


### Software

  - WIZnet S2E Configuration Tool
    - [Download](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)
    - [GitHub Repository](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI)


-----
## How to factory reset the WIZ-IP20

There are three ways to perform a WIZ-IP20 factory reset.

- [Using Config-Tool](#using-config-tool)
- [Using Web config](#using-web-config)
- [Using Serial Command](#using-serial-command)

## Using Config-Tool

> **Note**: Some screenshots on this page were taken with another WIZnet S2E product. The menus are the same, but the product name and firmware version shown are different.


### Step 1: Run Config-tool

Run installed **'Config-tool'**


### Step 2: Select Factory Reset from the top icon menu

<img src="/img/products/s2e_module/wiz5xxsr-rp/configuration_tool_manual/menu_icons.png" width="450" /> 


### Step 3: Do factory reset

<img src="/img/products/w232n/config-fact.png" width="550" /> 

- select **Yes** 


### Step 4: Done

<img src="/img/products/w232n/config-fact-ok.png" width="550" /> 

- If the factory reset completed successfully, you'll see a completion notification.


## Using Web config

### Step 1: Access the web server

Using a web browser, connect to port **50003** of the WIZ-IP20. (Ex> http://192.168.11.2:50003)

For details, refer to the [Web Server Configuration Guide](./Web_Config_Guide_EN.md).

### Step 2: Click Factory Reset

- Click the **Factory Reset** button. The WIZ-IP20 reboots automatically.
- After the factory reset, the IP address of the WIZ-IP20 returns to **192.168.11.2**.



## Using Serial Command

### Step 1: Enter serial command mode

- Connect the UART of the WIZ-IP20 (RXD: P3, TXD: P5) to the PC and open the COM port with a serial terminal program.
- Send `+++` to enter serial command mode. For details, refer to the [Command Manual](./command-manual-en.md#control-device-using-serial-command-mode).

### Step 2: Send the FR command

- Send `FR` followed by CR and LF. The WIZ-IP20 returns to the factory settings and reboots.

### Step 3: Done

- Use Config-tool to verify that it initialized properly.

-----
