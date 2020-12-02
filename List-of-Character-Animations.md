Animations are stored in the CHRMODELS DLL. If you want to edit an animation, you'd have to use SA Tools and change the appropriate animation in the `SADXPC/CHRMODELS` folder. They are named by their position in the DLL list, this list will tell you which ID is what.

When the game is loaded, it fills out one animation table per player. This table contains the animation taken from the DLL, with additional parameters: speed, transition speed, playing mode (normal, repeat, reverse.... This means several table entries can contain the same animation information, but with a different speed. This is why you'll see a lot of animations in this table having the same chrmodel animation.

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
There is 115 animation data in the InGame list, for 90 different animations in the DLL.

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
|19|6|Spring fall transition -> spring fall|
|20|7|Spring fall -> landing on ground|
|21|64|Brake|
|22|65|Brake and turnaround|
|23|72|Push (start)|
|24|51|Push (loop)|