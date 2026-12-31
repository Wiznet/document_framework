---
id: command-manual-kr
title: Command Manual-[KR]
date: 2022-06-09
---

<style>{`
.markdown h4 { font-size: 1.3rem; margin-top: 2.5rem; padding-top: 0.75rem; border-top: 1px solid var(--ifm-color-emphasis-300); }
.markdown h4 + table { display: table; table-layout: fixed; }
.markdown h4 + table tr > :first-child { width: 14rem; text-align: left; font-weight: 600; }
.markdown h4 + table tr > :last-child { text-align: left; }
.markdown h4 + table th { background: var(--ifm-color-emphasis-100); }
.markdown table td { vertical-align: middle; }
@media (max-width: 600px) { .markdown h4 + table tr > :first-child { width: 7.5rem; } }
`}</style>

## W55RP20-2S2E 커맨드 모드 개요

W55RP20-2S2E는 제품 설정과 제어를 위한 다양한 명령어를 제공합니다. 각 명령어는 **2바이트 알파벳 문자열로 구성되며 모두 대문자**입니다. 사용자는 이러한 명령어를 사용하여 직렬 장치나 주 MCU에 스크립트를 추가하거나 네트워크를 통해 W55RP20-2S2E 모듈을 제어하기 위한 프로그램을 만들 수 있습니다. **Configuration tool** 또한 디바이스를 검색 및 세팅시 동일한 커맨드를 사용합니다.

각 명령어는 매개변수에 따라 읽기/쓰기 작업을 수행할 수 있으며 읽기 전용 명령어도 있습니다. 예를 들어, MAC 주소를 확인하기 위한 **MC** 명령과 펌웨어를 확인하기 위한 **VR** 명령이 동일합니다.

명령어 입력 및 직렬 포트 장치의 명령 모드 전환은 **데이터 UART 포트**를 사용하여 수행됩니다. **디버그 UART** 포트는 명령어 입력이나 작동을 지원하지 않습니다.

직렬 및 이더넷 네트워크를 통해 제품 설정을 위한 명령어로 동일한 2바이트 문자열을 사용하지만, 송신 프레임 형식에는 차이가 있습니다. 따라서 이 문서에서는 모든 명령어와 각 송신 방법 및 프레임 형식에 대한 설명 및 가이드를 다룹니다.

다른 명령 모드는 다음과 같습니다.

