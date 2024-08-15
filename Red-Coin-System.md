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

![redcoinall](https://github.com/user-attachments/assets/8f361933-7c12-46b8-adfd-d0e943b516e6)<br/>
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

![redcoinappear](https://github.com/user-attachments/assets/91580d12-d8b9-4d8a-a131-c5438b7673ef)<br/>
This Red Coin is spawned using `SW_B` and is using the default `Obj_arg0` launch velocity value of 25.<br/>
Red Coins will never time out.<br/><br/>

![redcoinlayoutpos](https://github.com/user-attachments/assets/540c7cb3-82b9-44de-b628-f4d55bac2514)<br/>
`Obj_arg1` determines the number layout behavior. The left Red Coin is set to default (-1), which means the number will appear and follow the Red Coin's position. The right Red Coin has `Obj_arg1` set to 0, which causes the number to follow the player instead.

# Red Coin Controller: Parameters and Usage
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|bool|Reward Coins|true|Defined below|
|`Obj_arg1`|long|Power Star Check|0 (Disabled)|Defined below|
|`Obj_arg2`|long|Picture Font Icon ID|55 (Power Star)|Defined below|
|`Obj_arg3`|long|Layout Visibility Behavior|-1|Defined below|
|`SW_A`|Switch (Write)|NA|NA|Activates when all linked Red Coins are collected.|
|`GroupId`|long|Red Coin Group|NA|Links the Red Coin Controller to the Red Coins.|

`Obj_arg0` determines if 2 Coins should be rewarded when a Red Coin is collected. This is true by default.<br/><br/>

![redcoincounterstarindicator](https://github.com/user-attachments/assets/f87a1df3-ba6a-4296-8e05-35ad84fe9ada)<br/>
Object arguments 1 and 2 determine the small star icon. This icon only appears when the Star ID defined in `Obj_arg1` is collected. `Obj_arg2` determines the Picture Font Icon ID to display.<br/>
If Icon 0x72 (Bronze Power Star) is desired, then 114 would be set in the `Obj_arg2` field.<br/>
This feature is entirely optional.

`Obj_arg3` determines the RedCoinCounter's visibility behavior. Default (-1) sets the layout to appear on collection of the first coin.<br/>
Setting it to 0 will cause the layout to be constantly visible, until all linked Red Coins are collected.