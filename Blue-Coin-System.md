# Blue Coin System
*By Evanbowl and Lord-Giganticus*

## Description

The Blue Coin System is a recreation of the Blue Coins found in Super Mario Sunshine. They can be used to unlock bonus stages using the Blue Coin Board.

# Required Assets
## Required Files
|File Path and Name|Type|Link|
|-|-|-|
|/LayoutData/BlueCoinBoard.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/LayoutData/BlueCoinBoard.arc)|
|/LayoutData/BlueCoinCounterInStage.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/LayoutData/BlueCoinCounterInStage.arc)|
|/LayoutData/FileInfo.arc|Modified|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/LayoutData/FileInfo.arc)|
|/LayoutData/PauseMenu.arc|Modified|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/LayoutData/PauseMenu.arc)|
|/ObjectData/BlueCoin.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/ObjectData/BlueCoin.arc)|
|/ObjectData/BlueCoinClear.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/ObjectData/BlueCoinClear.arc)|
|/ObjectData/BlueCoinSign.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/ObjectData/BlueCoinSign.arc)|
|/SystemData/BlueCoinBoardDataTable.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/SystemData/BlueCoinBoardDataTable.arc)|
|/SystemData/BlueCoinIDRangeTable.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/disc/SystemData/BlueCoinIDRangeTable.arc)|

[Download All (.zip)](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/BlueCoinSystem/BlueCoinSystem_Assets.zip)

