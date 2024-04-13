For some tag item types and functions, altitude and speed unit can be configured or toggled.

## Change global unit

Altitude unit is globally configured by `ALT/Feet:`, 0 - meters, 1 - feet.

GS unit is globally configured by `GS/Knot:`. 0 - KPH (default), 1 - KTS.

To change global unit, simply modify the above lines in plugin settings file, then enter **`.MTEP TR RESET`**.

Alternatively, enter:

+ **`.MTEP TR F`**, to set global altitude unit to feet.
+ **`.MTEP TR M`**, to set global altitude unit to meter.
+ **`.MTEP TR K`**, to set global speed unit to KPH.
+ **`.MTEP TR S`**, to set global speed unit to KTS.

## Change individual unit

Tag item function **Open unit settings popup menu** - sets ALT/GS units, toggles VS display individually.

---

Enter **`F`** or **`M`** (case-insensitive) in [CFL/RFL functions](./Altitudes.md/#tag-item-functions) to change altitude unit individually.

Hold ALT key down while calling any [CFL/RFL functions](./Altitudes.md/#tag-item-functions) to temporarily switch altitude unit.

+ Switch time is configured by `ALT/ToggleDura:`, by default 5 (seconds). Only positive values are accepted, others will disable the function.
+ Also functional for uncorrelated radar targets.
