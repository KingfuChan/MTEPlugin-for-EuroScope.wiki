This module is a simplified version of my [Departure-List-Sequencing-PlugIn](https://github.com/KingfuChan/Departure-List-Sequencing-PlugIn-for-EuroScope) with different display method, no synchronization, but consistent with default EuroScope groud state.

## Tag Item Type

Tag item type **Departure status** provides a compound display for ground status by adding clearance received flag (**CLRD**) to native EuroScope **Ground status** item type (**STUP, PUSH, TAXI, DEPA** depending on Euroscope version).

+ **CLRD** is shown when clearance received flag is set and no ground status.
+ In the color of [*`Color/DSNotCleared`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*, when there is a ground status but clearanced received flag hasn't been set.

Tag item type **Departure sequence** shows:

+ **two digits number 01-99** - the sequence of the flight.
+ **--** - indicating a reconnected flight, in the color of [*`Color/DSRestore`*](Plugin-Settings-File) or *`Symbology Settings->Datablock->Information`*.

## Tag Item Function

Tag item function **Set departure status** is used to set clearance received flag and ground status.

+ Sets clearance received flag when it isn't.
+ Opens ground status popup list when clearance received flag is set.
+ Setting **NSTS** will reset clearance received flag if no ground status is present.

> [!TIP]
> This function requires permission to draw on display types. Go to *`Plug-ins settings->Allow to draw on types`* and add ALL display types.
>
> ![allow_draw](images/allow_draw.jpg)

Tag item function **Set departure sequence** is used to:

+ initiate a sequence - if no previous sequence at all.
+ edit a sequence - if the flight has a active sequence.
+ re-activate a sequence - if the flight has just reconnected.
+ delete a sequence - entering 0 in the popup edit.

There are 3 ways to remove a flight from the queue:

+ enter 0 in popup edit.
+ set any of the ground states (NSTS, STUP, PUSH, TAXI, DEPA).
+ set clearance flag for flights without a ground state (NSTS).

There are 2 ways to re-activate reconnected flights and restoring previous sequence:

+ set previous ground state.
+ use **Set departure sequence** for NSTS flights.

## Command Line Function

Command line function: [**`.MTEP DS RESET`**](Command-Line-Functions) resets all memories.
