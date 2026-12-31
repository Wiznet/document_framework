---
id: Web_Config_Guide_EN
title: Web Server Configuration Guide
date: 2026-12-30
---





-----



## WIZ-IP20 Web Server Configuration Overview

This document is a web server configuration guide for the WIZ-IP20.

> **Note**: Some screenshots on this page were taken with another WIZnet S2E product. The menus are the same, but the product name and firmware version shown are different.
 

-----



## Required Hardware and Software



### Hardware
  - WIZ-IP20
  - Cables (Ethernet)



### Software


  - [WIZnet S2E Configuration Tool](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)
  - Web browser



-----



## How to Configure in WIZ-IP20 Web server



### Step 1: Setup the S2E to an IP in the same range as the PC

After connecting the power and Ethernet cables to the WIZ-IP20, run the Configuration Tool you downloaded from the 'Software' section above. Then, click the buttons in the order shown in the picture below to set the IP range to the same as the user's PC.

<img src="/img/products/wiz750sr/webserver_config_1.png" width="600" /><br /><br />



### Step 2: Access the web server for configuration

Using a web browser (e.g., Chrome), connect to the web server at port **50003** of the S2E module address you have configured. (Ex> http://192.168.11.2:50003)

> **Note**: The web server is available only when the **Search ID** is not set. If a Search ID is set, clear it with the Configuration Tool or the [SP](./command-manual-en.md#sp) command and reboot the module.


<img src="/img/products/wiz750sr/webserver_config_2.png" width="600" /><br /><br />

                                                                                          

### Step 3: Exploring the Configuration Feature

(1) Get WIZ-IP20 information

|                                                                                               |
| :-------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_3.png" width="600" /> |
| Figure: **Click the "Get Settings" button to load the information from the WIZ-IP20**                                                        |

<br />
<br />
<br />
<br />

(2) Description of Fields

|                                                                                                         |
| :-----------------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_4.png" width="600" /> |
| Figure: **Device Name Field**                                                        |

<br />
<br />

|                                                                                                         |
| :-----------------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_5.png" width="600" /> |
| Figure: **Network Information Field for WIZ-IP20**                                                        |

<br />
<br />

|                                                                                                         |
| :-----------------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_6.png" width="600" /> |
| Figure: **Operation Mode and Port Field for WIZ-IP20**                                                        |

<br />
<br />

|                                                                                               |
| :-------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_7.png" width="600" /> |
| Figure: **UART Field for WIZ-IP20**                                                        |

<br />
<br />
<br />
<br />
(3) Set WIZ-IP20 information

|                                                                                                |
| :--------------------------------------------------------------------------------------------: |
| <img src="/img/products/wiz750sr/webserver_config_8.png" width="600" /> |
| Figure: **Click "Set Settings" and save the updated information for the WIZ-IP20**                                                        |
