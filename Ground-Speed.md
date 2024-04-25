## Tag Item Types

+ **GS (value/trend/value & trend)** - shows 3-digit-KPH or 2-digit-KTS, trend mark is appended
  + E.g., **080** for 800 KPH, **45** for 450 KTS.
  + Unit is configured by [*`GS/Knot`*](Plugin-Settings-File). 0 - KPH (default), 1 - KTS.
  + Toggle unit for specific tag, see [**TR**](#tag-item-functions).
  + Source of GS is configured by [*`GS/ModeThreshold:x`*](Plugin-Settings-File). There are 2 sources available - reported by pilot client / real-time coordinate calculation. When the gap between is smaller than x, use reported GS, otherwise use calculated GS.
  + Customize trailing trend mark by [*`GS/IncreaseMark`, `GS/StableMark`, `GS/DecreaseMark`*](Plugin-Settings-File). Only one character is allowed. When any of these mark is configured, [*`GS/TrendThreshold`*](Plugin-Settings-File) will be used to determine the trend, by default 5 (KPH).
  + Shows **+++** when GS > 1994 KPH, or shows **++** when GS > 994 KTS. Trend won't show in this case.
+ **Assigned speed bound (Topsky, +/-)** - shows a corresponding speed bound (**+**/**-**) assigned by Topsky.

## Tag Item Functions

+ **Open assigned speed popup list** - open IAS or MACH assign list based on current altitude.
  + IAS for 7500m/FL246 and below, MACH for above.

> [!NOTE]
> This function is no longer maintained.
