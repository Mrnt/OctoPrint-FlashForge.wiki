## FlashForge Finder/Dreamer

### Start G-code
    ;start custom gcode initialization for FF Dreamer
    M118 X30.19 Y25.77 Z12.00 T0 ;?
    M107           ;fan off
    G90            ;use absolute positioning
    G28            ;home all axes
    M132 X Y Z A B ;recall offsets
    G1 Z50.00 F400 ;move z axis up
    G161 X Y F3300 ;send x, y to their minimum
    M907 X100 Y100 Z40 A80 B20 ;set stepper motor current
    G1 Z.20 F400   ;set z axis starting position
    ;end custom gcode initialization