## Picture Font Entries
|Font Icon|ID|Image|
|-|-|-|
|Blue Coin|0x8A|![BlueCoin_8A](https://github.com/Lord-G-INC/Modular-PTD/blob/main/PTD/BlueCoinSystem/FontIcons/BlueCoin_8A.png)|
|Blue Coin Board Power Star|0x95|![BlueCoinBoardPowerStar_95](https://github.com/Lord-G-INC/Modular-PTD/blob/main/PTD/BlueCoinSystem/FontIcons/BlueCoinBoardPowerStar_95.png)|
|ID List Indicator (Closed)|0xC1|![IDListIndicatorClosed_C1](https://github.com/Lord-G-INC/Modular-PTD/blob/main/PTD/BlueCoinSystem/FontIcons/IDListIndicatorClosed_C1.png)|
|ID List Indicator (Open)|0xC2|![IDListIndicatorOpen_C2](https://github.com/Lord-G-INC/Modular-PTD/blob/main/PTD/BlueCoinSystem/FontIcons/IDListIndicatorOpen_C2.png)|
|Uncollected Blue Coin|0xC0|![UncollectedBlueCoin_C0](https://github.com/Lord-G-INC/Modular-PTD/blob/main/PTD/BlueCoinSystem/FontIcons/UncollectedBlueCoin_C0.png)|

Use a tool such as [BRFNTify Next](https://github.com/RoadrunnerWMC/BRFNTify-Next/releases) to add these icons to `PictureFont.brfnt`.


## Setup and Usage
![BlueCoinGet](https://github.com/user-attachments/assets/28047459-f07d-4bed-9134-d887f00edef3)<br/>
Blue Coins are a permanent collectible that the game saves. They are considered as collected right after collection, even if the player dies.

## Object Parameters
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|int|Blue Coin ID|0|This assigns a Collection ID to a Blue Coin.|
|`Obj_arg1`|float|`SW_B` activation launch velocity|25|Defined below|
|`Obj_arg3`|bool|Shadow Calculation|NA|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|
|`Obj_arg4`|int|Pose Type|NA|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|
|`Obj_arg5`|float|Shadow Drop Distance|NA|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|
|`Obj_arg6`|int|Shadow Type|NA|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|
|`Obj_arg7`|bool|Inside Bubble?|NA|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|
|`SW_APPEAR`|Switch (Read)|NA|NA|Standard Appear|
|`SW_A`|Switch (Write)|NA|NA|Activates on coin collection.|
|`SW_B`|Switch (Read)|NA|NA|Appear Pop|


https://github.com/user-attachments/assets/647ea84b-71b4-4ab0-8e95-fc88a025c82b

Example video: these Blue Coins are using their `SW_B` functionality to pop out of these objects when they are destroyed.<br/>
Pictured here are [CrystalCageS](https://sunakazekun.github.io/galaxydatabase/config_CrystalCage.html) and [BreakableCage](https://sunakazekun.github.io/galaxydatabase/config_BreakableCage.html).
The height the Blue Coins pop out can be changed using `Obj_arg1`.<br/><br/>

![BlueCoinClear](https://github.com/user-attachments/assets/b1aa91a5-759c-4d2c-86e5-285c1232d98d)

After collecting a Blue Coin, they will still exist and be collectable, however they will appear clear and not add to the Blue Coin Counter.<br/>
Blue Coins always add to the regular Coin Counter however.

# Counters
The Blue Coin System currently has five unique counters for displaying Blue Coin progress.<br/>

## HUD
![BlueCoinCounterInStage](https://github.com/user-attachments/assets/a99efe6b-9d9e-4611-8789-eb47a17d11ee)<br/>
This counter tracks total collected Blue Coins, not counting those that are spent.

## File Info and Pause Menu Total
![BlueCoinFileInfo](https://github.com/user-attachments/assets/4713de03-79ea-4ec5-9cb6-a7523d63c17b)
![BlueCoinPauseMenuTotal](https://github.com/user-attachments/assets/0267e246-d8ca-4b75-a65f-95b54223960a)<br/>
These two counters track total collected Blue Coins, counting those that are spent.

## Pause Menu Stage Counter and ID List
The Stage Information window on the Pause Menu will look like this in a stage that has a valid entry in the `BlueCoinIDRangeTable`.
![BlueCoinSystemWorldBanner](https://github.com/user-attachments/assets/88be0e26-d871-4af0-b027-b5eb0aaf063f)<br/>
The counter above the window tracks all collected Blue Coins in the current stage.<br/>
<br/>

Pressing B on this screen will bring up the Stage ID List.
![PauseMenuIDList](https://github.com/user-attachments/assets/903249ef-3998-4236-aaa8-ce01705dd778)<br/>
This list tracks Blue Coins by ID specifically defined in the ID Range Table.<br/>
The Blue Coin List is ordered numerically, going from lowest ID to highest ID.

# BCSV Tables
## Blue Coin Board Data Table
The Blue Coin Board Data Table defines where the Blue Coin Board buttons send the player to, as well as how much each individual button costs.

**Field Information**
|Name|Type|Hash|
|-|-|-|
|StageName|STRING|`E4EC2289`|
|ScenarioNo|LONG|`ED08B591`|
|BlueCoinPrice|LONG|`758469DE`|

**Example Entry**
|StageName|ScenarioNo|BlueCoinPrice|
|-|-|-|
|IslandFleetGalaxy|1|30|

Note: This BCSV table requires 8 entries. Only one entry is displayed here for demonstration.<br/>
In this example, Button #1 would send the player to Sky Station Galaxy, Star 1, for 30 Blue Coins.<br/>
To customize the other buttons, simply modify the other seven entries.
## Blue Coin ID Range Table
The Blue Coin ID Range Table allows the Pause Menu to accurately display the correct Blue Coins in the current stage on its counters.<br/>

**Field Information**
|Name|Type|Hash|
|-|-|-|
|StageName|STRING|`E4EC2289`|
|BlueCoinRangeMin|LONG|`F1561320`|
|BlueCoinRangeMax|LONG|`F1561232`|

**Example Entry**
|StageName|BlueCoinRangeMin|BlueCoinRangeMax|
|-|-|-|
|IslandFleetGalaxy|0|29|

This would assign Blue Coins 0 through 29 to Sky Station Galaxy.
Different stages can share the same Blue Coin range!
Note: Amounts less than or equal to 30 are supported. The Blue Coins will still function at values over 30, but the ID List will not track Blue Coins past ID 30.

# Saving Information
Collected Blue Coins are saved to `BlueCoinData.bin` found in the save file directory. This tracks the Blue Coin progress of all three save files. `BlueCoinData.bin` is saved to every time the game is saved.
