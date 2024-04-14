This module will automatically check route validity.

## CSV Configuration

The module will only be effective with a CSV file in the format below.

> [!IMPORTANT]
> CSV files with incorrect column names or not in the given order, will not be loaded. Empty cells are accepted. However it's still possible to cause unpredicted issues if any cells doesn't follow the rules below.

| ***Dep*** | ***Arr*** | ***Name*** | ***EvenOdd*** |     ***AltList***      | ***MinAlt*** |   ***Route***    | ***Remarks*** |
| :-------: | :-------: | :--------: | :-----------: | :--------------------: | :----------: | :--------------: | :-----------: |
| ZBAA/ZBAD | ZSSS/ZSPD |    test    |  SE/SO/FE/FO  | S81/S89/S107/F350/F450 |     9800     | ELKUR .... SASAN |   test only   |

+ ***Dep, Arr*** can be a list delimited by "/".
+ ***Name*** no need to explain.
+ ***EvenOdd*** should be a combination of SE(metric, even) SO(metric, odd) FE(imperial, even) FO(imperial, odd). No delimiter is required.
+ ***AltList*** means level restriction, which can also be a list delimited by "/".
  + Only exact altitudes will be valid. When ***AltList*** is not empty, ***EvenOdd*** will be ignored.
  + For metric altitudes, use Sxxx, e.g. S81 for 8100m, S107 for 10700m.
  + For imperial flight levels, use Fxxx, e.g. F350 for FL350.
+ ***MinAlt*** should be in feet. If the flight plan final altitude is lower than given value, it should be an invalid flight plan.
+ ***Route*** is not necessarily the full route but can be partial. One DEP and ARR pair can have multiple routes with different restrictions.
+ ***Remarks*** no need to explain.

> [!NOTE]
> Enter [**`.MTEP RC RESET`**](Command-Line-Functions) to reload data in [*`RteCheckerCSV:filename`*](Plugin-Settings-File).

## Tag Item Type

Tag item type **Route validity** shows:

|        |   Route   | Final Altitude |
| :----- | :-------: | :------------: |
| **Y**  |    Yes    |      Yes       |
| **P**  |  Partial  |      Yes       |
| **YL** |    Yes    |       No       |
| **PL** |  Partial  |       No       |
| **X**  |    No     |       /        |
| **?**  | Not Found |       /        |

+ Blanks out when route checker is not configured or clearance received flag is set.
+ Different colors are used to distinguish two methods. Default color implies text-comparison method (**Y/YL/?**). Color of [*`Color/RouteUncertain`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Redundant` implies structurized-comparison method, in which case it could be inaccurate. Color of [*`Color/RouteInvalid`*](Plugin-Settings-File) or `Symbology Settings->Datablock->Information` implies invalid route (**X**) with both methods.

## Functions

Tag item function **Show route checker info**: Displays an *`MTEP-Route`* message in chat list and shows route information for current DEP-ARR if seleted flight plan is invalid.

Command line function: [**`.MTEP RC DDDD AAAA`**](Command-Line-Functions) will display the valid routes from **`DDDD`** to **`AAAA`** and copy to clipboard.
