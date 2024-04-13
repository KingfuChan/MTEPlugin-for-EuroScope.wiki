# Tag Item Types

+ **GS(KPH) with trend indicator** - ground speed in KPH, with accel(A) and decel(L) indicator. Trend threshold is 5 KPH compared to last radar position.
+ **Calculated GS (KPH/KTS)** - always use system-calculated GS. Shows 3-digit-KPH or 2-digit-KTS/Knots.
  + E.g. **080** for 800 KPH, **45** for 450 Knots.
  + Shows **+++** when GS > 1994 KPH, or shows **++** when GS > 994 KTS.
  + The unit of this item can be configured or toggled, see [**Tracked Recorder**](#tracked-recorder-tr).
+ **Assigned speed bound (Topsky, +/-)** - shows a corresponding speed bound (**+**/**-**) assigned by Topsky.

# Tag Item Functions

+ **Open assigned speed popup list** - open IAS or MACH assign list based on current altitude. IAS for 7500m/FL246 and below, MACH for above.
