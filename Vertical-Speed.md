## Tag Item Types

+ **VS (auto/toggle/always)** - vertical speed in 4-digit feet-per-minute.
  + Can be rounded into multiple of x, configured by [*`VS/Rounding:x`*](Plugin-Settings-File), by default 1 (no rounding). E.g., when x=50, 1224=>1200, 1226=>1250.
  + **VS (auto)** - VS will only be displayed when it reaches a threshold. The threshold is configured by [*`VS/Threshold:x`*](Plugin-Settings-File), by default 100 feet-per-minute.
  + **VS (toggle)** - default status is configured by [*`VS/Mode`*](Plugin-Settings-File). 0 - hide, 1 - show, by default 0. Show or hide VS individually by **Toggle VS display** or [**Open unit settings popup menu**](Units#change-individual-unit).
  + **VS (always)** - always shows VS.
+ **VS indicator** - indicator for climbing (**^**), descending (**|**) and level flight (**>**).
  + Threshold is also configured by [*`VS/Threshold`*](Plugin-Settings-File), by default 100 feet-per-minute.
  + Customize indicators in [*`VS/LevelMark`*](Plugin-Settings-File).

## Tag Item Functions

+ **Toggle VS display** - shows or hides **Vertical speed (FPM)**.

> [!NOTE]
> Display status of VS is stored in [TR](Track-Recorder).
>
> To change global VS display status (hide or show), use [command line function](Track-Recorder#command-line-functions).
