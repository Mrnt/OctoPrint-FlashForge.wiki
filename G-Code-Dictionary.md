## M20 - List Files on SD Card
Does not appear to be implemented, just returns `OK`.

## M21 - Initialize SD Card
Does not appear to be implemented, just returns `OK`.

## M25 - Pause Printing From SD Card
Works, seems to sometimes cause a problem if issued with `M26`?

## M26 - Cancel Printing From SD Card
Works.

## M27 - Get SD Card Print Progress
Works.

## M105 - Get Extruder, Bed Temperatures
Works.

## M106 - Turn On Cooling Fan
### Usage
`M106` or `M106 S<speed>`
### Parameters
`S<speed>`	Speed (optional, defaults to 255), from 0 to 255. In reality the fan is either on (speed >0) or off (speed = 0). 
**Note:** `M106 S0` may not work on some firmware - see `M107`.

## M107 - Turn off Cooling Fan

## M115 - Get Printer Information
Gets name of printer, firmware version, etc

 
