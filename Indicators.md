This page shows all indicators including warnings and other flags altogether. They can be divided into two groups, TR-dependent items and independent items.

## TR-Dependent Indicators

See [TR](Track-Recorder#standalone-tag-item-types) for detailed explanation of the following items.

+ **Unit indicator 1 (RFL)**
+ **Unit indicator 2 (PUS)**
+ **Coordination flag**
+ **Similar callsign indicator**
+ **Reconnected indicator**

> [!NOTE]
> Command line [**`.MTEP TR RESET`**](Track-Recorder#command-line-functions) will reset **Coordination flag** and **Reconnected indicator**.

## Independent Indicators

+ **Emergency flag** - shows emergency status when RT squawk is set to 7700/7600/7500.
  + 7700 - emergency, **EM**, in the color of [*`Color/Squawk7700`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Emergency`*.
  + 7600 - radio failuer, **RF**, in the color of [*`Color/Squawk7600`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Emergency`*.
  + 7500 - hijack, **HJ**, in the color of [*`Color/Squawk7500`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Emergency`*.
  + Replace default flag display with [*`Flag/Emergency:EM:RF:HJ`*](Plugin-Settings-File). E.g., [*`Flag/Emergency:EMG:RDO:HIJ`*](Plugin-Settings-File).
+ **CLAM flag** - Cleared Level Adherence Monitoring, shows **CL**.
  + In the color of [*`Color/CLAM`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*.
  + Replace default **CL** with [*`Flag/CLAM`*](Plugin-Settings-File).

> [!NOTE]
> CLAM Schematic
>
> + CFL is not set to approach (ILS/VA), and is greater than 200ft.
> + MCL/AFL is not within CFL±200ft range.
> + VS is within [threshold](Vertical-Speed#tag-item-types) (maintaining altitude):
>   + CFL has been issued for over 60 seconds. (Recorded by [TR](Track-Recorder))
> + VS is not within threshold
>   + The trend is not towards CFL.

+ **RAM flag** - Route Adherence Monitoring, shows **RA**.
  + Currently uses ES native logic with an extra inhibit condition: when RT is within 30nm range of departure or arrival airport.
  + In the color of [*`Color/RAM`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*.
  + Replace default **RA** with [*`Flag/RAM`*](Plugin-Settings-File).
+ **Squawk DUPE flag** - shows **DU** when a duplicated squawk code is detected if either RT is correlated to FP.
  + In the color of [*`Color/SquawkDupe`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*.
  + Replace default **DU** with [*`Flag/DUPE`*](Plugin-Settings-File).
+ **RMK/STS indicator** - shows **\*** if RMK/ or STS/ is found in flight plan remarks.
+ **RVSM indicator** - shows **V** for VFR flights (*RvsmV*), **A SPACE** if aircraft has RVSM capability (*RvsmO*), otherwise **X** (*RvsmX*).
  + In the color of [*`Color/RvsmV` `Color/RvsmO` `Color/RvsmX`*](Plugin-Settings-File) if defined.
  + Replace default indicator with [*`Flag/RvsmV` `Flag/RvsmO` `Flag/RvsmX`*](Plugin-Settings-File).
+ **Radar vector indicator** - shows **RV** for tracked aircraft with an assigned heading.
  + In the color of [*`Color/RadarVector`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*.
+ **RECAT-CN (H-B/C)** - wake turbulence re-categorization (RECAT-CN) for H(eavy) aircrafts. Only includes **-B -C**.
+ **RECAT-CN (LMCBJ)** - wake turbulence re-categorization (RECAT-CN) for all aircrafts. Includes **L M C B J**.

> [!NOTE]
> Due to a mysterious [bug](https://forum.vatsim.net/t/incorrect-faa-icao-equipment-code-conversion-phasing-out-faa-codes/5549) with flight planning, some aircrafts will show incorrect wake turbulence category. Suggested solution is to remove redundant aircraft information in flight plan dialog, preserving the ICAO designator only.
