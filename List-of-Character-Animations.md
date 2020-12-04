Most character animations ("motions") are compiled in CHRMODELS.DLL. When the game is launched, it will take most animation data from the dll and put that into one gameplay animation ([[AnimData|List-of-structures]]) table per player. These tables contain the motion, the ID of the next animation, the speed, the transition speed and the play type (loop, play once, play reverse, etc.) The same motion can be used for several entries but with different parameters: for example Knuckles' gliding animation and Max Heat Attack animation are the same motion, but played faster for the latter.

If you want to edit the actual motion data, you will have to modify them using [SA Tools](https://github.com/sonicretro/sa_tools) and the [Blender Add-on](https://github.com/Justin113D/BlenderSASupport). To edit Sonic's animations for example, head to `YourProject\CHRMODELS\___SONIC_ACTIONS`, take the animation you want to edit and follow the [[Animation Editing]] tutorial. Animations are named by their position inside CHRMODELS. In the tables below, you can find which is what by looking at the "ID CHRMODELS" columns.

Note that a few character animations are stored in the executable directly, if so you will have to extract them manually using _Split_ or _DataExtractor_ from [SA Tools](https://github.com/sonicretro/sa_tools). Also, some CHRMODELS motions are not put in the AnimData list: for example knuckles' upgrade sequences are taken directly from the CHRMODELS DLL by the "event".

To edit the currently playing animation in game you need to get the [[CharObj2|List-of-structures]] ("motionwk" internally) of your player. There is an array of CharObj2 pointers at `0x03B3CDF0`, one pointer per player (8 players, but only the first two are used). The 0x124 offset is the current animation ID, you should put the ID in the "ID INGAME" columns of the tables below. 

In code, you can simply do `CharObj2Ptrs[PlayerID]->AnimationThing->Index = AnimID`. And if you want to edit the next animation of an animation, you can do `SonicAnimData[AnimID].NextAnimation = NextAnimID`, put the same animation id and parameter "3" to loop.

Some animations are not in the gameplay animation list (AnimData), they can be adventure field animations, special animations, or unused ones.

On the _Character Select_ screen it uses different lists for every play (all found in CharSelDataList in the disassembly.) Each list is 4 entries long. The first is the idle animation, the second is the selected animation, the third is unknown and the forth is unused. Addresses to the individual lists will be stated below.

Characters are listed in their internal character index order:

1. [Sonic (Metal/Super Sonic)](#sonic)
    1. Sonic's gameplay animations
    2. Sky Chase plane animations
    3. Character Select
2. [Eggman (unused)](#eggman)
3. [Tails](#tails)
4. [Knuckles](#knuckles)
    1. Gameplay animations
    2. Other animations
    3. Character Select
5. [Tikal (unused)](#tikal)
6. [Amy](#amy)
    1. Gameplay animations
    2. Other animations
    3. Character Select
7. [Gamma](#gamma)
8. [Big](#big)

## Sonic
There is 146 animation entries for the player, and 147 different animations in the DLL.

CHRMODELS Slots 24, 25, 26 are empty.

### Gameplay animations
**Sonic & Metal Sonic (SADX)**
| ID INGAME | ID CHRMODELS | Description |
|-|-|-|
|0|1|Standing|
|1|122|Standing -> Surf Stance|
|2|123|Surf Stance|
|3|2|Looking around|
|4|120|Bored Comment|
|5|121|Bored Comment 2|
|6|120|Bored Comment 2 -> Standing|
|7|96|Standing on upward slope|
|8|97|Standing on downward slope|
|9|3|Walk 1|
|10|4|Walk 2|
|11|5|Walk 3|
|12|6|Run 1|
|13|18|Run 2|
|14|14|Jump (in air)/Spindash (on ground)|
|15|14|Roll|
|16|8|Spring flight|
|17|9|Spring flight -> Falling|
|18|10|Falling|
|19|11|Landing|
|20|7|Braking|
|21|12|Push (start)|
|22|13|Push (loop)|
|23|116|Take damage|
|24|117|Hurt landing|
|25|7|Braking|
|26|15|Caught in updraft|
|27|16|Hit wall|
|28|17|Hit wall recovery|
|29|22|Uncurl from rolling|
|30|20|Turn around|
|31|19|Skidding on slope|
|32|21|Spin Ball (no flash)|
|33|23|Pick up object|
|34|31|Object run|
|35|32|Object stop|
|36|33|Object turn around|
|37|34|Object stand|
|38|35|Object walk|
|39|8|Trampoline Flight|
|40|45|Trampoline Backflip|
|41|8|Trampoline Flight 2|
|42|46|Trampoline Flip 2|
|43|8|Trampoline Flight 3|
|44|44|Slip|
|45|47|Landing on trampoline|
|46|49|Slam into pillar/sign in Speed Highway 2|
|47|50|Hanging from helicopter/pulley|
|48|37|Pull|
|49|36|Shake Tree|
|50|124|Pick up object|
|51|125|Shake object|
|52|126|Stop shaking|
|53|42|Standing -> Pick up|
|54|43|Idle holding tree|
|55|27|object jump|
|56|28|object jump -> object fall|
|57|29|Object fall|
|58|30|Object landing|
|59|38|Throw object|
|60|39|Toss object|
|61|40|Air throw|
|62|41|Air toss|
|63|23|Put object down|
|64|119|Light dash flight|
|65|48|Ready to pull and riding in bumper car/rollercoaster|
|66|51|Climbing monkey bars|
|67|53|Hold onto monkey bars (left arm forward)|
|68|52|Hold onto monkey bars (right arm forward)|
|69|93|Climbing ladder|
|70|94|Shot from cannon|
|71|95|Slipping on ice|
|72|113|Jump panel flip|
|73|114|Flight to next jump panel|
|74|123|Standing on jump panel|
|75|100|Win level|
|76|101|Win -> Standing|
|77|42|Standing -> holding tree/rocket|
|78|43|holding tree/rocket|
|79|99|Holding horizontal rocket|
|80|98|Holding vertical rocket|
|81|103|Captured by Egg Keeper|
|82|116|Frozen by enemy (same as last frame of damage animation)|
|83|14|Spin|
|84|115|Breathe bubble|
|85|127|Drowning|
|86|116|Begin death animation (midair, same as taking damage)|
|87|118|Death animation|
|88|102|Sliding down water current|
|89|106|Sky Deck grasping cylinder|
|90|105|Sky Deck cylinder shimmy (Left)|
|91|104|Sky Deck cylinder shimmy (Right)|
|92|128|Slide down Sky Deck cylinder|
|93|129|Slide down Sky Deck cylinder -> Sky Deck grasping cylinder|
|94|91|Holding onto icicle|
|95|92|Slipping on icicle|
|96|87|Jumping from icicle|
|97|88|Flight from icicle|
|98|88|Latching onto icicle|
|99|89|Moving left on icicle|
|100|90|Moving right on icicle|
|101|90|Climbing icicle|
|102|62|Neutral on board|
|103|58|Braking right on board|
|104|59|Braking left on board|
|105|61|Falling with board from jump|
|106|60|Jumping with Board|
|107|54|Lean right on board|
|108|55|Lean left on board|
|109|56|Hit on board (moving left to right)|
|110|57|hit on board (moving right to left)|
|111|64|Falling with board from uneven terrain|
|112|65|Falling on board|
|113|66|Hit on board|
|114|67|Standing on board|
|115|68|Losing balance on board|
|116|69|Super-High Jump (Backflip)|
|117|70|Super-High Jump (Sideflip)|
|118|109|Super-High Jump (Sideflip with twist)|
|119|109|Super-High Jump (Alternate Sideflip with twist)|
|120|71|Ramp jump (horizontal spin)|
|121|107|Ramp jump (short horizontal spin)|
|122|108|Spin jump trick -> Falling on Board|
|123|72|Ramp jump (grabbing board on the left)|
|124|63|Crouch on board|
|125|14|Spin (Pinball tables)|
|126|135|Shower 1|
|127|136|Shower 2|
|128|137|Shower 3|
|129|134|Shake off water|
|130|145|Pet chao (SADX Only)|
|131|146|Pet chao loop (SADX Only)|
|132|147|Stop petting chao (SADX Only)|
|133|148|Whistle (SADX Only)|
|146|0|Metal Sonic Hover (SADX Only)|

**Super Sonic**
| ID INGAME SADX | ID IG DREAMCAST | ID CHRMODELS | Description |
|-|-|-|-|
|134|130|130|Standing|
|135|131|131|Standing->Moving 1|
|136|132|132|Moving 1|
|137|133|133|Moving 2|
|138|134|133|Moving 3|
|139|135|138|Spring Flight|
|140|136|139|Spring Flight->Falling|
|141|137|140|Falling|
|142|138|141|Landing|
|143|139|143|Victory|
|144|140|144|Victory->Standing|
|145|141|142|Jumping

### Sky chase animations
| ID CHRMODELS | Description |
|-|-|
|73|Turn left|
|74|Turn right|
|75|Damage 1|
|76|Damage 2|
|77|Full Left -> Leaned left|
|78|Full Right -> Leaned right|
|79|Leaned left|
|80|Leaned left -> Normal|
|81|Normal -> Up|
|82|Up -> Normal|
|83|Looping 1|
|84|Looping 2|
|85|Death 1|
|86|Lean left before missile|
|110|Death 2|
|111|Death 3|
|112|Unknown/unused|

### Character Select
Table at `0x3C5FF94`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 5|Walk 3|
|1|CHRMODELS 100|Win|
|2|sonic.exe 0x3C5E884|Unknown|
|3|||

## Knuckles
There is 115 animation entries for players, for 89 different animations in the DLL.

Slot 9 in CHRMODELS is empty.

### Gameplay animations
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
|39|40|Victory|
|40|41|Victory -> Standing|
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

### Other animations
| ID CHRMODELS | Description |
|-|-|
|29 - 34|Upgrade animations (looking at fists)|
|36|Climbing over something|
|38|Early climbing animation maybe|
|66|Hitting fists together (start)|
|67|Hitting fists together (loop)|
|68|Hitting fists together (stop)|
|80|Threatening pose (start)|
|81|Threatening pose (loop)|
|84|Walk|
|85|Falling, balancing arms & legs|

### Character Select
Table at `0x3C5FFA4`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 81|Threatening pose (loop)|
|1|CHRMODELS 40|Win|
|2|sonic.exe 0x3C5E874|Unknown|
|3|||

## Amy
There is 102 animation entry, for 80 different motions in CHRMODELS.

### Gameplay animations
|Anim ID|CHRMODELS|Description|Speed|Transition|Type|NextAnim|
|-|-|-|-|-|-|-|
|0|69|Main Stand|1.00|0.0625|Loop (3)|0|
|1|69|Stand fast (after jump)|2.00|0.25|Once (4)|2|
|2|69|Stand (?)|1.00|0.25|Loop (3)|2|
|3|69|Stand (?)|1.00|0.25|Once (4)|0|
|4|67|Bored comment (start)|0.25|0.25|Once (4)|5|
|5|68|Bored comment|0.25|0.25|Once (4)|6|
|6|67|Bored comment (stop)|0.25|0.25|Reverse (6)|0|
|7|53|Stand uphill|1.00|0.25|Loop (3)|7|
|8|54|Stand downhill|1.00|0.25|Loop (3)|8|
|9|70|Walk|3.40|0.25|9|9|
|10|44|Jog 1|1.40|0.25|9|10|
|11|45|Jog 2|1.00|0.25|9|11|
|12|46|Run|1.00|0.25|9|12|
|13|46|Run|1.00|0.25|9|13|
|14|4|Jump|0.20|0.25|10|14|
|15|69|Stand (?)|0.70|0.25|9|15|
|16|4|Spring flight (same as jump)|1.00|0.25|Loop (3)|16|
|17|5|Spring flight -> fall|1.00|0.12|Once (4)|18|
|18|6|Fall|1.00|0.25|Loop (3)|18|
|19|69|Stand|1.00|1.00|Once (4)|0|
|20|56|Brake|1.00|0.25|Once (4)|0|
|21|57|Brake turn|1.00|1.00|Once (4)|0|
|22|64|Hold|3.00|0.12|Once (4)|23|
|23|37|Push|1.00|0.25|Loop (3)|23|
|24|33|Hurt|1.00|0.25|Loop (3)|24|
|25|34|Hurt recover|1.00|0.25|Once (4)|0|
|26|35|Death (start)|1.00|0.25|Once (4)|27|
|27|36|Death (loop)|1.00|0.25|Loop (3)|27|
|28|56|Brake (again)|1.00|0.25|Loop (3)|28|
|29|69|Stand (?)|1.00|0.0625|Loop (3)|29|
|30|69|Stand (?)|1.00|0.25|Once (4)|31|
|31|69|Stand (?)|1.00|0.0625|Once (4)|0|
|32|66|Hang from balloon|0.20|0.0625|Loop (3)|32|
|33|26|Hold reel|1.00|0.25|Once (4)|34|
|34|27|Turn reel|1.00|0.25|12|34|
|35|72|Start balancing|1.00|0.25|Once (4)|36|
|36|73|Balancing|0.80|0.25|10|36|
|37|7|Drowning|0.50|1.00|5|37|
|38|8|Take barrel|1.00|1.00|Once (4)|39|
|39|9|Put barrel (on)|1.00|1.00|Once (4)|0|
|40|10|Walk in barrel|1.00|1.00|Loop (3)|40|
|41|9|Put barrel (off)|1.00|1.00|12|41|
|42|29|Winning pose|0.50|1.00|5|42|
|43|22|Hold object (start)|1.00|0.50|Once (4)|47|
|44|18|Walk with object|1.00|0.50|Loop (3)|44|
|45|23|Brake with object|1.00|0.50|Once (4)|47|
|46|24|Brake turn with object|1.00|0.50|Once (4)|47|
|47|19|Hold object|0.00|0.50|Loop (3)|47|
|48|20|Heavy walk with object|1.00|0.50|Loop (3)|48|
|49|4|Spring flight (again)|1.00|0.25|Loop (3)|16|
|50|5|Spring flight -> fall (again)|1.00|0.50|Once (4)|18|
|51|4|Spring flight (again)|1.00|0.25|Loop (3)|16|
|52|5|Spring flight -> fall (again)|1.00|0.50|Once (4)|18|
|53|6|Fall (again)|1.00|0.25|Loop (3)|16|
|54|4|Spring flight (again)|1.00|0.50|Once (4)|16|
|55|66|Hang from hook|0.50|0.50|Loop (3)|55|
|56|61|Pull|1.00|0.50|Loop (3)|56|
|57|55|Hold tree|0.50|0.50|Loop (3)|57|
|58|11|Shake object/chao (start)|0.50|0.50|Once (4)|59|
|59|12|Shake object/chao|0.50|0.50|Loop (3)|59|
|60|13|Shake object/chao (stop)|0.50|0.50|Once (4)|47|
|61|64|Holding (start)|1.00|0.50|Once (4)|62|
|62|65|Holding (loop)|1.00|0.50|Loop (3)|62|
|63|14|Jump flight with object|1.00|0.50|Loop (3)|63|
|64|15|Jump flight object transition|1.00|0.50|Once (4)|65|
|65|16|Fall with object|1.00|0.50|Loop (3)|65|
|66|17|Landing with object|1.00|0.50|Once (4)|47|
|67|62|Throw object (ground)|1.00|0.50|Once (4)|0|
|68|63|Put down object (ground)|1.00|0.50|Once (4)|0|
|69|62|Throw object (air)|1.00|0.50|Once (4)|18|
|70|63|Put down object (air)|1.00|0.50|Once (4)|18|
|71|22|Take object|1.00|1.00|Reverse (6)|0|
|72|21|Ladder (up & down in code)|0.50|1.00|12|72|
|73|4|Spring flight (again)|1.00|0.25|Loop (3)|73|
|74|69|Stand (?)|1.00|0.25|Loop (3)|74|
|75|42|Dizziness|1.00|0.25|Loop (3)|75|
|76|sonic.exe 0x3C5D538|Bumper Car|1.00|0.25|Loop (3)|76|
|77|64|Grab rocket (start), same as holding start|1.00|0.12|Once (4)|78|
|78|65|Grab rocket (loop), same as holding loop|1.00|0.12|Loop (3)|78|
|79|39|Hold horizontal rocket|1.00|0.12|Loop (3)|79|
|80|38|Hold vertical rocket|1.00|0.12|Loop (3)|80|
|81|76|Begin petting chao|1.00|1.00|Once (4)|82|
|82|77|Petting chao|0.50|1.00|Loop (3)|82|
|83|78|Stop petting chao|1.00|1.00|Once (4)|0|
|84|79|Whistle|1.00|1.00|Once (4)|0|
|85|0|Hammer Attack (start)|1.00|0.25|Once (4)|86|
|86|1|Hammer Attack|1.00|0.25|Once (4)|88|
|87|2|Hammer Attack (stop)|1.00|0.25|Once (4)|0|
|88|3|Hammer Spin Still|1.00|0.25|Once (4)|89|
|89|40|Hammer Spin Turn|1.00|0.25|10|89|
|90|41|Hammer Spin Attack|1.00|0.25|10|90|
|91|42|Hammer Spin Dizziness|0.50|0.25|Loop (3)|91|
|92|43|Walk with dizziness|3.00|0.25|9|92|
|93|47|Hammer somersault start|1.00|0.25|Once (4)|94|
|94|48|Hammer somersault attack|1.00|0.25|Once (4)|95|
|95|50|Hammer somersault trick 1|1.00|0.25|Once (4)|96|
|96|51|Hammer somersault trick 2|1.00|0.25|Once (4)|97|
|97|52|Hammer somersault trick 3|1.00|0.25|Once (4)|95|
|98|49|Landing|1.00|0.25|Once (4)|18|
|99|25|Hammer Jump|1.00|0.25|Once (4)|100|
|100|6|Fall (after Hammer Jump)|1.00|0.25|Loop (3)|100|
|101|49|Landing (after Hammer Jump)|1.00|0.25|Once (4)|18|

### Other animations
| ID CHRMODELS | Description |
|-|-|
|28|Falling down on her knees|
|30|Shaking her head -> hitting the ground with her shoe.|
|31|Hitting ground with her shoe with anger|
|32|Stops hitting the ground with her shoe|
|59|Crawling amy|
|60|Crawling amy -> standing|
|71|Amy falling, balancing arms & legs|
|74|Empty animation 1|
|75|Empty animation 2|

### Character Select
Table at `0x3C5FFD8`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 70|Walk|
|1|CHRMODELS 29|Win|
|2|sonic.exe 0x3C5E87C|Unknown|
|3|||