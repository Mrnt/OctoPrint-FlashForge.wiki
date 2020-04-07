# List of Supported G-Codes
The printers seem to support a subset of the Marlin firmware G-code command set. The following are the only commands that are known to be supported.

## G0 / G1 - Move
## Usage
`G1 E<pos> F<rate> X<pos> Y<pos> Z<pos>`
## Parameters
`E<pos>`		Optional. The length of filament to feed into the extruder between the start and end point.

`F<rate>`		Optional. The maximum movement rate of the move between the start and end point. The feedrate set here applies to subsequent moves that omit this parameter.

`X<pos>`		Optional. A coordinate on the X axis.

`Y<pos>`		Optional. A coordinate on the Y axis.

`Z<pos>`		Optional. A coordinate on the Z axis.


## G28 - Auto Home
### Usage
`G28 X Y Z`
### Parameters

`X`	Optional. Flag to go back to the X axis origin

`Y`	Optional. Flag to go back to the Y axis origin

`Z`	Optional. Flag to go back to the Z axis origin


## G90 - Absolute Positioning
Set absolute position mode. All coordinates given in G-code are interpreted as positions in the logical coordinate space.


## G91 - Relative Positioning
Set relative position mode. In this mode all coordinates are interpreted as relative to the last position.


## G92 - Set Position
Set the current position to the values specified.

### Usage
`G92 E<pos> X<pos> Y<pos> Z<pos>`

### Parameters

`E<pos>`	Optional. New extruder position

`X<pos>`	Optional. New X axis position

`Y<pos>`	Optional. New Y axis position

`Z<pos>`	Optional. New Z axis position


## M20 - List Files on SD Card
Does not appear to be implemented, just returns `OK`.


## M21 - Initialize SD Card
Does not appear to be implemented, just returns `OK`.


## M25 - Pause Printing From SD Card
Pauses printing when printing a file from the printer's SD card. Seems to sometimes cause a problem if issued with `M26`?


## M26 - Cancel Printing From SD Card
Cancels printing a file from the printer's SD card.


## M27 - Get SD Card Print Progress
Gets progress of printing a file from the printer's SD card file in the form of `bytes processed/total bytes in file`.


## M28 - Start Upload File to SD Card
Tells printer to start writing a file to its SD card. After this command is issued any data sent to the printer will be saved in the file until the `M29` Stop File Write command is sent to the printer.

### Usage
`M28 <file size in bytes> 0:/user/<file name>`


## M29 - Stop File Write to SD Card
Tells printer to start writing a file to its SD card. See `M28`


## M105 - Get Extruder, Bed Temperatures
Returns list of actual and target temperatures for extruder(s) and bed (if heater installed).


## M106 - Turn On Cooling Fan

### Usage
`M106` or `M106 S<speed>`

### Parameters
`S<speed>`	Speed (optional, defaults to 255), from 0 to 255. In reality the fan is either on (speed >0) or off (speed = 0). 
**Note:** `M106 S0` may not work on some firmware - see `M107`.


## M107 - Turn off Cooling Fan
Turns cooling fan off.


## M115 - Get Printer Information
Gets name of printer, firmware version, etc


 
