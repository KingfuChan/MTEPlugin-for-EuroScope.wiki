This module stores data of radar tracks and flight plan assigned data.

## TR-Related Tag Item Types

+ [**Cleared flight level (m/FL)**](Altitudes/#tag-item-types) - provide a colored confirmed indicator.
  + In the color of [*`Color/CFLNeedConfirm`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Redundant`, after a new CFL is issued but not confirmed.
+ [**Actual altitude (m/ft), Cleared flight level (m/FL), Final flight level (ICAO)**](Altitudes/#tag-item-types) - customizable altitude [unit](Units).
+ [**Ground Speed**](Ground-Speed/#tag-item-types) - customizable speed [unit](Units).
+ [**Vertical speed (FPM)**](Vertical-Speed/#tag-item-types) - show/hide status is recorded in this module.

## Standalone Tag Item Types

+ **Unit indicator** - shows a customizable single character when corresponding track or flight plan agrees/disagrees with global unit setting.
  + Agrees:
  + Disagrees:
  + Omitting will make this item to show nothing in given conditions.
+ **Similar callsign indicator** - shows **SC** if similar callsigns in tracked flights are detected.
  + Distinguishes Chinese/English crews, and ignores those text-only.
  + Read scratch pad to denote Chinese airlines speaking English. Format such as *EN /EN _ENG /en are recognized.
  + In the color of [*`Color/SimilarCallsign`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Information`.
+ **COMM ESTB indicator** - shows a **C** at tracking. Works with **Set COMM ESTB** function.
  + In the color of [*`Color/CommNoEstablish`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Redundant`.
+ **Tracked DUPE warning** - squawk DUPE warning. Only considers aircrafts tracked by myself.
  + In the color of [*`Color/SquawkDupe`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Information`.
+ **Reconnected indicator** - shows **r** if reconnected but not auto retracked. Works with **Restore assigned data**.
  + In the color of [*`Color/Reconnected`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Information`.

## Tag Item Functions

+ [**Open CFL popup menu**, **Open CFL popup edit**, **Confirm CFL / Open Topsky CFL menu**](Altitudes#tag-item-functions) - will confirm previous CFL before opening.
+ **Set COMM ESTB** - establish communication and extinguishes **COMM ESTB indicator**.
+ **Open similar callsign list** - shows a list of all callsigns that are similar to the current one.
  + Selecting one will toggle native **`.find ASEL`** command.
+ **Restore assigned data** - restore previously assigned data for reconnected flights and start tracking.
  + Assigned data includes: communication type, squawk, heading/DCT point, cleared altitude, final altitude, speed/Mach, rate, scratch pad, flight strip annotations.

## Command Line Functions

+ [**`.MTEP TR 0/1/2`**](Command-Line-Functions) - sets auto retrack mode. This setting will be saved in your EuroScope plugin settings.
  + **`0`** no auto retrack;
  + **`1`** auto retrack, no notifications;
  + **`2`** auto retrack, notify through *MTEP-Recorder* message.
+ [**`.MTEP TR F/M`**](Command-Line-Functions) - sets global altitude unit to feet(**`F`**) or metric(**`M`**).
+ [**`.MTEP TR S/K`**](Command-Line-Functions) - sets global speed unit to KTS(**`S`**) or KPH(**`K`**).
+ [**`.MTEP VS -1/0/1`**](Command-Line-Functions) - toggle **Vertical speed (FPM)** globally.
  + **`-1`** auto, **`0`** hide, **`1`** show.
  + Will be saved to plugin settings.
+ [**`.MTEP TR RESET`**](Command-Line-Functions) - resets tracked recorder. Use this command if this module is not working properly.
  + Clears all saved data for reconnected flights
  + Clears all individually set altitude/speed units.
  + Reads relative setting from [plugin settings file](Plugin-Settings-File).
