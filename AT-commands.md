## AT

Execute command. Check health of the device

### Command

```
AT
```

### Response

```
OK
```

## AT+GMR

Check Version Information

### Command

```
AT+GMR
```

### Response

```
2.0
OK
```

## AT+STATE

Print all sx127x internal registers

### Command

```
AT+ STATE
```

### Response

```
0x01,0x02,0x04...
OK
```

## AT+RESET

Reset sx127x chip manually

### Command

```
AT+RESET
```

### Response

```
OK
```

## AT+DISPLAY?

Query display status. The command will return 1 if display enabled, 0 - otherwise.

### Command

```
AT+DISPLAY?
```

### Response

```
<status>
OK
```

### Parameters

 * **\<status\>** display status. 
   * 0 - disabled
   * 1 - enabled

## AT+DISPLAY

Some boards have display that can display lora-at status information. This display needs to be turned on. If power consumption is an issue, then display should be turned off.

### Command

```
AT+DISPLAY=<status>
```

### Response

```
OK
```

### Parameters

 * **\<status\>** display status. 
   * 0 - disable
   * 1 - enable

## AT+TIME?

Get current's device time. Boards typically don't have RTC clock and access to NTP server so current time needs to be provided externally. At least once after each reboot. AT+TIME? and AT+TIME commands can be used for that. The command will return 

### Command

```
AT+TIME?
```

### Response

```
<unix time>
OK
```

### Parameters

 * **\<unix time\>** currently configured on board time in the following format: yyyy-MM-dd HH:mm:ss

## AT+TIME

Set current time

### Command

```
AT+TIME=<unix time>
```

### Response

```
OK
```

### Parameters

 * **\<unix time\>** unix time in **milliseconds**. For example: 1703760413119

## AT+MINFREQ?

Get minimum supported frequency. Configured at compile time via ```idf.py menuconfig```

### Command

```
AT+MINFREQ?
```

### Response

```
<frequency>
OK
```

### Parameters

 * **\<frequency\>** frequency in hz

## AT+MAXFREQ?

Get maximum supported frequency. Configured at compile time via ```idf.py menuconfig```

### Command

```
AT+MAXFREQ?
```

### Response

```
<frequency>
OK
```

### Parameters

 * **\<frequency\>** frequency in hz

## AT+BLUETOOTH?

Get bluetooth configuration

### Command

```
AT+BLUETOOTH?
```

### Response

```
[Server: <server address>]
LoraAt: <esp address>
OK
```

### Parameters

 * **\<server address\>** returned only if connection to bluetooth server is configured
 * **\< esp address\>** bluetooth address of current ESP32 device

## AT+BLUETOOTH

Set bluetooth server address. The command will also trigger connection. Address is saved only on successful connection.

### Command

```
AT+BLUETOOTH=<server address>
```

### Response

```
OK
```

### Parameters

 * **\<server address\>** server's bluetooth address. If empty, then connection to bluetooth server is disabled

## AT+DSCONFIG

Configure deep sleep mode. This command will configure deep sleep mode. After inactivity_timeout millis device will go into deep sleep mode. After deep_sleep_period millis device will wake up, connect to bluetooth server (if configured) for any RX requests. If none, then it will go to sleep again. If there any, then it will start LoRa rx and periodically send frames to server. Going into deep sleep mode will automatically turn display off. If empty, then it will turn deep sleep mode OFF.

### Command

```
AT+DSCONFIG=<inactivity_timeout>,<deep_sleep_period>
```

### Response

```
OK
```

### Parameters

 * **\<inactivity_timeout\>** millis until device will go into deep sleep
 * **\<deep_sleep_period\>** millis device will spend in deep sleep

## AT+LORARX

Start LoRa RX in continuous mode. Stopped using ```AT+STOPRX``` command.

### Command

```
AT+LORARX=<frequency>,<bandwidth>,<spreading factor>,<coding rate>,<syncword>,<preamble length>,<gain>,<ldo>,<crc>,<explicit header>,<length>
```

### Response

```
OK
```

