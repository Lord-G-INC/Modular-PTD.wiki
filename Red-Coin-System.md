# Description
The Red Coin System is a recreation of the Red Coin game mechanic seen in older three-dimensional Super Mario titles, such as Super Mario 64 and Super Mario Sunshine.<br/>
Red Coins activate an event when all of them are collected, typically 8.

# Required Files
|File Path and Name|Type|Link|
|-|-|-|
|/LayoutData/RedCoinCounter.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/RedCoinSystem/disc/LayoutData/RedCoinCounter.arc)|
|/LayoutData/RedCoinCounterPlayer.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/RedCoinSystem/disc/LayoutData/RedCoinCounterPlayer.arc)|
|/ObjectData/RedCoin.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/RedCoinSystem/disc/ObjectData/RedCoin.arc)|
|/ObjectData/RedCoinSwitch.arc|Custom|[Download](https://github.com/Lord-G-INC/Modular-PTD/raw/main/PTD/RedCoinSystem/disc/ObjectData/RedCoinSwitch.arc)|

# Setup and Usage
Red Coins must be linked to a Red Coin Controller through Group ID. Once all the linked Red Coins are collected, the `SW_A` event linked to the Red Coin Controller is activated.<br/>

![RedCoinComplete](https://github.com/user-attachments/assets/abf71af4-c6c8-41bd-bb18-924f2e2feef8)<br/>
In this instance, a [Power Star Spawner](https://github.com/Lord-G-INC/SMG2-Project-Template/wiki/Power-Star-Spawner) is linked to the Red Coin Controller.

# Red Coin: Parameters and Usage
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|float|`SW_B` activation launch velocity|250|Defined below|
|`Obj_arg1`|bool|Red Coin Counter Number Position|false|Defined below|
|`Obj_arg3`|bool|Shadow Calculation|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|NA|
|`Obj_arg4`|int|Pose Type|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|NA|
|`Obj_arg5`|float|Shadow Drop Distance|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|NA|
|`Obj_arg6`|int|Shadow Type|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|NA|
|`Obj_arg7`|bool|Inside Bubble?|Identical to [Coin](<https://sunakazekun.github.io/galaxydatabase/config_Coin.html>)|NA|
|`SW_APPEAR`|Switch (Read)|NA|NA|Appear|
|`SW_A`|Switch (Write)|NA|NA|Activates on coin collection|
|`SW_B`|Switch (Read)|NA|NA|Appear Pop|
|`GroupId`|long|Red Coin Group|NA|Links Red Coins to the Red Coin Controller|<br/><br/>

![RedCoinAppears](https://github.com/user-attachments/assets/8627a400-849d-4621-ba0d-5fd9362cc72e)<br/>
These Red Coins are spawned using `SW_B`. In this example, this functionality is used to allow Red Coins to pop out of Crystal Cages.<br/>
Using the `DummyDisplayModelTable` module, a custom Display Model entry can be added for the Red Coins.<br/>
This will allow any object that supports `DummyDisplayModel` functionality to contain a Red Coin.<br/><br/>

![RedCoinLayoutBehaviors](https://github.com/user-attachments/assets/81eb7970-0e1a-4aff-a068-58de5f9b1fd0)<br/>
`Obj_arg1` determines the number layout behavior. The left Red Coin is set to default (-1), which means the number will appear and follow the Red Coin's position. The right Red Coin has `Obj_arg1` set to 0, which causes the number to follow the player instead.

# Red Coin Controller: Parameters and Usage
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|bool|Reward Coins|true|Defined below|
|`Obj_arg1`|long|Power Star Check|0 (Disabled)|Defined below|
|`Obj_arg2`|long|Picture Font Icon ID|55 (Power Star)|Defined below|
|`Obj_arg3`|long|Layout Visibility Behavior|-1|Defined below|
|`SW_A`|Switch (Write)|NA|NA|Activates when all linked Red Coins are collected.|
|`GroupId`|long|Red Coin Group|NA|Links the Red Coin Controller to the Red Coins.|<br/><br/>

`Obj_arg0` determines if two Coins should be rewarded when a Red Coin is collected. This is true by default.<br/><br/>

![RedCoinCounterStar](https://github.com/user-attachments/assets/12d712bb-1afb-4d69-b789-0fb5daef5406)<br/>
Object arguments 1 and 2 determine the small star icon. This icon only appears when the Star ID defined in `Obj_arg1` is collected. `Obj_arg2` determines the Picture Font Icon ID to display.<br/>
If Icon 0x72 (Bronze Power Star) is desired, then `Obj_arg2` would be set to 114.<br/>
The tool [BRFNTify Next](https://github.com/RoadrunnerWMC/BRFNTify-Next/releases/tag/2022.08.08.0) can be used to determine Font Icon IDs if you are unsure of the ID.<br/>
This feature is entirely optional, it is disabled by default.

`Obj_arg3` determines the RedCoinCounter's visibility behavior. Default (-1) sets the layout to appear on collection of the first coin.<br/>
Setting it to 0 will cause the layout to be constantly visible, until all linked Red Coins are collected.