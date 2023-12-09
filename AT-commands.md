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

 * **\<unix time\>** unix time. For example: 1696714181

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






