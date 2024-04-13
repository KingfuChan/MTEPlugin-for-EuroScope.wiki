## Tag Item Types

+ **Actual altitude (m/ft)** - uses QNH/QFE altitude below transition level and STD altitude above. Also known as AFL (Actual Flight Levl) or MCL (Mode C level).
  + Allows custom number mapping if below transition level. See [below](#custom-number-map).
  + Transition level and QFE settings can be customized. See [**Transition Level**](#tag-item-types).
+ **Cleared flight level (m/FL)** - includes ILS or VA. Also known as CFL. Will match value in the following order.
  + 4-digit [Chinese metric RVSM levels](https://www.vatprc.net/rvsm), e.g., **0090** for 900m.
  + 3-digit flight levels, e.g., **320** for FL320.
  + Convert to 4-digit meters.
+ **Cleared flight level (m)** - (deprecated) always shows CFL in meters. More useful in a SweatBox session.
+ **Final flight level (ICAO)** - matches Chinese metric RVSM levels, or FLxxx. Also known as RFL.
  + E.g., **S1010** for 10100m (above TL), **M0270** for 2700m (below TL), **F320** for FL320 (regardless of TL).

## Tag Item Functions

Hold ALT key down while calling any of the following functions to temporarily switch altitude unit for 5 seconds. This is also functional for uncorrelated radar targets.

+ **Open CFL popup menu** - includes Chinese metric RVSM altitudes, ILS/VA/NONE and popup-edit option.
+ **Open RFL popup menu** - includes Chinese metric RVSM altitudes and popup-edit option.
  + Menu items are customizable, see [**Customizable CFL/RFL Menu**](#tag-item-types).
+ **Open CFL popup edit**, **Open RFL popup edit**.
  + CFL popup edit supports (standalone or in-menu): **`xxx`** for metric RVSM levels, **`Fxxx`** for FLxxx, **`550.`** for 550m, **`F4500.`** for 4500ft, etc. Enter **`0`** to clear CFL.
  + RFL popup edit supports: **`xxx`** for metric, **`Fxxx`** for FLxxx. Enter **`0`** to reset RFL to the final altitude in flight plan.
  + Enter **`F`** or **`M`** (case-insensitive) to change this tag to feet or meter.
+ **Confirm CFL / Open Topsky CFL menu** - confirm CFL if not yet confirmed (see [**Tracked Recorder**](#tag-item-types)), otherwise opens Topsky CFL Menu.

## Custom Number Map

Substitute 0-9 with new mapping for **Actual altitude (m/ft)** below transition level.

Configure through `CustomNumber0-9:`. Must be 10 ASCII characters to make it work.

> [!TIP]
> Use with custom font, e.g., number underscores.
>
> ![custom_number_map](images/custom_number_map.jpg)
>
> Personally, I recommend `Ááäéíóö÷úü` as substitute. Changes to font can be made with [FontForge](https://fontforge.org/en-US/).
