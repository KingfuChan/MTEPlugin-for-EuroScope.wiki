## Tag Item Types

+ **Ground speed** (including a duplicate) - shows 3-digit-KPH or 2-digit-KTS.
  + E.g., **080** for 800 KPH, **45** for 450 Knots.
  + Unit is configured through `GS/Knot:0`. 0 - KPH (default), 1 - KTS.
  + Toggle unit for specific tag, see [**TR**](#tag-item-functions).
  + Source of GS is configured through `GS/ModeThreshold:0`. There are 2 sources available - reported by pilot client / real-time coordinate calculation.
  + Customizable trailing trend mark through `GS/IncreaseMark:`, `GS/StableMark:`, `GS/DecreaseMark:`. Only one character is allowed. When any of these mark is configured, `GS/TrendThreshold:` will be used to determine the trend.
  + Shows **+++** when GS > 1994 KPH, or shows **++** when GS > 994 KTS.
+ **Assigned speed bound (Topsky, +/-)** - shows a corresponding speed bound (**+**/**-**) assigned by Topsky.

## Tag Item Functions

+ **Open assigned speed popup list** - open IAS or MACH assign list based on current altitude.
  + IAS for 7500m/FL246 and below, MACH for above.

> [!NOTE]
> This function is no longer maintained.
