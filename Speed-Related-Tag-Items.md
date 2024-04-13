# Tag Item Types

+ **Ground speed** (including a duplicate) - shows 3-digit-KPH or 2-digit-KTS.
  + E.g. **080** for 800 KPH, **45** for 450 Knots.
  + Unit is configured through `MTEPlugin:GS/Knot:0`. 0 - KPH (default), 1 - KTS.
  + Source of GS is configured through `MTEPlugin:GS/ModeThreshold:0`. There are 2 sources available - reported  by pilot client and calculated within EuroScope.
  + Shows **+++** when GS > 1994 KPH, or shows **++** when GS > 994 KTS.
  + The unit of this item can be configured or toggled, see [**TR**](#tag-item-functions).
+ **Assigned speed bound (Topsky, +/-)** - shows a corresponding speed bound (**+**/**-**) assigned by Topsky.

# Tag Item Functions

+ **Open assigned speed popup list** - open IAS or MACH assign list based on current altitude.
  + IAS for 7500m/FL246 and below, MACH for above.
