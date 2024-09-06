## TSV Configuration

A TSV (tab-separated-value) file is required for customization.

> [!IMPORTANT]
> TSV file doesn't contain a header. Empty cells are accepted.

| ***Altitude*** | ***Metric*** | ***Imperial*** | ***Metric (Alternative)*** | ***Imperial (Alternative)*** |
| :------------: | :----------: | :------------: | :------------------------: | :--------------------------: |
|       0        |     ----     |      ----      |                            |                              |
|       2        |      VA      |       VA       |            VIS             |             VIS              |
|       1        |     ILS      |      ILS       |            APP             |             APP              |
|       3        |     [  ]     |       []       |                            |                              |
|      2000      |     0060     |      F020      |            600m            |             2000             |
|      3000      |     0090     |      F030      |                            |             3000             |
|      3900      |     0120     |                |                            |                              |
|      4000      |              |      F040      |                            |             4000             |
|      9800      |     0300     |                |                            |                              |
|     10000      |              |      F100      |                            |                              |
|     10800      |     0330     |                |                            |                              |

+ ***Altitude*** is in feet.
  + 0-3 have special meanings noted above and will be fixed in menu, so please make sure they are placed at the top of TSV file. 0, 1, 2 are also used by EuroScope internally. 3 is used to open popup edit.
  + The menu will depict in reverse order of TSV, unrelated to altitude. The higher lines in TSV will go lower in menu.
+ ***Metric***, ***Imperial*** - at least one should contain value.
+ ***Metric (Alternative)***, ***Imperial (Alternative)*** - optional.

> [!NOTE]
> Enter [**`.MTEP MA RESET`**](Command-Line-Functions) to reload definitions in [*`MetricAltitudeTXT:filename`*](Plugin-Settings-File).

## Schematic

+ ***Metric/Imperial*** column will be used according to aircraft's altitude unit setting. Altitudes are ignored if the corresponding cell for the given unit is blank.
+ Alternative columns will override items below transition level, except NONE, VA, ILS and popup edit (0-3).
  + For 0/1/2, metric/imperial alternative can be used in [**CFL**](Altitudes/#tag-item-types) whenever seleted. To enable, add [*`ALT/MAforCFL:1`*](Plugin-Settings-File). When enabled but corresponding alternative is blank, the plugin will use values from default ***Metric/Imperial*** column.
+ CFL/RFL popup edits are not affected by this module.

> [!TIP]
> If you prefer to use MA in [**CFL**](Altitudes/#tag-item-types), add a few space in those cells even if nothing should display. This will prevent the item from being non-interactive.
