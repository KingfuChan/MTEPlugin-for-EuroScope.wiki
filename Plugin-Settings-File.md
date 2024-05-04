The following code contains all plugin settings file configurations.

## Parameters

The `;` at the end of each line comments acceptable values.

```text
MTEPlugin:TransLevelCSV:          ; file name
MTEPlugin:RteCheckerCSV:          ; file name
MTEPlugin:MetricAltitudeTXT:      ; file name
MTEPlugin:CustomCursor:0          ; 0: off, 1: on
MTEPlugin:AutoRetrack:0           ; 0: off, 1: silent, 2: notify
MTEPlugin:AmendQFEinCFL:1         ; 0: off, 1: MTEP, 2: all
MTEPlugin:CustomNumber0-9:        ; 10 characters
MTEPlugin:ALT/Feet:0              ; 0: metric, 1: imperial
MTEPlugin:ALT/ToggleDura:5        ; integer, seconds
MTEPlugin:VS/Mode:0               ; 0: hide, 1: show
MTEPlugin:VS/Threshold:100        ; positive integer, FPM
MTEPlugin:VS/Rounding:1           ; positive integer, FPM
MTEPlugin:GS/Knot:0               ; 0: KPH, 1: KTS
MTEPlugin:GS/ModeThreshold:0      ; integer, KTS
MTEPlugin:GS/TrendThreshold:5     ; positive integer, KPH
MTEPlugin:GS/IncreaseMark:        ; single character
MTEPlugin:GS/StableMark:          ; single character
MTEPlugin:GS/DecreaseMark:        ; single character
MTEPlugin:Unit/Indicator1X:\0     ; single character or \0
MTEPlugin:Unit/Indicator1O:#      ; single character or \0
MTEPlugin:Unit/Indicator2X:       ; single character or \0
MTEPlugin:Unit/Indicator2O:\0     ; single character or \0
MTEPlugin:Flag/CoordinationAuto:1 ; 0: manual, 1: auto
MTEPlugin:Flag/CoordinationX:\0   ; single character or \0
MTEPlugin:Flag/CoordinationO:C    ; single character or \0
MTEPlugin:Flag/Emergency:EM:RF:HJ ; 7700:7600:7500
MTEPlugin:Flag/CLAM:CL            ; any string
MTEPlugin:Flag/RAM:RA             ; any string
MTEPlugin:Flag/DUPE:DU            ; any string
```

## Colors

The following color definitions must be in format of  `RRR:GGG:BBB`, where 0 ≤ RRR/GGG/BBB ≤ 255.

```text
MTEPlugin:Color/CFLNotAckd: 
MTEPlugin:Color/SimilarCallsign: 
MTEPlugin:Color/CoordFlag: 
MTEPlugin:Color/RouteInvalid: 
MTEPlugin:Color/RouteUncertain: 
MTEPlugin:Color/SquawkDupe: 
MTEPlugin:Color/DSRestore: 
MTEPlugin:Color/DSNotCleared: 
MTEPlugin:Color/RadarVector: 
MTEPlugin:Color/Reconnected: 
MTEPlugin:Color/RVSMIndicator: 
MTEPlugin:Color/Squawk7700: 
MTEPlugin:Color/Squawk7600: 
MTEPlugin:Color/Squawk7500: 
```