- [**시리얼 커맨드 모드로 디바이스 제어**](#시리얼-커맨드를-사용한-디바이스-제어)
- [**이더넷 네트워크를 통한 디바이스 제어**](#이더넷-네트워크를-통한-디바이스-제어)

### 용어

| 용어 | 설명 |
| :---: | --- |
| CR | 캐리지 리턴, 커서를 맨 왼쪽(시작) 위치로 이동합니다. ('\\r', 0x0D) |
| LF | 라인 피드, 커서를 아래의 새 줄로 이동합니다. ('\\n', 0x0A) |
| N | 명령어 개수 |
| RW | Read / Write |
| RO | Read only |
| WO | Write only |

## 명령 집합 사용

### 시리얼 커맨드를 사용한 디바이스 제어

아래 두 가지 방법 중 하나를 사용하여 시리얼 명령 모드로 들어갈 수 있습니다.

**1. HW_TRIG 핀을 사용하여 시리얼 커맨드 모드로 진입**

- W55RP20-2S2E의 HW_TRIG 핀을 사용하여 커맨드 모드로 진입합니다.
- 전원이 켜질 때 핀 상태를 확인하여 커맨드 모드로 진입합니다. 재부팅할 때에도 이 핀으로 다시 커맨드 모드에 진입할 수 있습니다.
- HW_TRIG 핀은 풀업 상태여야 하며, Low일 때 동작합니다.

| 단계 | 설명 |
| :---: | --- |
| 1 | HW_TRIG 핀을 Low로 설정합니다. |
| 2 | 디바이스를 리셋 시키거나 디바이스를 재가동합니다.<br/>디바이스의 Serial debug가 활성화 되어있다면 시리얼 커맨드 모드 진입시 아래와 같은 메시지가 디버그 포트로 출력됩니다.<br/>`> SEG:AT Mode` |
| 3 | 시리얼 포트(데이터 UART 포트)로 설정할 커맨드와 파라미터를 입력합니다. |
| 4 | 시리얼 커맨드 모드를 종료하려면 [EX](#ex)[CR][LF] 명령어를 사용합니다.<br/>디바이스의 Serial debug가 활성화 되어있다면 시리얼 커맨드 모드 종료시 아래와 같은 메시지가 디버그 포트로 출력됩니다.<br/>`> SEG:GW Mode` |

**2. command mode switch code를 사용한 커맨드 모드 진입**

- 출고 세팅은 command mode switch code가 활성화 되어있고 코드는 HEX로 [2B][2B][2B]가 기본으로 설정되어있습니다. 유저가 Config-tool에서 다른 코드로 변경 가능합니다.
- HEX [2B][2B][2B]는 ascii +++ 이므로 문자열로 +++ 입력하셔도 진입 가능합니다.

| 단계 | 설명 |
| :---: | --- |
| 1 | 시리얼 포트로 command mode switch code를 입력합니다.<br/>디바이스의 Serial debug가 활성화 되어있다면 시리얼 커맨드 모드 진입시 아래와 같은 메시지가 디버그 포트로 출력됩니다.<br/>`> SEG:AT Mode` |
| 2 | 시리얼 포트(데이터 UART 포트)로 설정할 커맨드와 파라미터를 입력합니다. |
| 3 | 시리얼 커맨드 모드를 종료하려면 [EX](#ex)[CR][LF] 명령어를 사용합니다.<br/>디바이스의 Serial debug가 활성화 되어있다면 시리얼 커맨드 모드 종료시 아래와 같은 메시지가 디버그 포트로 출력됩니다.<br/>`> SEG:GW Mode` |

**command mode switch code를 사용하여 커맨드 모드 진입시 주의사항**

1. 'command mode switch code'의 시작과 끝에 **최소 500ms**의 시간 간격이 있어야 전환 코드로 인식할 수 있습니다.
2. ‘3-byte command mode switch code’의 각 바이트 사이 입력 시간은 **500ms 미만**이어야 합니다.<br/>예시) command mode switch code가 [2B][2B][2B] 일 때, [2B]와 [2B]의 사이는 **500ms 미만**
3. 'command mode switch code' 끝에 CR 또는 LF를 추가하지 않습니다. (반대로 모드 전환 후 커맨드 명령은 CR 또는 LF로 끝나야 합니다.)
4. 'command mode switch code' 시작과 끝 시간 간격과 ‘3-byte command mode switch code’ 사이 입력 시간은 데이터 패킹 옵션의 타이머 값이 설정되어 있다면 해당 값으로 변경됩니다.

#### 시리얼 커맨드 프레임 형식

각 명령의 끝에 CR과 LF를 포함해야 합니다. 여러 명령을 동시에 입력하는 경우 각 명령의 끝에 CR과 LF를 포함해야 합니다.

##### 시리얼 커맨드를 입력하여 디바이스의 응답을 받는 경우

```text
[2-bytes Command Code] [CR] [LF]
```

- 매개 변수 없이 명령을 입력합니다.
- 명령과 관련된 응답이 반환됩니다.

##### 시리얼 커맨드를 입력하여 디바이스의 세팅을 변경할 경우

```text
[2-bytes Command Code] [Parameters] [CR] [LF]
```

- 설정하려는 명령과 매개변수를 입력합니다.
- 특별한 응답은 없으며 명령과 관련된 필드 값이 즉시 변경됩니다.
- 설정을 저장하려면 **[SV](#sv)** 명령을 사용해야 하며, IP 할당 방법이나 기타 초기 작업 변경을 변경하려면 **[RT](#rt)** 명령을 사용해야 합니다.

\* 참고: **[EC](#ec)** 명령을 통해 UART 명령의 에코백을 확인할 수 있습니다.

### 이더넷 네트워크를 통한 디바이스 제어

이더넷 커맨드를 사용하기 위해서는 사용자가 UDP 또는 TCP 클라이언트를 사용해야 합니다.

**명령 전송을 위한 네트워크 정보:** **UDP/TCP 서버 : 50001** (사용자는 UDP/TCP 클라이언트를 통해 장치로 명령을 전송해야 합니다.)

#### 이더넷 커맨드 프레임 형식

이더넷을 통해 W55RP20-2S2E를 제어할 때는 명령 코드를 보내기 전에 두 가지 추가 명령이 필요합니다. 다른 모든 설정과 조작은 데이터 포트를 통해 시리얼 명령 코드를 전송할 때와 동일합니다.

두 가지 추가 명령은 **MA**와 **PW**입니다.

- **\[MA\] command**
  - 이 필드에는 **제품의 MAC 주소**가 표시됩니다.
  - TCP와 UDP의 경우 모두 2바이트 MA 명령 뒤에 6바이트 MAC 주소를 포함해야 합니다.
  - 사용자가 UDP를 통해 Get Request만 브로드캐스트하려는 경우, 관련 필드 값을 브로드캐스트 MAC 주소(FF:FF:FF:FF:FF:FF)로 설정할 수 있습니다. 사용자는 여러 피어로부터 응답을 받을 수 있습니다. 설정 도구의 검색 기능은 다음과 같이 구현됩니다.
  - 데이터는 브로드캐스트 IP 주소 255.255.255.255로 전송되며, 동일한 네트워크에 있는 모든 피어에게 데이터를 전송할 수 있습니다.
- **\[PW\] command**
  - Hex 0x20은 공백을 의미하는 ASCII 코드입니다.

##### Get Request

**When sending a single command**

```text
MA [MAC] [CR] [LF] PW [Search ID] [CR] [LF] [Command] [CR] [LF]
```

**When sending multiple commands**

```text
MA [MAC] [CR] [LF] PW [Search ID] [CR] [LF] ([Command] [CR] [LF]) * Number of commands
```

- The response for ‘get request’ will have the identical format as ‘request’ but include the parameter.

##### Set Request

**When sending a single command**

```text
MA [MAC] [CR] [LF] PW [Search ID] [CR] [LF] [Command] [Parameters] [CR] [LF]
```

**When sending multiple commands**

```text
MA [MAC] [CR] [LF] PW [Search ID] [CR] [LF] ([Command] [Parameters] [CR] [LF]) * Number of commands
```

- For ‘Set Request’, there is no additional response needed for changing the product setting. Only the MA and PW lines are returned.
- If users want to check the modified setting, send the command without parameter at the end of the ‘Set Request frame’; in form of Set + Get Request.

#### Ethernet Command Examples

##### Example \#1: UDP Get Command Frame

- When requesting MAC and local IP from multiple devices via UDP
- Search ID is not used

**Request from User**

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [FF FF FF FF FF FF] [CR] [LF]` | `4D 41 FF FF FF FF FF FF 0D 0A` |
| `PW [ ] [CR] [LF]` | `50 57 20 0D 0A` |
| `MC [CR] [LF]` | `4D 43 0D 0A` |
| `LI [CR] [LF]` | `4C 49 0D 0A` |

**Response by W55RP20-2S2E** (The response for ‘Get Request’ has the same form as ‘Set Request’.)

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [00 08 DC 00 00 11] [CR] [LF]` | `4D 41 00 08 DC 00 00 11 0D 0A` |
| `PW [ ] [CR] [LF]` | `50 57 20 0D 0A` |
| `MC [00:08:DC:00:00:11] [CR] [LF]` | `4D 43 30 30 3A 30 38 3A 44 43 3A 30 30 3A 30 30 3A 31 31 0D 0A` |
| `LI [192.168.11.2] [CR] [LF]` | `4C 49 31 39 32 2E 31 36 38 2E 31 31 2E 32 0D 0A` |

##### Example \#2: TCP Get Command Frame

- When requesting the local IP of the device, which MAC address is 00:08:DC:00:00:11, via TCP
- Search ID is not used

**Request from User**

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [00 08 DC 00 00 11] [CR] [LF]` | `4D 41 00 08 DC 00 00 11 0D 0A` |
| `PW [ ] [CR] [LF]` | `50 57 20 0D 0A` |
| `LI [CR] [LF]` | `4C 49 0D 0A` |

**Response by W55RP20-2S2E**

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [00 08 DC 00 00 11] [CR] [LF]` | `4D 41 00 08 DC 00 00 11 0D 0A` |
| `PW [ ] [CR] [LF]` | `50 57 20 0D 0A` |
| `LI [192.168.11.2] [CR] [LF]` | `4C 49 31 39 32 2E 31 36 38 2E 31 31 2E 32 0D 0A` |

##### Example \#3: TCP Set Command Frame

- When requesting the local IP of the device, which MAC address is 00:08:DC:00:00:11, via TCP
- If the Search ID is set to HELLO
- Or if user wishes to change the local IP to 192.168.11.5

**Request from User**

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [00 08 DC 00 00 11] [CR] [LF]` | `4D 41 00 08 DC 00 00 11 0D 0A` |
| `PW [HELLO] [CR] [LF]` | `50 57 48 45 4C 4C 4F 0D 0A` |
| `LI [192.168.11.5] [CR] [LF]` | `4C 49 31 39 32 2E 31 36 38 2E 31 31 2E 35 0D 0A` |

**Response by W55RP20-2S2E**

| Command Frame | Hex code version of Command Frame |
| --- | --- |
| `MA [00 08 DC 00 00 11] [CR] [LF]` | `4D 41 00 08 DC 00 00 11 0D 0A` |
| `PW [HELLO] [CR] [LF]` | `50 57 48 45 4C 4C 4F 0D 0A` |

**When modifying the IP address format, '.'(dot, 0x2E) must be included such as the '192.168.11.5'.** (IPv4 address forms like IP address, Gateway address, subnet mask, DNS server address, or Remote IP address.)

## Command list

- The Set command setting the applicable value will operate if the parameter is included when entering the command.
- The Get command reading the applicable value will operate if only the command is entered.
- If the ‘Read only’ sign does not appear, it means the command supports both Get / Set.
- Write only command is for controlling the product without the parameter. (Save setting, reboot, switch mode, factory reset and Etc.)
- There is a basic command list and an expanded command list.
  - WIZ107SR / WIZ108SR sync command list, excluding \[UN\], \[UI\] command
  - WIZ750SR / WIZ750SR-1xx / WIZ750SR-12x sync command list, including \[UN\], \[UI\] command
  - WIZ510SSL sync command list, including \[UN\], \[UI\] command
  - W55RP20-2S2E exclusive command list
- Settings like IP allocation settings or DNS operation settings via command mode (When the remote peer address is changed from IP address to domain) require ‘module reboot’ via **[RT](#rt)** command after the settings are saved via **[SV](#sv)** command.

### Basic Commands

<table>
<thead>
<tr><th>Category</th><th align="center">Command</th><th>Description</th><th align="center">Type</th></tr>
</thead>
<tbody>
<tr><td rowSpan="6">Device Information</td><td align="center"><a href="#mc">MC</a></td><td>MAC address</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#vr">VR</a></td><td>Firmware version</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#mn">MN</a></td><td>Product name</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#st">ST</a></td><td>Operation status</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#un">UN</a></td><td>UART interface(str)</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#ui">UI</a></td><td>UART interface(code)</td><td align="center">RO</td></tr>
<tr><td rowSpan="9">Network Settings</td><td align="center"><a href="#op">OP</a></td><td>Network operation mode</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#im">IM</a></td><td>IP address allocation method (static/DHCP)</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#li">LI</a></td><td>Local IP address</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#sm">SM</a></td><td>Subnet mask</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#gw">GW</a></td><td>Gateway address</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ds">DS</a></td><td>DNS server address</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#lp">LP</a></td><td>Local port number</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#rh">RH</a></td><td>Remote host IP address / Domain</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#rp">RP</a></td><td>Remote host port number</td><td align="center">RW</td></tr>
<tr><td rowSpan="6">Data UART Settings</td><td align="center"><a href="#br">BR</a></td><td>UART Baud rate</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#db">DB</a></td><td>UART Data bit</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#pr">PR</a></td><td>UART Parity bit</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#sb">SB</a></td><td>UART Stop bit</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#fl">FL</a></td><td>UART Flow control</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ec">EC</a></td><td>UART Echoback enable</td><td align="center">RW</td></tr>
<tr><td rowSpan="3">Serial Data Packing Options</td><td align="center"><a href="#pt">PT</a></td><td>Time delimiter</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ps">PS</a></td><td>Size delimiter</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#pd">PD</a></td><td>Char delimiter</td><td align="center">RW</td></tr>
<tr><td rowSpan="14">Options</td><td align="center"><a href="#it">IT</a></td><td>Inactivity timer value</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#tr">TR</a></td><td>TCP Retransmission Retry Count</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ri">RI</a></td><td>TCP Reconnection interval (TCP client only)</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#sd">SD</a></td><td>String to be sent to the serial port upon TCP connection</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#dd">DD</a></td><td>String to be sent to the serial port upon TCP disconnection</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#se">SE</a></td><td>String to be sent over Ethernet upon TCP connection</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#cp">CP</a></td><td>Connection password enable (TCP server only)</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#np">NP</a></td><td>Connection password (TCP server only)</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#sp">SP</a></td><td>Search ID code</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#dg">DG</a></td><td>Serial debug message enable</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ka">KA</a></td><td>TCP Keep-alive enable</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ki">KI</a></td><td>TCP Keep-alive initial interval</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ke">KE</a></td><td>TCP Keep-alive retry interval</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#so">SO</a></td><td>SSL receive timeout</td><td align="center">RW</td></tr>
<tr><td rowSpan="1">Modbus Settings</td><td align="center"><a href="#po">PO</a></td><td>Select Modbus protocol type (None / RTU / ASCII)</td><td align="center">RW</td></tr>
<tr><td rowSpan="9">MQTT Settings</td><td align="center"><a href="#qu">QU</a></td><td>MQTT user name</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#qp">QP</a></td><td>MQTT password</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#qc">QC</a></td><td>MQTT client ID</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#qk">QK</a></td><td>MQTT Keep-alive</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#pu">PU</a></td><td>MQTT publish topic</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#u0">U0</a></td><td>MQTT subscribe topic 1</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#u1">U1</a></td><td>MQTT subscribe topic 2</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#u2">U2</a></td><td>MQTT subscribe topic 3</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#qo">QO</a></td><td>MQTT QoS level</td><td align="center">RW</td></tr>
<tr><td rowSpan="5">Certificate Settings</td><td align="center"><a href="#rc">RC</a></td><td>Root CA verify option</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ce">CE</a></td><td>Client certificate enable</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#oc">OC</a></td><td>Root CA</td><td align="center">WO</td></tr>
<tr><td align="center"><a href="#lc">LC</a></td><td>Client certificate</td><td align="center">WO</td></tr>
<tr><td align="center"><a href="#pk">PK</a></td><td>Private key</td><td align="center">WO</td></tr>
<tr><td rowSpan="2">Command Mode Switch Settings</td><td align="center"><a href="#te">TE</a></td><td>Command mode switch code enable</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#ss">SS</a></td><td>Command mode switch code (3-bytes Hex)</td><td align="center">RW</td></tr>
<tr><td rowSpan="4">Device Control</td><td align="center"><a href="#ex">EX</a></td><td>Command mode exit (switch to data transfer mode)</td><td align="center">WO</td></tr>
<tr><td align="center"><a href="#sv">SV</a></td><td>Save device setting</td><td align="center">WO</td></tr>
<tr><td align="center"><a href="#rt">RT</a></td><td>Device reboot</td><td align="center">WO</td></tr>
<tr><td align="center"><a href="#fr">FR</a></td><td>Device factory reset</td><td align="center">WO</td></tr>
</tbody>
</table>

### Extended Commands

<table>
<thead>
<tr><th>Category</th><th align="center">Command</th><th>Description</th><th align="center">Type</th></tr>
</thead>
<tbody>
<tr><td rowSpan="3">Status I/O</td><td align="center"><a href="#sc">SC</a></td><td>Status pin S0 &amp; S1 operation mode setting</td><td align="center">RW</td></tr>
<tr><td align="center"><a href="#s0">S0</a></td><td>Status of pin S0 (PHY link)</td><td align="center">RO</td></tr>
<tr><td align="center"><a href="#s1">S1</a></td><td>Status of pin S1 (TCP connect)</td><td align="center">RO</td></tr>
</tbody>
</table>

## Command Descriptions

- **Get**: command without parameter
- **Set**: command with parameter

### Device Information

#### MC

| Format | `MC[CR][LF]` |
| --- | --- |
| Meaning | Check product’s MAC address |
| Command Type | Read only |
| Return Type | String |
| Return Value | MAC address with colons(:) |
| Response (Get) | In ASCII: `MC00:08:DC:00:00:01\r\n` |

#### VR

| Format | `VR[CR][LF]` |
| --- | --- |
| Meaning | Check the product’s firmware version |
| Command Type | Read only |
| Return Type | String |
| Return Value | Firmware version with dots(.)<br/>⇒ Major version number . Minor version number . Maintenance version number |
| Response (Get) | In ASCII: `VR1.0.0\r\n` |

#### MN

| Format | `MN[CR][LF]` |
| --- | --- |
| Meaning | Check the product name |
| Command Type | Read only |
| Return Type | String |
| Return Value | Device model name<br/>⇒ Default: W55RP20-S2E-2CH |
| Response (Get) | In ASCII: `MNW55RP20-S2E-2CH\r\n` |

#### ST

| Format | `ST[CR][LF]` |
| --- | --- |
| Meaning | Check the product operation status |
| Command Type | Read only |
| Return Type | String |
| Response (Get) | In ASCII: `STATMODE\r\n` |

| Status | Description |
| :---: | --- |
| BOOT | Boot mode; Users can update the product setting and firmware. |
| OPEN | Status before TCP connection is successful. |
| CONNECT | Status after TCP connection is successful. |
| UPGRADE | Status during firmware update or DHCP IP allocation. |
| ATMODE | Serial AT command mode status. |
| UDP | Status during UDP mode operation. |

#### UN

| Format | `UN[CR][LF]` |
| --- | --- |
| Meaning | Check product’s UART Interface |
| Command Type | Read only |
| Return Type | String |
| Response (Get) | In ASCII: `UNTTL/RS-232\r\n` |

| UART interface | Description |
| :---: | --- |
| TTL/RS-232 | Device supports UART input/output of RS-232C or TTL signals. |
| RS-422 | Device supports UART input/output of RS-422 signals. |
| RS-485 | Device supports UART input/output of RS-485 signals. |

#### UI

| Format | `UI[CR][LF]` |
| --- | --- |
| Meaning | Check product’s UART Interface |
| Command Type | Read only |
| Return Type | String |
| Response (Get) | In ASCII: `UI0\r\n` |

| Return value | Description | Remarks |
| :---: | --- | --- |
| 0 | Device supports UART input/output of RS-232 or TTL signals. | RS-232/TTL |
| 1 | Device supports UART input/output of RS-422 signals. | RS-422 |
| 2 | Device supports UART input/output of RS-485 signals. | RS-485 |
| 3 | Device supports UART input/output of RS-485 signals. | RS-485, when **[FL](#fl)** is 4 (RTS inverted) |

### Network Settings

#### OP

| Format | `OP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s network operation mode |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 6) |
| Response (Get) | In ASCII: `OP0\r\n` |
| Response (Set) | No response<br/>Change the network operation mode |

| Parameter / Return value | Meaning | Remarks |
| :---: | --- | --- |
| 0 | TCP client mode | - |
| 1 | TCP server mode | - |
| 2 | TCP mixed mode | TCP server / client mixed mode |
| 3 | UDP mode | UDP unicast, broadcast, response, and multicast (224.0.0.0–239.255.255.255) supported |
| 4 | SSL TCP client mode | - |
| 5 | MQTT client mode | - |
| 6 | MQTTS client mode | - |

#### IM

| Format | `IM<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s IP address allocation method |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `IM0\r\n` |
| Response (Set) | No response<br/>Change product’s IP address allocation method |

| Parameter / Return value | Meaning | Remarks |
| :---: | --- | --- |
| 0 | Static | - |
| 1 | DHCP | Obtain an IP address automatically |

#### LI

| Format | `LI<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product's IP address |
| Command Type | Read / Write |
| Parameter / Return Type | String of IPv4 address form (including dot) |
| Parameter / Return Value | Example: `192.168.11.2` |
| Response (Get) | In ASCII: `LI192.168.11.2\r\n` |
| Response (Set) | No response<br/>Change product’s IP address |

#### SM

| Format | `SM<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s subnet mask |
| Command Type | Read / Write |
| Parameter / Return Type | String of IPv4 address form (including dot) |
| Parameter / Return Value | Example: `255.255.255.0` |
| Response (Get) | In ASCII: `SM255.255.255.0\r\n` |
| Response (Set) | No response<br/>Change product’s subnet mask |

#### GW

| Format | `GW<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s gateway address |
| Command Type | Read / Write |
| Parameter / Return Type | String of IPv4 address form (including dot) |
| Parameter / Return Value | Example: `192.168.11.1` |
| Response (Get) | In ASCII: `GW192.168.11.1\r\n` |
| Response (Set) | No response<br/>Change product’s gateway address |

#### DS

| Format | `DS<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s DNS address |
| Command Type | Read / Write |
| Parameter / Return Type | String of IPv4 address form (including dot) |
| Parameter / Return Value | Example: `8.8.8.8` |
| Response (Get) | In ASCII: `DS8.8.8.8\r\n` |
| Response (Set) | No response<br/>Change Product’s DNS |

Google Public DNS (IPv4): 8.8.8.8, 8.8.4.4

#### LP

| Format | `LP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s port number |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | Example: `5000` |
| Response (Get) | In ASCII: `LP5000\r\n` |
| Response (Set) | No response<br/>Change product’s port number |

#### RH

| Format | `RH<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s remote host IP address / Domain name |
| Command Type | Read / Write |
| Parameter / Return Type | String of IPv4 address form (including dot) or Domain string |
| Parameter / Return Value | Example: `192.168.11.3` |
| Response (Get) | In ASCII: `RH192.168.11.3\r\n` |
| Response (Set) | No response<br/>Change product’s remote host IP address |

#### RP

| Format | `RP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Product’s remote host port number |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | Example: `5000` |
| Response (Get) | In ASCII: `RP5000\r\n` |
| Response (Set) | No response<br/>Change product’s remote host port number |

### Data UART Settings

#### BR

| Format | `BR<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Baud rate of serial interface (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 19) |
| Response (Get) | In ASCII: `BR12\r\n` |
| Response (Set) | No response<br/>Change baud rate of serial interface |

| Parameter / Return value | Baud rate |
| :---: | --- |
| 0 | 300 |
| 1 | 600 |
| 2 | 1200 |
| 3 | 1800 |
| 4 | 2400 |
| 5 | 4800 |
| 6 | 9600 |
| 7 | 14400 |
| 8 | 19200 |
| 9 | 28800 |
| 10 | 38400 |
| 11 | 57600 |
| 12 | 115200 |
| 13 | 230400 |
| 14 | 460800 |
| 15 | 921600 |
| 16 | 1000000 |
| 17 | 2000000 |
| 18 | 4000000 |
| 19 | 8000000 |

#### DB

| Format | `DB<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Data bit of serial interface (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `DB1\r\n` |
| Response (Set) | No response<br/>Change data bit of serial interface |

| Parameter / Return value | Data bit |
| :---: | --- |
| 0 | 7-bit |
| 1 | 8-bit |

#### PR

| Format | `PR<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Parity bit of serial interface (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 2) |
| Response (Get) | In ASCII: `PR0\r\n` |
| Response (Set) | No response<br/>Change parity bit of serial interface |

| Parameter / Return value | Parity bit |
| :---: | --- |
| 0 | NONE |
| 1 | ODD |
| 2 | EVEN |

#### SB

| Format | `SB<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Stop bit of serial interface (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `SB0\r\n` |
| Response (Set) | No response<br/>Change stop bit of serial interface |

| Parameter / Return value | Stop bit |
| :---: | --- |
| 0 | 1-bit |
| 1 | 2-bit |

#### FL

| Format | `FL<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Flow control of serial interface (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 4) |
| Response (Get) | In ASCII: `FL0\r\n` |
| Response (Set) | No response<br/>Change flow control of serial interface |

| Parameter / Return value | Flow control | Remarks |
| :---: | --- | --- |
| 0 | NONE | - |
| 1 | XON/XOFF | Software flow control (RS-232/TTL only) |
| 2 | RTS/CTS | Hardware flow control (RS-232/TTL only) |
| 3 | RTS on TX | RS-485 direction control using the RTS pin |
| 4 | RTS on TX(invert) | RS-485 direction control using the RTS pin (inverted) |

When 3 or 4 is saved with **[SV](#sv)** and the device is rebooted with **[RT](#rt)**, the data UART operates as RS-485.

On the RS-422/485 interface, 1 and 2 are not available and are stored as 0 (NONE).

#### EC

| Format | `EC<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | UART Echoback function enable (data UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Parameter / Return Value | 0: Not used(Disabled)<br/>1: Used(Enabled) |
| Response (Get) | In ASCII: `EC0\r\n` |
| Response (Set) | No response<br/>Change whether UART echoback function enabled or not. |

If this option is enabled, the received serial data becomes Echoback via serial port (data UART).

This function can be used to check what the user enters via serial command mode.

### Serial Data Packing Options

#### PT

| Format | `PT<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Data packing of serial interface (data UART) – Time delimiter |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | 0: Not used<br/>1 ~ 65535: Data packing time (unit: millisecond) |
| Response (Get) | In ASCII: `PT0\r\n` |
| Response (Set) | None<br/>Change the time delimiter value of serial data packing |

The received serial data is collected until the designated time is lapsed and will be sent all together via Ethernet. This time starts counting when receiving the serial data stop, and if additional serial data is received before the designated time is lapsed, the count restarts.

#### PS

| Format | `PS<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Data packing of serial interface (data UART) – Data size delimiter |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 2048) |
| Parameter / Return Value | 0: Not used<br/>1 ~ 2048: Data packing size (unit: byte) |
| Response (Get) | In ASCII: `PS0\r\n` |
| Response (Set) | None<br/>Change the data size of serial data packing |

The received serial data is collected until the designated data length is reached and will be sent all together via Ethernet.

#### PD

| Format | `PD<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Data packing of serial interface (data UART) - designated character delimiter |
| Command Type | Read / Write |
| Parameter / Return Type | 1-byte Character (Hex only) |
| Parameter / Return Value | 00: Not used<br/>Other: Designated character |
| Response (Get) | In ASCII: `PD00\r\n` |
| Response (Set) | None<br/>Change designated character delimiter of serial data packing |

The designated character is included in the data sent via Ethernet.

The received serial data is collected until the designated character is received and will be sent all together via Ethernet.

### Options

#### IT

| Format | `IT<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Inactivity timer value for TCP connection close when there is no data exchange |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | 0: Not used<br/>1 ~ 65535: Inactivity timer value (unit: second) |
| Response (Get) | In ASCII: `IT0\r\n` |
| Response (Set) | No response<br/>Change inactivity timer value |

If the timer is active, the TCP connection closes when there is no data exchange.

The timer restarts when there is an Ethernet data exchange before reaching entered inactivity timer value.

#### TR

| Format | `TR<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | TCP Retransmission Retry Count |
| Command Type | Read / Write |
| Parameter / Return Type | Number (1 ~ 255) |
| Parameter / Return Value | 1 ~ 255: Retry count (Default: 8) |
| Response (Get) | In ASCII: `TR8\r\n` (Returns the current retry count) |
| Response (Set) | No response<br/>Changes the TCP retransmission retry count. |

This command sets the maximum number of retransmission attempts for a TCP packet. If the device does not receive an acknowledgment (ACK) from the remote host, it will retry sending the packet up to the specified count. Increasing this value can help maintain connections in unstable or high-latency network environments.

#### CP

| Format | `CP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | TCP connection password enable (TCP server mode only) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Parameter / Return Value | 0: Not used(Disabled)<br/>1: Used(Enabled) |
| Response (Get) | In ASCII: `CP0\r\n` |
| Response (Set) | No response<br/>Change whether TCP connection password enabled or not. |

This option is only when the product is operating as **TCP server**.

If this option is active, the TCP client wishing to connect to the device must send first the TCP connection password and confirmation for actual data to be transmitted.

#### NP

| Format | `NP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | TCP connection password (TCP server mode only) |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 8-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `NP\r\n` |
| Response (Set) | No response<br/>Change TCP connection password |

This option is applicable only when product is operating as **TCP server**.

The password can be maximum of 8 characters.

#### SP

| Format | `SP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Search identification code |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 8-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `SP\r\n` |
| Response (Set) | No response<br/>Change search ID code |

If this option is active, only the products with matching ID are found via product search by configuration tool.

Search ID code can be maximum of 8 characters.

#### DG

| Format | `DG<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Serial debug message enable (debug UART) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Parameter / Return Value | 0: Not used(Disabled)<br/>1: Used(Enabled) |
| Response (Get) | In ASCII: `DG1\r\n` |
| Response (Set) | No response<br/>Change whether serial debug message enabled or not. |

If this option is active, the product setting or error message will output via Debug UART port.

#### KA

| Format | `KA<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Keep-alive packet transmit enable for checking TCP connection established |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Parameter / Return Value | 0: Not used(Disabled)<br/>1: Used(Enabled) |
| Response (Get) | In ASCII: `KA1\r\n` |
| Response (Set) | No response<br/>Change whether keep-alive packet transmit enabled or not. |

If this option is active, the keep-alive packet is sent to the TCP connection peer according to the designated interval([KI](#ki) / [KE](#ke)).

If there is no response from the peer, the TCP connection will close and the socket will initialize (socket open).

#### KI

| Format | `KI<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Initial TCP keep-alive packet transmission interval value |
| Command Type | Read / Write |
| Parameter / Return Type | Number (1 ~ 65535) |
| Parameter / Return Value | 1 ~ 65535: Initial Keep-alive packet transmission interval (unit: millisecond) |
| Response (Get) | In ASCII: `KI7000\r\n` |
| Response (Set) | No response<br/>Change initial keep-alive packet transmission interval value |

The keep-alive packet is sent to the TCP connection peer according to the designated packet transmission interval.

Keep-alive packet transmission becomes active only when at least one Ethernet data transmission has been made.

Setting this value to 0 does not turn keep-alive off. To turn it off, use `KA0` (see **[KA](#ka)**).

#### KE

| Format | `KE<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | TCP Keep-alive packet transmission retry interval value |
| Command Type | Read / Write |
| Parameter / Return Type | Number (1 ~ 65535) |
| Parameter / Return Value | 1 ~ 65535: Keep-alive packet transmission retry interval (unit: millisecond) |
| Response (Get) | In ASCII: `KE5000\r\n` |
| Response (Set) | No response<br/>Change keep-alive packet transmission retry interval value |

After the first keep-alive packet transmission is done, the next keep-alive packet is sent to the TCP connection peer according to the designated packet transmission interval.

Keep-alive packet transmission becomes active only when at least one Ethernet data transmission has been made.

Setting this value to 0 does not turn keep-alive off. To turn it off, use `KA0` (see **[KA](#ka)**).

#### SO

| Format | `SO<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL receive timeout value for SSL connection close |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 60000) |
| Parameter / Return Value | 0: Internally set to 2000 ms<br/>1 ~ 60000: SSL receive timeout (unit: millisecond) |
| Response (Get) | In ASCII: `SO2000\r\n` |
| Response (Set) | No response<br/>Change SSL receive timeout value |

If the timeout is set, the SSL connection closes when SSL receive timeout over.

#### RI

| Format | `RI<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | TCP client reconnection interval value (TCP client only) |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | 0: Not used<br/>1 ~ 65535: TCP client reconnection interval (unit: millisecond) |
| Response (Get) | In ASCII: `RI3000\r\n` |
| Response (Set) | No response<br/>Change TCP client reconnection interval value |

If the TCP connection between the server is not successful during TCP client mode, the interval value between the next connection attempt is set.

#### SD

| Format | `SD<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | String to be sent to the serial port upon TCP connection (Connect message) |
| Command Type | Read / Write |
| Parameter / Return Type | String (max 30 characters) |
| Parameter / Return Value | Not set or empty: Not used<br/>Other: Designated character |
| Response (Get) | In ASCII: `SDconnect\r\n` |
| Response (Set) | No response<br/>Change the connect message to be sent via serial port on Ethernet connection |

A user-defined string to be sent to the serial interface when a TCP connection is established. It is not sent in UDP mode.

#### DD

| Format | `DD<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | String to be sent to the serial port upon TCP disconnection (Disconnect message) |
| Command Type | Read / Write |
| Parameter / Return Type | String (max 30 characters) |
| Parameter / Return Value | Not set or empty: Not used<br/>Other: Designated character |
| Response (Get) | In ASCII: `DDdisconnect\r\n` |
| Response (Set) | No response<br/>Change the disconnect message that will be sent to the serial port when the Ethernet connection is closed |

A user-defined string to be sent to the serial interface when a TCP connection is closed. It is not sent in UDP mode.

#### SE

| Format | `SE<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | String to be sent over Ethernet upon TCP connection (Connect message) |
| Command Type | Read / Write |
| Parameter / Return Type | String (max 30 characters) |
| Parameter / Return Value | Not set or empty: Not used<br/>Other: Designated character |
| Response (Get) | In ASCII: `SEconnect\r\n` |
| Response (Set) | No response<br/>Change the connect message to be sent over Ethernet on connection establishment |

A user-defined string to be sent over Ethernet when a TCP connection is established. It is not sent in UDP mode.

### Modbus Settings

#### PO

| Format | `PO<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Sets the Modbus protocol type when operating in TCP Server mode. |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 2) |
| Response (Get) | In ASCII: `PO0\r\n` |
| Response (Set) | No response<br/>Change Modbus option |

| Value | Description |
| :---: | --- |
| 0 | None |
| 1 | Modbus RTU |
| 2 | Modbus ASCII |

### MQTT Settings

#### QU

| Format | `QU<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT user name used in the broker authentication |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `QU\r\n` |
| Response (Set) | No response<br/>Change MQTT user name |

#### QP

| Format | `QP<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT password used in the broker authentication |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `QP\r\n` |
| Response (Set) | No response<br/>Change MQTT password |

#### QC

| Format | `QC<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT client ID connected to the broker |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `QC\r\n` |
| Response (Set) | No response<br/>Change MQTT client ID |

#### QK

| Format | `QK<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT Keep-alive time setting with the broker |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 65535) |
| Parameter / Return Value | Example: `0` |
| Response (Get) | In ASCII: `QK0\r\n` |
| Response (Set) | No response<br/>Change MQTT Keep-alive time |

The unit of input number is second(s)

#### PU

| Format | `PU<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT publish topic |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `PU\r\n` |
| Response (Set) | No response<br/>Change MQTT publish topic |

#### U0

| Format | `U0<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT subscribe topic 1 |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `U0\r\n` |
| Response (Set) | No response<br/>Change MQTT subscribe topic |

#### U1

| Format | `U1<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT subscribe topic 2 |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `U1\r\n` |
| Response (Set) | No response<br/>Change MQTT subscribe topic |

#### U2

| Format | `U2<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT subscribe topic 3 |
| Command Type | Read / Write |
| Parameter / Return Type | String (up to 127-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response (Get) | In ASCII: `U2\r\n` |
| Response (Set) | No response<br/>Change MQTT subscribe topic |

#### QO

| Format | `QO<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | MQTT QoS level |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 2) |
| Response (Get) | In ASCII: `QO0\r\n` |
| Response (Set) | No response<br/>Change MQTT QoS level |

| Return value | Meaning |
| :---: | --- |
| 0 | QoS0 |
| 1 | QoS1 |
| 2 | QoS2 |

### Certificate Settings

#### RC

| Format | `RC<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL client Root CA verify option |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 ~ 2) |
| Response (Get) | In ASCII: `RC0\r\n` |
| Response (Set) | No response<br/>Change SSL client Root CA verify option |

| Return value | Meaning |
| :---: | --- |
| 0 | Client Root CA verify none |
| 1 | Client Root CA verify optional |
| 2 | Client Root CA verify required |

#### CE

| Format | `CE<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL client certificate enable option |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `CE0\r\n` |
| Response (Set) | No response<br/>Change client certificate enable option |

| Return value | Meaning |
| :---: | --- |
| 0 | Client certificate disable |
| 1 | Client certificate enable |

#### OC

| Format | `OC[CR][LF]<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL client Root CA |
| Command Type | Write only |
| Parameter / Return Type | String (up to 2048-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response | `OC\r\n` (when successful)<br/>Change SSL client Root CA (saved immediately) |

Possible to also input the client Root CA using the file transfer function of the terminal program.

#### LC

| Format | `LC[CR][LF]<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL client certificate |
| Command Type | Write only |
| Parameter / Return Type | String (up to 2048-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response | `LC\r\n` (when successful)<br/>Change SSL client certificate (saved immediately) |

Possible to also input the client certificate using the file transfer function of the terminal program.

#### PK

| Format | `PK[CR][LF]<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | SSL private key |
| Command Type | Write only |
| Parameter / Return Type | String (up to 2048-bytes) |
| Parameter / Return Value | Default: None(null) |
| Response | `PK\r\n` (when successful)<br/>Change SSL private key (saved immediately) |

Possible to also input the private key using the file transfer function of the terminal program.

### Command Mode Switch Settings

#### TE

| Format | `TE<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Serial command mode switch code enable |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Parameter / Return Value | 0: Not used(Disabled)<br/>1: Used(Enabled) |
| Response (Get) | In ASCII: `TE1\r\n` |
| Response (Set) | No response<br/>Change whether command mode switch code enabled or not |

This function must be active in order to enter serial command mode via 3-byte command mode switch code.

#### SS

| Format | `SS<Parameter>[CR][LF]` |
| --- | --- |
| Meaning | Serial command mode switch code |
| Command Type | Read / Write |
| Parameter / Return Type | String (3-byte hex only) |
| Parameter / Return Value | Default: 0x2B 0x2B 0x2B |
| Response (Get) | In ASCII: `SS2B2B2B\r\n` |
| Response (Set) | No response<br/>Change command mode switch code |

The command mode switch code must be composed of 3-byte(3 characters) hex code.

### Device Control

#### EX

| Format | `EX[CR][LF]` |
| --- | --- |
| Meaning | Command mode exit |
| Command Type | Write only (control) |
| Parameter / Return | None |
| Response | No response<br/>Command mode exit and switch to data transmission mode |

While the serial debug message is being used, the following mode switch message will output via Data/Debug UART ports once the switch to data transmission mode is successful.

- Data UART: `SEG:GW Mode`
- Debug UART: `> SEG:GW Mode`

#### SV

| Format | `SV[CR][LF]` |
| --- | --- |
| Meaning | Save changed settings |
| Command Type | Write only (control) |
| Parameter / Return | None |
| Response | No response<br/>Save changed settings |

#### RT

| Format | `RT[CR][LF]` |
| --- | --- |
| Meaning | Device reboot |
| Command Type | Write only (control) |
| Parameter / Return | None |
| Response | No response<br/>All operations are closed and device reboot |

While the serial debug message is being used, the following message will output via data UART<br/>`REBOOT`

#### FR

| Format | `FR[CR][LF]` |
| --- | --- |
| Meaning | Device factory reset |
| Command Type | Write only (control) |
| Parameter / Return | None |
| Response | No response<br/>Reset to device factory default setting |

While the serial debug message is being used, the following message will output via data UART<br/>`REBOOT`

### Status I/O

#### SC

| Format | `SC<Parameter_0><Parameter_1>[CR][LF]` |
| --- | --- |
| Meaning | Set status I/O **[S0](#s0) and [S1](#s1)** operation mode |
| Command Type | Read / Write |
| Parameter / Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: (Connection Status) `SC00\r\n`<br/>In ASCII: (DTR / DSR) `SC11\r\n` |
| Response (Set) | No response<br/>Change status I/O pins operation mode |

**Parameter\_0** (upper byte)

| Parameter / Return value | Meaning | Remarks |
| :---: | --- | --- |
| 0 | PHY link status | Default, GP_10 |
| 1 | DTR | Data Terminal Ready, GP_8 (RS-232/TTL only) |

**Parameter\_1** (lower byte)

| Parameter / Return value | Meaning | Remarks |
| :---: | --- | --- |
| 0 | TCP connection status | Default, GP_11 |
| 1 | DSR | Data Set Ready, GP_9 (RS-232/TTL only) |

#### S0

| Format | `S0[CR][LF]` |
| --- | --- |
| Meaning | Status I/O pin **S0(GP\_10)** value |
| Command Type | Read only |
| Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `S00\r\n` |

| Return value | Meaning |
| :---: | --- |
| 0 | PHY link down |
| 1 | PHY link up |

S0 always returns the PHY link status, regardless of the **[SC](#sc)** setting.

#### S1

| Format | `S1[CR][LF]` |
| --- | --- |
| Meaning | Status I/O pin **S1(GP\_11)** value |
| Command Type | Read only |
| Return Type | Number (0 / 1) |
| Response (Get) | In ASCII: `S10\r\n` |

| Return value | Meaning |
| :---: | --- |
| 0 | TCP disconnected |
| 1 | TCP connection established |

S1 always returns the TCP connection status, regardless of the **[SC](#sc)** setting.
