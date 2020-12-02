Animations are stored in the CHRMODELS DLL. If you want to edit an animation, you'd have to use SA Tools and change the appropriate animation in the `SADXPC/CHRMODELS` folder. They are named by their position in the DLL list, the lists bellow will tell you which ID is what. The DLL contains animations for both in-game characters and cutscenes. A little amount of animations are located in the executable, it will be stated in the table if so.

When the game is loaded, it fills out one animation table per player. These tables contain most animations taken from the DLL and additional parameters: _speed_, _transition speed_, _playing mode_ (normal, repeat, reverse)... This means several entries can contain the same animation data, but with a different speed.

To edit the currently playing animation you need to get the CharObj2 ("motionwk" internally) of your player. There is an array of CharObj2 pointers at `0x03B3CDF0`, one pointer per player (8 players, but only the first two are used). The 0x124 offset is the current animation ID, you should put the InGame ID. In code, you can simply do `CharObj2Ptrs[PlayerID]->AnimationThing->Index = InGameID`.

Characters are listed in their internal character index order:

1. [Sonic (Metal/Super Sonic)](#sonic)
2. [Eggman (unused)](#eggman)
3. [Tails](#tails)
4. [Knuckles](#knuckles)
5. [Tikal (unused)](#tikal)
6. [Amy](#amy)
7. [Gamma](#gamma)
8. [Big](#big)

## Knuckles
There is 115 animation entry in the InGame list, for 89 different animations in the DLL.

Unused animations:
* Slot 9 in CHRMODELS is empty
* Slot 38 looks like an early climbing animation

### Player animations
| ID INGAME | ID CHRMODELS | Description |
|-|-|-|
|0|82|Standing|
|1|82|Fast standing (after Max Heat Attack)|
|2|82|Fast standing (after Max Heat Attack) + fast transition|
|3|82|Fast standing + faster transition|
|4|78|Idle/bored comment (start)|
|5|79|Idle/bored comment|
|6|78|Idle/bored comment (end), start one but reversed|
|7|58|Standing uphill|
|8|59|Standing downhill|
|9|83|Walking|
|10|56|Jog|
|11|56|Fast jog|
|12|57|Run|
|13|57|Run faster|
|14|61|Jumping|
|15|61|Rolling (same anim as 14)|
|16|62|Duplicate roll/jump anim|
|17|4|Spring flight|
|18|5|Spring flight -> spring fall transition|
|19|6|Spring fall|
|20|7|Landing|
|21|64|Brake|
|22|65|Brake and turnaround|
|23|72|Push (start)|
|24|51|Push (loop)|
|25|43|Hurt|
|26|44|Get up from hurt|
|27|45|Death (start)|
|28|46|Death (loop)|
|29|64|Brake (slow)|
|30|55|Caught in updraft|
|31|10|Dazed 1|
|32|11|Dazed 2|
|33|63|Uncurl from roll|
|34|61|Rolling after glide cancel|
|35|15|Gliding (ID for Max Heat Attack)|
|36|sonic.exe 0x3C5D528|Unknown|
|37|43|Hurt|
|38|9|Drowning|
|39|sonic.exe|Victory|
|40|sonic.exe|Victory -> Standing|
|41|0|Digging (begin)|
|42|1|Digging (loop)|
|43|2|Emerging from digging|
|44|3|Jump from digging|
|45|0|Failed digging (begin digging looped once)|
|46|35|Climbing up/down|
|47|42|Climb left|
|48|52|Climb right|
|49|39|Climb (stationary)|
|50|37|Reached top while climbing|
|51|15|Gliding|
|52|16|Grabbing wall|
|53|17|Gliding -> fall|
|54|47|First punch|
|55|48|Second punch|
|56|49|Mega punch|
|57|82|Standing (unused id?)|
|58|82|Standing (unused id?)|
|59|82|Standing (unused id?)|
|60|82|Standing (unused id?)|
|61|82|Standing (unused id?)|
|62|82|Standing (unused id?)|
|63|82|Standing (unused id?)|
|64|50|Unknown|
|65|82|Standing (unused id?)|
|66|82|Standing (unused id?)|
|67|82|Standing (unused id?)|
|68|82|Standing (unused id?)|
|69|82|Standing (unused id?)|
|70|28|Picking up object|
|71|22|Running with object|
|72|23|Braking with object|
|73|24|Turning after braking with object|
|74|25|Standing with object|
|75|26|Walking with object|
|76|4|Spring flight|
|77|5|Spring flight -> spring fall transition|
|78|4|Spring flight|
|79|5|Spring flight -> spring fall transition|
|80|6|Spring fall transition -> spring fall|
|81|4|Spring flight|
|82|7|Spring fall -> landing on ground|
|83|82|Standing (unused id?)|
|84|74|Hanging from hook|
|85|69|Pulling lever|
|86|60|Holding lever|
|87|12|Standing with object -> Shaking object|
|88|13|Shaking object|
|89|14|Shaking object -> Standing with object|
|90|72|Push (start) again|
|91|73|Push (loop) again|
|92|18|Jumping with object|
|93|19|Jumping with object -> falling|
|94|20|Falling with object|
|95|21|Landing with object|
|96|70|Throwing object in midair|
|97|71|Throwing object|
|98|70|Throwing object in midair (identical copy)|
|99|71|Throwing object (identical copy)|
|100|28|Putting down object|
|101|77|Climbing monkey bars|
|102|76|Hanging from bars (Left arm in front)|
|103|75|Hanging from bars (Right arm in front)|
|104|27|Climbing ladder|
|105|4|Spring flight|
|106|82|Standing (unused id?)|
|107|72|Grab rocket (start), same anim as holding start|
|108|73|Grab rocket (loop), same anim as holding loop|
|109|54|Hold rocket horizontal|
|110|53|Hold rocket vertical|
|111|86|Begin petting Chao|
|112|87|Petting Chao|
|113|88|Stop petting Chao|
|114|89|Whistle|

### Cutscene animations
| ID CHRMODELS | Description |
|-|-|
|29 - 34|Kissing fists|
|36|Climbing over something|
|41|Interjection|
|66|Hitting fists together (start)|
|67|Hitting fists together (loop)|
|68|Hitting fists together (stop)|
|80|Threatening pose (start)|
|81|Threatening pose (loop)|
|84|Walk|
|85|Falling, balancing arms & legs|