### Parameters

 * **\<frequency\>** frequency to start RX on. In hz
 * **\<bandwidth\>** LoRa bandwidth. In hz. Supported values: 7800, 10400, 15600, 20800, 31250, 41700, 62500, 125000, 250000, 500000
 * **\<spreading factor\>** LoRa spreading factor. Supported values: 6,7,8,9,10,11,12
 * **\<coding rate\>** LoRa coding rate. Supported values: 5,6,7,8. Used only when receiving in the ```implicit header``` mode
 * **\<syncword\>** LoRa syncword. 1 byte
 * **\<preamble length\>** LoRa preamble length. 2 bytes
 * **\<gain\>** LoRa gain. Supported values: 1,2,3,4,5,6,0. "0" is for automatic gain (AGC).
 * **\<ldo\>** Low Data Rate optimisation. Should be used only if transmitter is using it. "0" - auto, "1" - ON, "2" - OFF
 * **\<crc\>** Enable or disable CRC in the ```implicit header``` mode. "0" - disable. "1" - enable.
 * **\<explicit header\>** Controls ```implicit header``` mode. "1" - use explicit coming from transmitter. "0" - use implicit header. In the implicit header mode, coding rate, crc and length parameters are required
 * **\<length\>** Length of the message. Used in the ```implicit header``` mode. Max 255.

## AT+LORACADRX

Start LoRa RX in CAD mode. Device will detect preamble in CAD mode and switch to RX mode. Once reception completes, device will switch to CAD mode again. This mode is used to optimize power consumption during RX.

### Command

```
AT+LORACADRX=<frequency>,<bandwidth>,<spreading factor>,<coding rate>,<syncword>,<preamble length>,<gain>,<ldo>,<crc>,<explicit header>,<length>
```

### Response

```
OK
```

### Parameters

 * **\<frequency\>** frequency to start RX on. In hz
 * **\<bandwidth\>** LoRa bandwidth. In hz. Supported values: 7800, 10400, 15600, 20800, 31250, 41700, 62500, 125000, 250000, 500000
 * **\<spreading factor\>** LoRa spreading factor. Supported values: 6,7,8,9,10,11,12
 * **\<coding rate\>** LoRa coding rate. Supported values: 5,6,7,8. Used only when receiving in the ```implicit header``` mode
 * **\<syncword\>** LoRa syncword. 1 byte
 * **\<preamble length\>** LoRa preamble length. 2 bytes
 * **\<gain\>** LoRa gain. Supported values: 1,2,3,4,5,6,0. "0" is for automatic gain (AGC).
 * **\<ldo\>** Low Data Rate optimisation. Should be used only if transmitter is using it. "0" - auto, "1" - ON, "2" - OFF
 * **\<crc\>** Enable or disable CRC in the ```implicit header``` mode. "0" - disable. "1" - enable.
 * **\<explicit header\>** Controls ```implicit header``` mode. "1" - use explicit coming from transmitter. "0" - use implicit header. In the implicit header mode, coding rate, crc and length parameters are required
 * **\<length\>** Length of the message. Used in the ```implicit header``` mode. Max 255.

## AT+LORATX

Send data using LoRa protocol.

### Command

```
AT+LORATX=<message>,<frequency>,<bandwidth>,<spreading factor>,<coding rate>,<syncword>,<preamble length>,<ldo>,<crc>,<explicit header>,<length>,<power>,<ocp>,<pin>
```

### Response

```
OK
```

### Parameters

 * **\<message\>** hexadecimal string of data to send. Maximum message length is 255 bytes
 * **\<frequency\>** frequency to use for TX. In hz
 * **\<bandwidth\>** LoRa bandwidth. In hz. Supported values: 7800, 10400, 15600, 20800, 31250, 41700, 62500, 125000, 250000, 500000
 * **\<spreading factor\>** LoRa spreading factor. Supported values: 6,7,8,9,10,11,12
 * **\<coding rate\>** LoRa coding rate. Supported values: 5,6,7,8.
 * **\<syncword\>** LoRa syncword. 1 byte
 * **\<preamble length\>** LoRa preamble length. 2 bytes
 * **\<ldo\>** Low Data Rate optimisation. Should be used only if transmitter is using it. "0" - auto, "1" - ON, "2" - OFF
 * **\<crc\>** Enable or disable CRC. "0" - disable. "1" - enable.
 * **\<explicit header\>** Controls ```implicit header``` mode. "1" - send header explicitly in each packet. "0" - assume client knows the header parameters.
 * **\<length\>** Length of the message. Used in the ```implicit header``` mode. Max 255.
 * **\<power\>** LoRa power in dbm. Supported values: from -2 to 20.
 * **\<ocp\>** Over current protection. If "0" specified, then use implicit value. Supported values: from 45mA to 240mA.
 * **\<pin\>** Pin to use for TX. "0" - PIN_RFO, "1" - PIN_BOOST.

