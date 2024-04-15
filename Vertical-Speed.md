## Tag Item Types

+ **Vertical speed (FPM)** (including a duplicate) - vertical speed in 4-digit feet-per-minute.
  + Can be rounded into multiple of X, configured by [*`VS/Rounding:x`*](Plugin-Settings-File), by default 1 (no rounding). E.g., when x=50, 1224=>1200, 1226=>1250.
  + Has 3 modes, configured by [*`VS/Mode:x`*](Plugin-Settings-File). -1 - auto (default), 0 - hide, 1 - show.
  + When mode is auto, VS will only be displayed when it reaches a threshold. The threshold is configured by [*`VS/Threshold:x`*](Plugin-Settings-File), by default 100.
  + When mode is not auto, show or hide VS by [**Toggle vertical speed display**](#tag-item-functions) or [**Open unit settings popup menu**](Units/#change-individual-unit).
+ **Climb/Descend/Level indicator** - combination of climb (**^**), descent (**|**), leveled flight (**>**) indicator.
  + Threshold is also configured by [*`VS/Threshold:x`*](Plugin-Settings-File).

## Tag Item Functions

+ **Toggle vertical speed display** - shows or hides **Vertical speed (FPM)**.

> [!NOTE]
> Display status of VS is stored in [TR](Tracked-Recorder).
>
> To change global VS display status (auto/hide/show), use [command line function](Tracked-Recorder#command-line-functions).
