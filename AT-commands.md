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
   * 1 - enabled.