## AT+FSKRX

Start FSK RX in continuous mode. Stopped using ```AT+STOPRX``` command.

### Command

```
AT+FSKRX=<frequency>,<bit rate>,<frequency deviation>,<preamble>,<syncword>,<encoding>,<data shaping>,<crc>,<RX bandwidth>,<RX AFC bandwidth>
```

### Response

```
OK
```

### Parameters

 * **\<frequency\>** frequency to start RX on. In hz
 * **\<bit rate\>** Bit rate in baud. Supported values: from 1200 to 300000.
 * **\<frequency deviation\>** Frequency deviation for FSK modulation
 * **\< preamble\>** Preamble
 * **\<syncword\>** Syncword. 1 byte
 * **\<encoding\>** "0" - NRZ, "1" - Manchester, "2" - Scrambled.
 * **\<data shaping\>** "0" - no shaping, "1" - BT 1.0, "2" - BT 0.5, "3" - BT 0.3.
 * **\<crc\>** Enable or disable CRC. "0" - disable. "1" - enable.
 * **\<RX bandwidth\>** bandwidth for receiver to look for a signal
 * **\<RX AFC bandwidth\>** bandwidth for automatic frequency control. Should be slightly more than RX bandwidth

## AT+FSKTX

Send data using FSK protocol.

### Command

```
AT+FSKTX=<message>,<frequency>,<bit rate>,<frequency deviation>,<preamble>,<syncword>,<encoding>,<data shaping>,<crc>,<RX bandwidth>,<RX AFC bandwidth>
```

### Response

```
OK
```

### Parameters

 * **\<message\>** hexadecimal string of data to send. Maximum message length is 255 bytes
 * **\<frequency\>** frequency to use for TX. In hz
 * **\<bit rate\>** Bit rate in baud. Supported values: from 1200 to 300000.
 * **\<frequency deviation\>** Frequency deviation for FSK modulation
 * **\< preamble\>** Preamble
 * **\<syncword\>** Syncword. 1 byte
 * **\<encoding\>** "0" - NRZ, "1" - Manchester, "2" - Scrambled.
 * **\<data shaping\>** "0" - no shaping, "1" - BT 1.0, "2" - BT 0.5, "3" - BT 0.3.
 * **\<crc\>** Enable or disable CRC. "0" - disable. "1" - enable.
 * **\<power\>** power in dbm. Supported values: from -2 to 20.
 * **\<ocp\>** Over current protection. If "0" specified, then use implicit value. Supported values: from 45mA to 240mA.
 * **\<pin\>** Pin to use for TX. "0" - PIN_RFO, "1" - PIN_BOOST.

## AT+PULL

Get all currently received messages. Internal cache is cleared upon calling this function.

### Command

```
AT+PULL
```

### Response

```
<message>,<rssi>,<snr>,<frequency error>,<timestamp>
OK
```

### Parameters

 * **\<message\>** hexadecimal string of received data. Maximum message length is 255 bytes
 * **\<rssi\>** RSSI when the message was received. Type: int16
 * **\<snr\>** SNR when the message was received. Type: float
 * **\<frequency error\>** detected frequency error of the received message. In hz.
 * **\<timestamp\>** unix time when the message was received. Unix time should be set before RX using ```AT+TIME``` command

## AT+STOPRX

Get all currently received messages. Internal cache is cleared upon calling this function.

### Command

```
AT+STOPRX
```

### Response

```
<message>,<rssi>,<snr>,<frequency error>,<timestamp>
OK
```

### Parameters

 * **\<message\>** hexadecimal string of received data. Maximum message length is 255 bytes
 * **\<rssi\>** RSSI when the message was received. Type: int16
 * **\<snr\>** SNR when the message was received. Type: float
 * **\<frequency error\>** detected frequency error of the received message. In hz.
 * **\<timestamp\>** unix time when the message was received. Unix time should be set before RX using ```AT+TIME``` command

