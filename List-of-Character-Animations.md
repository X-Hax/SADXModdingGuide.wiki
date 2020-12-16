Most character animations ("motions") are in CHRMODELS.DLL.

If you want to edit the motion data, you will have to modify them by following the [[Animation Editing]] tutorial with the animation file you want to edit. In SA Tools, character animations are split in `YourProject\CHRMODELS\___XXX_ACTIONS` where XXX is the character's internal name. Animations are named by their position inside CHRMODELS. In the tables below, you can find which is what by looking at the `DLL ID` columns.

Most character animations are put into the **GamePlay Animation Tables** of the characters. These are tables of [[AnimData|List-of-structures]] entries: an entry contains a pointer to the [[NJS_ACTION|List-of-structures]] (motion data) and additional parameters such as _speed_, _play mode_ or _next animation_. The list below show the content of these tables, with the CHRMODEL ID of the motion if you want to edit it with the tutorial aforementioned.

To edit the currently playing animation in game you need to get the [[CharObj2|List-of-structures]] of your player. There is an array of CharObj2 pointers at `0x03B3CDF0`, one pointer per player (8 players, but only the first two are used). The 0x124 offset is the current animation ID, you should put the ID of the `Anim ID` columns in the tables below. 

In code, you can simply do `CharObj2Ptrs[PlayerID]->AnimationThing->Index = AnimID`. And if you want to edit the next animation of an animation, you can do `SonicAnimData[AnimID].NextAnimation = NextAnimID`, put property "3" to loop (see [properties](#properties).)

**Notes:**
* The same motion can be used several times in GamePlay tables but with different parameters (ie. Knuckles' gliding and Max Heat Attack animation are the same motion, but played faster for the latter.) 
* A few character animations are stored in the executable, you will need _Split_ or _DataExtractor_ from [SA Tools](https://github.com/sonicretro/sa_tools) to get them.
* For the character select the game uses a null-terminated array of [[NJS_ACTION|List-of-structures]] pointers for each character. The first animation is the idle animation, other animations are played one by one until it reaches the end of the array. You will find the array addresses below.

Characters are listed in their internal character index order.

1. [Sonic (Metal/Super Sonic)](#sonic)
2. [Eggman (unused)](#eggman)
3. [Tails](#tails)
4. [Knuckles](#knuckles)
5. [Tikal (unused)](#tikal)
6. [Amy](#amy)
7. [Gamma](#gamma)
8. [Big](#big)
9. [Properties](#properties)

## Sonic
There are 146 animation entries for the player, and 147 different animations in the DLL.

CHRMODELS Slots 24, 25, 26 are empty.

### Gameplay animations

Located at `0x3C56210`, in code you can use `SonicAnimData`

**Sonic & Metal Sonic (SADX)**
|Anim ID|DLL ID|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|1|Standing|0.50|0.0625|Loop (3)|0|
|1|122|Standing -> Surf Stance|0.25|0.25|Once (4)|2|
|2|123|Surf Stance|0.25|0.25|Loop (3)|2|
|3|2|Looking around|1.00|0.25|Once (4)|0|
|4|120|Bored Comment|0.25|0.25|Once (4)|5|
|5|121|Bored Comment 2|0.25|0.25|Once (4)|6|
|6|120|Bored Comment 2 -> Standing|0.25|0.25|Reverse (6)|0|
|7|96|Standing on upward slope|1.00|0.25|Loop (3)|7|
|8|97|Standing on downward slope|1.00|0.25|Loop (3)|8|
|9|3|Walk 1|3.40|0.25|Use input (10)|9|
|10|4|Walk 2|1.40|0.25|Use input (10)|10|
|11|5|Walk 3|0.80|0.25|Use input (10)|11|
|12|6|Run 1|0.50|0.25|Use input (10)|12|
|13|18|Run 2|0.50|0.50|Use input, slow (9)|13|
|14|14|Jump (in air)/Spindash (on ground)|0.20|0.25|Use input (10)|14|
|15|14|Roll|0.70|0.25|Use input, slow (9)|15|
|16|8|Spring flight|1.00|0.25|Loop (3)|16|
|17|9|Spring flight -> Falling|1.00|0.12|Once (4)|18|
|18|10|Falling|1.00|0.25|Loop (3)|18|
|19|11|Landing|1.00|1.00|Once (4)|0|
|20|7|Braking|1.00|0.25|Once (4)|0|
|21|12|Push (start)|3.00|0.12|Once (4)|22|
|22|13|Push (loop)|1.00|0.25|Loop (3)|22|
|23|116|Take damage|1.00|1.00|Once -> stop (5)|23|
|24|117|Hurt landing|1.00|1.00|Once (4)|0|
|25|7|Braking|1.00|0.25|Loop (3)|25|
|26|15|Caught in updraft|1.00|0.0625|Loop (3)|26|
|27|16|Hit wall|1.00|0.50|Once (4)|28|
|28|17|Hit wall recovery|1.00|0.0625|Once (4)|0|
|29|22|Uncurl from rolling|1.00|0.0625|Once (4)|1|
|30|20|Turn around|0.90|1.00|Once (4)|0|
|31|19|Skidding on slope|1.00|0.0625|Loop (3)|31|
|32|21|Spin Ball (no flash)|1.00|0.50|Loop (3)|32|
|33|23|Pick up object|1.00|0.50|Once (4)|37|
|34|31|Object run|1.00|0.50|Loop (3)|34|
|35|32|Object stop|1.00|0.50|Once (4)|37|
|36|33|Object turn around|1.00|0.50|Once (4)|37|
|37|34|Object stand|0.00|0.50|Loop (3)|37|
|38|35|Object walk|1.00|0.50|Loop (3)|38|
|39|8|Trampoline Flight|1.00|0.25|Loop (3)|16|
|40|45|Trampoline Backflip|1.00|0.50|Once (4)|18|
|41|8|Trampoline Flight 2|1.00|0.25|Loop (3)|16|
|42|46|Trampoline Flip 2|1.00|0.50|Once (4)|18|
|43|8|Trampoline Flight 3|1.00|0.25|Loop (3)|16|
|44|44|Slip|1.00|0.50|Once (4)|16|
|45|47|Landing on trampoline|1.00|0.50|Once (4)|16|
|46|49|Slam into pillar/sign in Speed Highway 2|0.50|0.50|Once (4)|9|
|47|50|Hanging from helicopter/pulley|0.50|0.50|Loop (3)|47|
|48|37|Pull|1.00|0.50|Loop (3)|48|
|49|36|Shake Tree|0.50|0.50|Loop (3)|49|
|50|124|Pick up object|0.50|0.50|Once (4)|51|
|51|125|Shake object|0.50|0.50|Loop (3)|51|
|52|126|Stop shaking|0.50|0.50|Once (4)|37|
|53|42|Standing -> Pick up|0.50|0.50|Once (4)|54|
|54|43|Idle holding tree|0.50|0.50|Loop (3)|54|
|55|27|object jump|1.00|0.50|Loop (3)|55|
|56|28|object jump -> object fall|1.00|0.50|Once (4)|57|
|57|29|Object fall|1.00|0.50|Loop (3)|57|
|58|30|Object landing|1.00|0.50|Once (4)|37|
|59|38|Throw object|1.00|0.50|Once (4)|0|
|60|39|Toss object|1.00|0.50|Once (4)|0|
|61|40|Air throw|1.00|0.50|Once (4)|18|
|62|41|Air toss|1.00|0.50|Once (4)|18|
|63|23|Put object down|1.00|1.00|Reverse (6)|0|
|64|119|Light dash flight|1.00|1.00|Loop (3)|31|
|65|48|Ready to pull and riding in bumper car/rollercoaster|0.30|1.00|Once -> stop (5)|65|
|66|51|Climbing monkey bars|1.00|1.00|Manual (12)|66|
|67|53|Hold onto monkey bars (left arm forward)|0.25|0.25|Loop (3)|67|
|68|52|Hold onto monkey bars (right arm forward)|0.25|0.25|Loop (3)|68|
|69|93|Climbing ladder|1.00|1.00|Manual (12)|69|
|70|94|Shot from cannon|0.50|1.00|Loop (3)|70|
|71|95|Slipping on ice|2.00|0.50|Use input, slow (9)|71|
|72|113|Jump panel flip|1.00|1.00|Once (4)|74|
|73|114|Flight to next jump panel|2.00|1.00|Once -> stop (5)|73|
|74|123|Standing on jump panel|1.00|0.25|Loop (3)|74|
|75|100|Win level|1.00|0.50|Once -> stop (5)|75|
|76|101|Win -> Standing|1.00|0.50|Once (4)|0|
|77|42|Standing -> holding tree/rocket|1.00|0.12|Once (4)|78|
|78|43|holding tree/rocket|1.00|0.12|Loop (3)|78|
|79|99|Holding horizontal rocket|1.00|0.12|Loop (3)|79|
|80|98|Holding vertical rocket|1.00|0.12|Loop (3)|80|
|81|103|Captured by Egg Keeper|1.00|0.12|Loop (3)|81|
|82|116|Frozen by enemy (same as last frame of damage animation)|15.00|1.00|Once -> stop (5)|82|
|83|14|Spin|0.20|1.00|Use input (10)|83|
|84|115|Breathe bubble|0.25|1.00|Once (4)|18|
|85|127|Drowning|0.50|1.00|Once -> stop (5)|85|
|86|116|Begin death animation (midair, same as taking damage)|1.00|1.00|Once -> stop (5)|86|
|87|118|Death animation|1.00|0.25|Once -> stop (5)|87|
|88|102|Sliding down water current|1.00|0.12|Loop (3)|88|
|89|106|Sky Deck grasping cylinder|0.50|0.25|Loop (3)|89|
|90|105|Sky Deck cylinder shimmy (Left)|2.00|0.25|Loop (3)|90|
|91|104|Sky Deck cylinder shimmy (Right)|2.00|0.25|Loop (3)|91|
|92|128|Slide down Sky Deck cylinder|0.50|0.25|Once -> stop (5)|92|
|93|129|Slide down Sky Deck cylinder -> Sky Deck grasping cylinder|0.50|0.25|Once (4)|89|
|94|91|Holding onto icicle|0.50|0.25|Loop (3)|94|
|95|92|Slipping on icicle|1.00|0.25|Once (4)|94|
|96|87|Jumping from icicle|1.00|1.00|Once (4)|97|
|97|88|Flight from icicle|1.00|1.00|Manual (12)|97|
|98|88|Latching onto icicle|1.00|1.00|Once (4)|94|
|99|89|Moving left on icicle|1.00|0.25|Loop (3)|99|
|100|90|Moving right on icicle|1.00|0.25|Loop (3)|100|
|101|90|Climbing icicle|1.00|0.25|Loop (3)|101|
|102|62|Neutral on board|1.00|0.0625|Loop (3)|102|
|103|58|Braking right on board|1.00|0.12|Once -> stop (5)|103|
|104|59|Braking left on board|1.00|0.12|Once -> stop (5)|104|
|105|61|Falling with board from jump|1.00|0.0625|Once (4)|111|
|106|60|Jumping with Board|1.00|0.25|Once (4)|105|
|107|54|Lean right on board|1.00|1.00|Manual (12)|107|
|108|55|Lean left on board|1.00|1.00|Manual (12)|108|
|109|56|Hit on board (moving left to right)|1.00|1.00|Once (4)|114|
|110|57|hit on board (moving right to left)|1.00|1.00|Once (4)|114|
|111|64|Falling with board from uneven terrain|1.00|0.50|Once (4)|112|
|112|65|Falling on board|0.30|0.50|Loop (3)|112|
|113|66|Hit on board|1.00|0.50|Once (4)|102|
|114|67|Standing on board|1.00|0.0625|Loop (3)|114|
|115|68|Losing balance on board|1.00|0.0625|Once (4)|102|
|116|69|Super-High Jump (Backflip)|0.85|0.0625|Once (4)|112|
|117|70|Super-High Jump (Sideflip)|0.85|0.0625|Once (4)|112|
|118|109|Super-High Jump (Sideflip with twist)|0.85|0.0625|Once (4)|112|
|119|109|Super-High Jump (Alternate Sideflip with twist)|0.85|0.0625|Reverse (6)|112|
|120|71|Ramp jump (horizontal spin)|1.00|1.00|Once (4)|121|
|121|107|Ramp jump (short horizontal spin)|1.00|1.00|Once (4)|122|
|122|108|Spin jump trick -> Falling on Board|1.00|0.25|Once (4)|112|
|123|72|Ramp jump (grabbing board on the left)|1.50|0.25|Once (4)|112|
|124|63|Crouch on board|1.50|0.25|Loop (3)|124|
|125|14|Spin (Pinball tables)|0.20|0.25|Use input (10)|125|
|126|135|Shower 1|0.25|0.25|Once (4)|127|
|127|136|Shower 2|0.25|0.25|Loop (3)|127|
|128|137|Shower 3|0.25|0.25|Once (4)|0|
|129|134|Shake off water|0.50|0.25|Once (4)|0|
|130|145|Pet chao (SADX Only)|1.00|1.00|Once (4)|131|
|131|146|Pet chao loop (SADX Only)|0.50|1.00|Loop (3)|131|
|132|147|Stop petting chao (SADX Only)|1.00|1.00|Once (4)|0|
|133|148|Whistle (SADX Only)|1.00|1.00|Once (4)|0|
|146|0|Metal Sonic Hover (SADX Only)|0.50|0.25|Loop (3)|146|

**Super Sonic**
|Anim ID|DC ID|CHRMODELS|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|-|
|134|130|130|Standing|0.25|0.0625|Loop (3)|134|
|135|131|131|Standing->Moving 1|0.50|0.25|Loop (3)|135|
|136|132|132|Moving 1|0.50|0.25|Loop (3)|136|
|137|133|133|Moving 2|0.50|0.25|Loop (3)|137|
|138|134|133|Moving 3|0.50|0.25|Loop (3)|138|
|139|135|138|Spring Flight|1.00|0.25|Loop (3)|139|
|140|136|139|Spring Flight->Falling|1.00|0.12|Once (4)|141|
|141|137|140|Falling|1.00|0.25|Loop (3)|141|
|142|138|141|Landing|1.00|1.00|Once (4)|134|
|143|139|143|Victory|1.00|0.50|Once -> stop (5)|143|
|144|140|144|Victory->Standing|1.00|0.50|Once (4)|134|
|145|141|142|Jumping|0.20|0.25|Use input (10)|145|

### Other animations

| CHRMODELS | Description |
|-|-|
|73-112|Old Sky Chase animations?|

### Character Select
Table at `0x3C5FF94`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 5|Walk 3|
|1|CHRMODELS 100|Win|
|2|sonic.exe 0x3C5E884|Win stance|

## Eggman
Eggman is an actual character object just like Sonic or Tails, and as so it has basic abilities like moving or jumping. However, Eggman is not playable so the code (and an animation) for that ends up not used. See [[List of Character Event Animations]] for Eggman's event animations.

There are 25 AnimData entries located at 0x38F3CE0, for 5 different animation.

|Anim ID|SONIC.EXE|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|0x89E254|Standing|1.00|1.00|Loop (3)|0|
|1|0x89E254|Standing|1.00|1.00|Once (4)|2|
|2|0x89E254|Standing|1.00|1.00|Loop (3)|2|
|3|0x89E254|Standing|1.00|1.00|Once (4)|0|
|4|0x8A094C|Walk|1.00|1.00|Loop (3)|4|
|5|0x8A094C|Walk|1.00|1.00|Loop (3)|5|
|6|0x8A3564|Run|1.00|1.00|Loop (3)|6|
|7|0x8A3564|Run|1.00|1.00|Loop (3)|7|
|8|0x8A3564|Run|1.00|1.00|Loop (3)|8|
|9|0x89E254|Standing (placeholder)|1.00|1.00|Use input (10)|9|
|10|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|10|
|11|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|11|
|12|0x89E254|Standing (placeholder)|1.00|1.00|Once (4)|13|
|13|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|13|
|14|0x89E254|Standing (placeholder)|1.00|1.00|Once (4)|0|
|15|0x8A513C|Brake|1.00|1.00|Once (4)|0|
|16|0x8A6BF4|Brake turn|1.00|1.00|Once (4)|0|
|17|0x89E254|Standing (placeholder)|1.00|1.00|Once (4)|18|
|18|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|18|
|19|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|0|
|20|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|20|
|21|0x89E254|Standing (placeholder)|1.00|1.00|Loop (3)|21|
|22|0x89E254|Standing (placeholder)|1.00|1.00|Once (4)|23|
|23|0x89E254|Standing (placeholder)|1.00|1.00|Once (4)|0|
|24||Empty animation data|0.00|0.00|0|0|

## Tails
There are 135 animations for a total of 109 animations in CHRMODELS.DLL.

ID 84, 89, 90, 98 and 99 in CHRMODELS are unused.

### Gameplay animations

Located at `0x3C49D90`, in code you can use `TailsAnimData`.

|Anim ID|DLL ID|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|79|Stand|0.50|0.0625|Loop (3)|0|
|1|79|Stand (landing)|2.00|0.25|Once (4)|2|
|2|79|Stand (after landing)|1.00|0.25|Loop (3)|2|
|3|79|Stand (?)|1.00|0.25|Once (4)|0|
|4|96|Look Around (start)|0.25|0.25|Once (4)|5|
|5|97|Look Around|0.25|0.25|Once (4)|6|
|6|96|Look Around (stop)|0.25|0.25|Reverse (6)|0|
|7|82|Standing uphill|1.00|0.25|Loop (3)|7|
|8|83|Standing downhill|1.00|0.25|Loop (3)|8|
|9|80|Walk 1|3.40|0.25|Use input, slow (9)|9|
|10|47|Walk 2|1.40|0.25|Use input, slow (9)|10|
|11|47|Walk 3 (tail effect)|1.00|0.25|Use input, slow (9)|11|
|12|48|Run 1|1.00|0.25|Use input, slow (9)|12|
|13|48|Run 2|1.00|0.25|Use input, slow (9)|13|
|14|64|Jump/Spin (spin is unused)|0.40|0.25|Use input (10)|14|
|15|64|Roll|0.70|0.25|Use input, slow (9)|15|
|16|65|Spinball|1.00|0.50|Loop (3)|16|
|17|11|Spring flight|1.00|0.25|Loop (3)|17|
|18|12|Spring flight -> fall|1.00|0.12|Once (4)|19|
|19|13|Fall|1.00|0.25|Loop (3)|19|
|20|14|Land|1.00|1.00|Once (4)|0|
|21|67|Brake|1.00|0.25|Once (4)|0|
|22|68|Brake turn|1.00|1.00|Once (4)|0|
|23|80|Walk (?)|1.00|0.0625|Loop (3)|23|
|24|74|Push (start)|3.00|0.12|Once (4)|25|
|25|43|Push|1.00|0.25|Loop (3)|25|
|26|35|Hurt|1.00|1.00|Once -> stop (5)|26|
|27|36|Hurt recover|1.00|0.12|Once (4)|1|
|28|37|Dying|1.00|0.12|Once -> stop (5)|28|
|29|38|Dying (head shaking)|1.00|0.12|Loop (3)|29|
|30|85|Drowning (start)|0.25|1.00|Once (4)|19|
|31|85|Drowning (end)|0.50|1.00|Once -> stop (5)|31|
|32|67|Brake again|1.00|0.25|Loop (3)|32|
|33|46|Tumbling|1.00|0.0625|Loop (3)|33|
|34|15|Tumbling -> sit|1.00|0.25|Once (4)|35|
|35|16|Sit -> get up|1.00|0.0625|Once (4)|0|
|36|66|Lying -> get up|1.00|0.0625|Once (4)|0|
|37|17|Fly|0.30|0.0625|Loop (3)|37|
|38|18|Fly max height|0.40|1.00|Once (4)|39|
|39|19|Fly descend|0.50|0.0625|Loop (3)|39|
|40|20|Another fly|0.30|0.0625|Loop (3)|40|
|41|20|Another fly|0.30|0.0625|Loop (3)|41|
|42|19|Fly exhausted|0.50|0.0625|Loop (3)|42|
|43|0|Tail attack|1.00|0.12|Once (4)|0|
|44|3|SpinAttack 1|1.00|0.12|Once (4)|0|
|45|4|SpinAttack 2|1.00|0.12|Once (4)|0|
|46|5|SpinAttack 3|1.00|0.12|Once (4)|0|
|47|6|SpinAttack 4|1.00|0.12|Once (4)|0|
|48|7|SpinAttack 5|1.00|0.12|Once (4)|0|
|49|8|SpinAttack 6|1.00|0.12|Once (4)|0|
|50|9|SpinAttack 7|1.00|0.12|Once (4)|0|
|51|10|SpinAttack 8|1.00|0.12|Once (4)|0|
|52|1|SpinAttack 9|1.00|0.12|Once (4)|0|
|53|2|SpinAttack 10|1.00|0.12|Once (4)|0|
|54|39|Victory|1.00|0.50|Once -> stop (5)|54|
|55|40|Victory -> stand|1.00|0.50|Once (4)|0|
|56|41|Loosing (start)|1.00|0.50|Once (4)|57|
|57|42|Loosing (loop)|1.00|0.50|Loop (3)|57|
|58|25|Pick up object|1.00|0.50|Once (4)|62|
|59|26|Walk with object|1.00|0.50|Loop (3)|59|
|60|27|Brake with object|1.00|0.50|Once (4)|62|
|61|28|Brake turn with object|1.00|0.50|Once (4)|62|
|62|29|Hold object|0.00|0.50|Loop (3)|62|
|63|30|Walk with object 2|1.00|0.50|Loop (3)|63|
|64|11|Spring flight (?)|1.00|0.25|Loop (3)|17|
|65|12|Flight -> fall (?)|1.00|0.50|Once (4)|19|
|66|11|Spring flight (?)|1.00|0.25|Loop (3)|17|
|67|12|Flight -> fall (?)|1.00|0.50|Once (4)|19|
|68|13|Fall|1.00|0.25|Loop (3)|17|
|69|11|Spring flight (?)|1.00|0.50|Once (4)|17|
|70|14|Landing (?)|1.00|0.50|Once (4)|17|
|71|79|Stand (?)|0.50|0.50|Once (4)|9|
|72|79|Stand (?)|0.50|0.50|Loop (3)|72|
|73|71|Pull object|1.00|0.50|Loop (3)|73|
|74|63|Shake tree|0.50|0.50|Loop (3)|74|
|75|86|Shake (start)|0.50|0.50|Once (4)|76|
|76|87|Shake (loop)|0.50|0.50|Loop (3)|76|
|77|88|Shake (stop)|0.50|0.50|Once (4)|62|
|78|74|Grab|1.00|0.50|Once (4)|79|
|79|75|Grab (stationary)|1.00|0.50|Loop (3)|79|
|80|25|Take object (?)|1.00|0.50|Loop (3)|80|
|81|25|Take object (?)|1.00|0.50|Once (4)|82|
|82|25|Take object (?)|1.00|0.50|Loop (3)|82|
|83|25|Take object|1.00|0.50|Once (4)|62|
|84|72|Throw object far|1.00|0.50|Once (4)|0|
|85|73|Throw object|1.00|0.50|Once (4)|0|
|86|72|Throw object far (air)|1.00|0.50|Once (4)|19|
|87|73|Throw object (air)|1.00|0.50|Once (4)|19|
|88|25|Put down object|1.00|1.00|Reverse (6)|0|
|89|sonic.exe 0x3C5D540|Bumper Car|0.30|1.00|Once -> stop (5)|89|
|90|78|Monkey bars|0.30|1.00|Manual (12)|90|
|91|77|Monkey bars (stationary left)|0.25|0.25|Loop (3)|91|
|92|76|Monkey bars (stationary right)|0.25|0.25|Loop (3)|92|
|93|31|Ladder up|0.50|1.00|Manual (12)|93|
|94|81|Ladder|0.50|1.00|Loop (3)|94|
|95|11|Launch from cannon|1.00|0.25|Loop (3)|95|
|96|79|Stand again (?)|1.00|0.25|Loop (3)|96|
|97|74|Look Around again (?)|1.00|0.12|Once (4)|98|
|98|75|Grab stationary again (?)|1.00|0.12|Loop (3)|98|
|99|45|Vertical rocket|1.00|0.12|Loop (3)|99|
|100|44|Horizontal rocket|1.00|0.12|Loop (3)|100|
|101|35|Hurt again (?)|15.00|1.00|Once -> stop (5)|101|
|102|34|Hold SkyDeck cylinder|0.50|0.25|Loop (3)|102|
|103|33|Go left on SD cylinder|2.00|0.25|Loop (3)|103|
|104|32|Go right on SD cylinder|2.00|0.25|Loop (3)|104|
|105|91|Slip from SD cylinder|0.50|0.25|Once -> stop (5)|105|
|106|92|Slip -> hold SD cylinder|0.50|0.25|Once (4)|102|
|107|51|Board|1.00|0.0625|Loop (3)|107|
|108|51|Board (?)|1.00|0.12|Once -> stop (5)|108|
|109|51|Board (?)|1.00|0.12|Once -> stop (5)|109|
|110|54|Board jump|1.00|0.0625|Once (4)|116|
|111|53|Board flying|1.00|0.25|Once (4)|110|
|112|58|Lean right on board|1.00|1.00|Manual (12)|112|
|113|56|Lean left on board|1.00|1.00|Manual (12)|113|
|114|57|Board shaken|1.00|1.00|Once (4)|119|
|115|55|Board shaken|1.00|1.00|Once (4)|119|
|116|49|Board fall|0.30|0.50|Loop (3)|117|
|117|49|Board fall|0.30|0.50|Loop (3)|117|
|118|50|Board hurt|1.00|0.50|Once (4)|107|
|119|51|Board slow|1.00|0.0625|Loop (3)|119|
|120|51|Board slow|1.00|0.0625|Once (4)|107|
|121|61|Board trick 1|0.80|0.0625|Once (4)|117|
|122|62|Board trick 2|1.10|0.0625|Once (4)|117|
|123|59|Board trick 3|1.50|1.00|Once (4)|124|
|124|59|Board trick 3, 2nd time|1.50|1.00|Once (4)|125|
|125|59|Board trick 3, 3rd time|1.50|0.25|Once (4)|117|
|126|60|Board crouch|1.50|0.25|Once (4)|117|
|127|52|Board (?)|1.50|0.25|Loop (3)|127|
|128|64|Spin for something else (?)|0.20|0.25|Use input (10)|128|
|129|79|Stand (?)|0.25|0.25|Once (4)|130|
|130|79|Stand (?)|0.25|0.25|Loop (3)|130|
|131|79|Stand (?)|0.25|0.25|Once (4)|0|
|132|110|Pet chao (start)|1.00|1.00|Once (4)|133|
|133|111|Pet chao (loop)|0.50|1.00|Loop (3)|133|
|134|112|Pet chao (end)|1.00|1.00|Once (4)|0|
|135|113|Whistle|1.00|1.00|Once (4)|0|

### Other animations

| CHRMODELS | Description |
|-|-|
|69|Lying on stomach|
|70|Lying on stomach -> sit|
|100-109|Old Sky Chase anims?|

### Character Select
Table at `0x3C5FF84`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 17|Fly|
|1|CHRMODELS 39|Win|
|2|sonic.exe 0x3C5E89C|Win stance|

## Knuckles
There are 115 animation entries for players, for 89 different animations in the DLL.

Slot 9 in CHRMODELS is empty.

### Gameplay animations

Located at `0x3C532A0`.

|Anim ID|DLL ID|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|82|Standing|1.00|0.0625|Loop (3)|0|
|1|82|Fast standing (after Max Heat Attack)|2.00|0.25|Once (4)|2|
|2|82|Fast standing (after Max Heat Attack) + fast transition|1.00|0.25|Loop (3)|2|
|3|82|Fast standing + faster transition|1.00|0.25|Once (4)|0|
|4|78|Idle/bored comment (start)|0.25|0.25|Once (4)|5|
|5|79|Idle/bored comment|0.25|0.25|Once (4)|6|
|6|78|Idle/bored comment (end), start one but reversed|0.25|0.25|Reverse (6)|0|
|7|58|Standing uphill|1.00|0.25|Loop (3)|7|
|8|59|Standing downhill|1.00|0.25|Loop (3)|8|
|9|83|Walking|3.40|0.25|Use input, slow (9)|9|
|10|56|Jog|1.40|0.25|Use input, slow (9)|10|
|11|56|Fast jog|1.00|0.25|Use input, slow (9)|11|
|12|57|Run|1.00|0.25|Use input, slow (9)|12|
|13|57|Run faster|1.00|0.25|Use input, slow (9)|13|
|14|61|Jumping|0.20|0.25|Use input (10)|14|
|15|61|Rolling (same anim as 14)|0.70|0.25|Use input, slow (9)|15|
|16|62|Duplicate roll/jump anim|1.00|0.50|Loop (3)|16|
|17|4|Spring flight|1.00|0.25|Loop (3)|17|
|18|5|Spring flight -> fall transition|1.00|0.12|Once (4)|19|
|19|6|Fall|1.00|0.25|Loop (3)|19|
|20|7|Landing|1.00|1.00|Once (4)|0|
|21|64|Brake|1.00|0.25|Once (4)|0|
|22|65|Brake and turnaround|1.00|1.00|Once (4)|0|
|23|72|Push (start)|3.00|0.12|Once (4)|24|
|24|51|Push (loop)|3.00|0.25|Loop (3)|24|
|25|43|Hurt|1.00|0.25|Loop (3)|25|
|26|44|Get up from hurt|1.00|0.25|Once (4)|0|
|27|45|Death (start)|1.00|0.25|Once (4)|28|
|28|46|Death (loop)|1.00|0.25|Loop (3)|28|
|29|64|Brake (slow)|1.00|0.25|Loop (3)|29|
|30|55|Caught in updraft|1.00|0.0625|Loop (3)|30|
|31|10|Dazed 1|1.00|0.25|Once (4)|32|
|32|11|Dazed 2|1.00|0.0625|Once (4)|0|
|33|63|Uncurl from roll|1.00|0.0625|Once (4)|0|
|34|61|Rolling after glide cancel|0.15|0.25|Once (4)|14|
|35|15|Gliding (ID for Max Heat Attack)|1.50|0.50|Loop (3)|35|
|36|sonic.exe 0x3C5D528|Unknown|0.15|0.25|Loop (3)|36|
|37|43|Hurt|15.00|1.00|Once -> stop (5)|37|
|38|9|Drowning|0.50|1.00|Once -> stop (5)|38|
|39|40|Victory|1.00|0.50|Once -> stop (5)|39|
|40|41|Victory -> Standing|1.00|0.50|Once (4)|0|
|41|0|Digging (begin)|0.70|0.25|Once (4)|42|
|42|1|Digging (loop)|2.00|0.25|Loop (3)|42|
|43|2|Emerging from digging|1.00|0.25|Loop (3)|43|
|44|3|Jump from digging|1.00|0.12|Once (4)|19|
|45|0|Failed digging (begin digging looped once)|0.70|0.25|Manual (12)|0|
|46|35|Climbing up/down|1.60|0.25|Use input, slow (9)|46|
|47|42|Climb left|1.60|0.25|Use input (10)|47|
|48|52|Climb right|1.60|0.25|Use input (10)|48|
|49|39|Climb (stationary)|1.00|0.25|Loop (3)|49|
|50|37|Reached top while climbing|1.00|0.12|Once (4)|0|
|51|15|Gliding|1.00|0.25|Loop (3)|51|
|52|16|Grabbing wall|1.00|0.25|Once (4)|46|
|53|17|Gliding -> fall|1.00|0.25|Once (4)|0|
|54|47|First punch|2.00|1.00|Once (4)|55|
|55|48|Second punch|2.00|1.00|Once (4)|56|
|56|49|Mega punch|1.00|0.25|Once (4)|57|
|57|82|Standing (unused id?)|1.00|0.25|Once (4)|58|
|58|82|Standing (unused id?)|1.00|0.25|Once (4)|0|
|59|82|Standing (unused id?)|1.00|1.00|Once (4)|60|
|60|82|Standing (unused id?)|1.00|1.00|Once (4)|61|
|61|82|Standing (unused id?)|1.00|0.25|Once (4)|62|
|62|82|Standing (unused id?)|1.00|0.25|Once (4)|63|
|63|82|Standing (unused id?)|1.50|0.25|Once (4)|0|
|64|50|Unknown|1.00|0.0625|Once (4)|0|
|65|82|Standing (unused id?)|1.00|0.0625|Once (4)|0|
|66|82|Standing (unused id?)|1.00|0.0625|Once (4)|0|
|67|82|Standing (unused id?)|1.00|0.0625|Once (4)|0|
|68|82|Standing (unused id?)|1.00|0.0625|Once (4)|0|
|69|82|Standing (unused id?)|1.00|0.0625|Once (4)|0|
|70|28|Picking up object|1.00|0.50|Once (4)|74|
|71|22|Running with object|1.00|0.50|Loop (3)|71|
|72|23|Braking with object|1.00|0.50|Once (4)|74|
|73|24|Turning after braking with object|1.00|0.50|Once (4)|74|
|74|25|Standing with object|0.00|0.50|Loop (3)|74|
|75|26|Walking with object|1.00|0.50|Loop (3)|75|
|76|4|Spring flight|1.00|0.25|Loop (3)|17|
|77|5|Spring flight -> spring fall transition|1.00|0.50|Once (4)|19|
|78|4|Spring flight|1.00|0.25|Loop (3)|17|
|79|5|Spring flight -> spring fall transition|1.00|0.50|Once (4)|19|
|80|6|Spring fall transition -> fall|1.00|0.25|Loop (3)|17|
|81|4|Spring flight|1.00|0.50|Once (4)|17|
|82|7|Spring fall -> landing on ground|1.00|0.50|Once (4)|17|
|83|82|Standing (unused id?)|0.50|0.50|Once (4)|9|
|84|74|Hanging from hook|0.50|0.50|Loop (3)|84|
|85|69|Pulling lever|1.00|0.50|Loop (3)|85|
|86|60|Holding lever|0.50|0.50|Loop (3)|86|
|87|12|Standing with object -> Shaking object|0.50|0.50|Once (4)|88|
|88|13|Shaking object|0.50|0.50|Loop (3)|88|
|89|14|Shaking object -> Standing with object|0.50|0.50|Once (4)|74|
|90|72|Push (start) again|1.00|0.50|Once (4)|91|
|91|73|Push (loop) again|1.00|0.50|Loop (3)|91|
|92|18|Jumping with object|1.00|0.50|Loop (3)|92|
|93|19|Jumping with object -> falling|1.00|0.50|Once (4)|94|
|94|20|Falling with object|1.00|0.50|Loop (3)|94|
|95|21|Landing with object|1.00|0.50|Once (4)|74|
|96|70|Throwing object in midair|1.00|0.50|Once (4)|0|
|97|71|Throwing object|1.00|0.50|Once (4)|0|
|98|70|Throwing object in midair (identical copy)|1.00|0.50|Once (4)|19|
|99|71|Throwing object (identical copy)|1.00|0.50|Once (4)|19|
|100|28|Putting down object|1.00|1.00|Reverse (6)|0|
|101|77|Climbing monkey bars|0.30|1.00|Manual (12)|101|
|102|76|Hanging from bars (Left arm in front)|0.25|0.25|Loop (3)|102|
|103|75|Hanging from bars (Right arm in front)|0.25|0.25|Loop (3)|103|
|104|27|Climbing ladder|0.50|1.00|Manual (12)|104|
|105|4|Spring flight|1.00|0.25|Loop (3)|105|
|106|82|Standing (unused id?)|1.00|0.25|Loop (3)|106|
|107|72|Grab rocket (start), same anim as holding start|1.00|0.12|Once (4)|108|
|108|73|Grab rocket (loop), same anim as holding loop|1.00|0.12|Loop (3)|108|
|109|54|Hold rocket horizontal|1.00|0.12|Loop (3)|109|
|110|53|Hold rocket vertical|1.00|0.12|Loop (3)|110|
|111|86|Begin petting Chao|1.00|1.00|Once (4)|112|
|112|87|Petting Chao|0.50|1.00|Loop (3)|112|
|113|88|Stop petting Chao|1.00|1.00|Once (4)|0|
|114|89|Whistle|1.00|1.00|Once (4)|0|

### Other animations
| CHRMODELS | Description |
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
|2|sonic.exe 0x3C5E874|Win stance|

## Tikal
Tikal is an actual character object just like Sonic or Tails, and as so it has basic abilities like moving or jumping. However, Tikal is not playable so the code for that ends up not used. See [[List of Character Event Animations]] for Tikal's event animations.

There are 8 AnimData entries located at 0x38F38F8, for 4 different animation. SA Tools splits them under `NPCs\Tikal\Anims`.

|Anim ID|SONIC.EXE|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|0x8F83F4|Standing|1.00|0.0625|Loop (3)|0|
|1|0x8FC8DC|Walk|3.40|0.25|Use input (10)|1|
|2|0x8FC8DC|Walk|1.40|0.25|Use input (10)|2|
|3|0x8FC8DC|Walk|1.00|0.25|Loop (3)|3|
|4|0x8FC8DC|Walk|1.00|0.12|Once (4)|5|
|5|0x8FC8DC|Walk|1.00|0.25|Loop (3)|5|
|6|0x8F46BC|Shake head|1.00|1.00|Once (4)|0|
|7|0x8F46BC|Shake head slow|1.00|0.25|Once (4)|0|
|8|0x900814|Death|0.90|1.00|Once (4)|0|

## Amy
There are 102 animation entry, for 80 different motions in CHRMODELS.

### Gameplay animations

Located at `0x3C54880`.

|Anim ID|DLL ID|Description|Speed|Transition|Type|NextAnim|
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
|9|70|Walk|3.40|0.25|Use input, slow (9)|9|
|10|44|Jog 1|1.40|0.25|Use input, slow (9)|10|
|11|45|Jog 2|1.00|0.25|Use input, slow (9)|11|
|12|46|Run|1.00|0.25|Use input, slow (9)|12|
|13|46|Run|1.00|0.25|Use input, slow (9)|13|
|14|4|Jump|0.20|0.25|Use input (10)|14|
|15|69|Stand (?)|0.70|0.25|Use input, slow (9)|15|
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
|34|27|Turn reel|1.00|0.25|Manual (12)|34|
|35|72|Start balancing|1.00|0.25|Once (4)|36|
|36|73|Balancing|0.80|0.25|Use input (10)|36|
|37|7|Drowning|0.50|1.00|Once -> stop (5)|37|
|38|8|Take barrel|1.00|1.00|Once (4)|39|
|39|9|Put barrel (on)|1.00|1.00|Once (4)|0|
|40|10|Walk in barrel|1.00|1.00|Loop (3)|40|
|41|9|Put barrel (off)|1.00|1.00|Manual (12)|41|
|42|29|Winning pose|0.50|1.00|Once -> stop (5)|42|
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
|72|21|Ladder (up & down in code)|0.50|1.00|Manual (12)|72|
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
|89|40|Hammer Spin Turn|1.00|0.25|Use input (10)|89|
|90|41|Hammer Spin Attack|1.00|0.25|Use input (10)|90|
|91|42|Hammer Spin Dizziness|0.50|0.25|Loop (3)|91|
|92|43|Walk with dizziness|3.00|0.25|Use input, slow (9)|92|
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
| CHRMODELS | Description |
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
|2|sonic.exe 0x3C5E87C|Win stance|

## Gamma

There are 91 animation entries for Gamma, with 78 different animations in CHRMODELS.DLL.

### Gameplay animations

Table located at `0x3C53FA8`.

|Anim ID|Motion ID|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|0|Stand|0.30|0.0625|Loop (3)|0|
|1|3|Walk 1|0.30|0.25|Use input, slow (9)|1|
|2|4|Walk 2|0.30|0.25|Use input, slow (9)|2|
|3|5|Stand -> wheel|0.30|0.25|Once (4)|5|
|4|6|Wheel mode|0.30|0.25|Use input, slow (9)|4|
|5|6|Wheel mode|0.30|0.12|Use input, slow (9)|5|
|6|14|Jumping|0.30|0.25|Loop (3)|6|
|7|15|Jump -> fall|0.30|0.12|Once (4)|8|
|8|16|Fall|0.30|0.25|Loop (3)|8|
|9|17|Land|0.30|0.25|Once (4)|0|
|10|0|Stand (?)|8.00|0.25|Once (4)|0|
|11|27|Push 1|3.00|0.12|Once (4)|12|
|12|28|Push 2|1.00|0.25|Loop (3)|12|
|13|57|Hurt|1.00|0.25|Once -> stop (5)|14|
|14|58|Stagger|1.00|0.25|Once (4)|0|
|15|0|Stand (?)|1.00|0.25|Loop (3)|15|
|16|0|Stand (?)|1.00|0.0625|Loop (3)|16|
|17|23|unused wheel spin|1.00|0.50|Once (4)|18|
|18|0|Stand (?)|1.00|0.0625|Once (4)|0|
|19|20|Turnaround|0.90|1.00|Once (4)|0|
|20|0|Stand (?)|1.00|0.0625|Loop (3)|20|
|21|38|Pick up object|1.00|0.50|Once (4)|25|
|22|40|Walk with object 1|1.00|0.50|Loop (3)|22|
|23|45|Hold object|1.00|1.00|Once (4)|25|
|24|44|Drive with object turnaround|1.00|0.50|Once (4)|55|
|25|45|Hold object (?)|0.10|0.0625|Loop (3)|25|
|26|39|Walk with object 2|1.00|0.50|Loop (3)|26|
|27|29|Pull|1.00|0.50|Loop (3)|27|
|28|26|Shake tree|0.50|0.50|Loop (3)|28|
|29|25|Grab (start)|1.00|0.50|Once (4)|30|
|30|26|Grabbed|0.00|0.50|Loop (3)|30|
|31|31|Jump with object|1.00|0.50|Loop (3)|31|
|32|32|Fall transition with object|1.00|0.50|Once (4)|33|
|33|33|Fall with object|1.00|0.50|Loop (3)|33|
|34|34|Land with object|1.00|0.50|Once (4)|25|
|35|46|Throw object far|1.00|0.50|Once (4)|0|
|36|47|Throw object|1.00|0.50|Once (4)|0|
|37|46|Throw object far (air)|1.00|0.50|Once (4)|8|
|38|47|Throw object (air)|1.00|0.50|Once (4)|8|
|39|38|Pick up object|1.00|0.50|Reverse (6)|0|
|40|13|Jump transition|1.00|0.25|Once (4)|6|
|41|30|Jump transition with object|1.00|0.25|Once (4)|31|
|42|1|Stand -> stance|0.50|0.17|Once (4)|43|
|43|2|Stance (holding rifle)|0.50|0.17|Once (4)|43|
|44|21|Stand -> water hover|1.50|0.25|Once (4)|46|
|45|22|Wheel mode -> Water hover|1.50|0.25|Once (4)|46|
|46|24|Water hover|1.00|1.00|Loop (3)|46|
|47|18|Wheel mode brake|1.00|0.25|Once (4)|5|
|48|48|Hover transition|1.00|0.25|Once (4)|49|
|49|49|Hover|1.00|0.25|Loop (3)|49|
|50|35|Hold -> Water hover hold|1.50|0.25|Once (4)|52|
|51|36|Wheel hold -> Water hover hold|1.00|0.25|Once (4)|52|
|52|37|Water hover hold|1.00|0.25|Loop (3)|52|
|53|40|Walk with object 1|0.50|0.25|Use input, slow (9)|53|
|54|41|Wheel hold transition (start)|0.80|0.25|Once (4)|55|
|55|42|Wheel drive with object|0.50|0.25|Use input, slow (9)|55|
|56|0|Stand (?)|1.00|0.0625|Reverse (6)|10|
|57|41|Wheel hold transition (end)|1.00|1.00|Reverse (6)|25|
|58|22|Water hover -> Wheel mode|1.50|0.25|Reverse (6)|5|
|59|35|Water hover hold -> Hold|1.50|0.25|Reverse (6)|55|
|60|19|Wheel mode turnaround|0.90|1.00|Once (4)|5|
|61|44|Wheel turnaround with object|1.00|1.00|Once (4)|57|
|62|51|Shoot (start)|1.00|0.25|Reverse (6)|63|
|63|51|Shoot (end)|1.00|0.25|Once (4)|62|
|64|52|Air shoot (start)|1.00|0.17|Reverse (6)|65|
|65|52|Air shoot (end)|1.00|0.25|Once (4)|64|
|66|53|Climb ladder|1.00|0.12|Manual (12)|66|
|67|77|Win|0.35|1.00|Once -> stop (5)|67|
|68|55|Win -> Stand|0.35|1.00|Once (4)|0|
|69|56|Death|1.00|0.25|Once -> stop (5)|69|
|70|0|Stand (?)|1.00|0.25|Once (4)|69|
|71|0|Stand (?)|1.00|0.25|Once (4)|69|
|72|sonic.exe 0x3C5D530|Bumper Car|1.00|0.25|Once -> stop (5)|72|
|73|59|Look around (start)|0.25|0.17|Once (4)|74|
|74|60|Look around|0.25|0.17|Once (4)|75|
|75|59|Look around (stop)|0.25|0.17|Reverse (6)|0|
|76|66|Turn top body back|0.50|0.17|Once (4)|77|
|77|67|Backward top body idle|0.50|0.17|Once (4)|77|
|78|68|Turn top body front|0.50|0.17|Once (4)|0|
|79|69|Pick up chao|0.50|0.17|Once (4)|80|
|80|70|Rocking chao|0.50|0.17|Once (4)|80|
|81|71|Put down chao|0.50|0.17|Once (4)|0|
|82|72|Shake chao (start)|0.50|0.17|Once (4)|83|
|83|73|Shake chao|0.50|0.17|Loop (3)|83|
|84|74|Shake chao (stop)|0.50|0.17|Once (4)|25|
|85|75|Talking to NPC|1.00|0.17|Loop (3)|85|
|86|76|Standing downward|1.00|0.17|Loop (3)|86|
|87|62|Pet chao (start)|1.00|1.00|Once (4)|88|
|88|63|Pet chao (loop)|0.50|1.00|Loop (3)|88|
|89|64|Pet chao (stop)|1.00|1.00|Once (4)|0|
|90|65|Whistle|1.00|1.00|Once (4)|0|

### Character Select
Table at `0x3C5FFB4`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 2|Holding weapon stance|
|1|sonic.exe 0x3C5E894|Fire up|
|2|sonic.exe 0x3C5E86C|Stance|

## Big

There are 105 animation entries for Big, with a total of 77 animations in CHRMODELS.DLL.

CHRMODELS.DLL entries 3, 26, 47, 49, 50, 51, 52, 53, 54, 71, 83, 84 and 85 are empty.

### Gameplay animations

Located at `0x3C556A0`, in code you can use `BigAnimData`. Big has a lot of unused entries inbetween some hold object animation, probably scrapped object animations like jump or spring since it uses the holding rock animations for that.

|Anim ID|DLL ID|Description|Speed|Transition Speed|Parameters|Next Anim ID|
|-|-|-|-|-|-|-|
|0|23|Stand|0.20|0.0625|Loop (3)|0|
|1|72|Look around (start)|0.20|0.0625|Once (4)|2|
|2|73|Look around|0.20|0.12|Once (4)|3|
|3|72|Look around (end)|0.20|0.12|Reverse (6)|0|
|4|81|Stand uphill|0.20|0.0625|Loop (3)|4|
|5|82|Stand downhill|0.20|0.0625|Loop (3)|5|
|6|14|Land|1.00|1.00|Once (4)|0|
|7|24|Walk 1|2.00|0.25|Use input, slow (9)|7|
|8|16|Walk 2|1.40|0.25|Use input, slow (9)|8|
|9|16|Walk 2 again|0.80|0.25|Use input, slow (9)|9|
|10|16|Walk 2 again|0.50|0.25|Use input, slow (9)|10|
|11|16|Walk 2 again|0.50|0.50|Use input, slow (9)|11|
|12|1|Spring flight|1.00|0.25|Loop (3)|12|
|13|2|Spring fall|1.00|0.12|Once (4)|14|
|14|13|Fall|1.00|0.25|Loop (3)|14|
|15|1|Spring flight again|1.00|0.25|Loop (3)|15|
|16|24|Walk 1 again|1.00|0.25|Once (4)|0|
|17|21|Grab|1.00|0.12|Once (4)|18|
|18|15|Push|0.30|0.25|Loop (3)|18|
|19|60|Hurt|1.00|1.00|Once -> stop (5)|19|
|20|61|Hurt recover|1.00|1.00|Once (4)|0|
|21|24|Walk 1 again (unused?)|1.00|0.0625|Loop (3)|21|
|22|24|Walk 1 again (unused?)|1.00|0.50|Once (4)|23|
|23|24|Walk 1 again (unused?)|1.00|0.0625|Once (4)|0|
|24|24|Walk 1 again (unused?)|0.90|1.00|Once (4)|0|
|25|24|Walk 1 again (unused?)|1.00|0.0625|Loop (3)|25|
|26|12|Grab rock|0.25|0.12|Once (4)|30|
|27|9|Walking with rock|0.60|0.12|Use input, slow (9)|27|
|28|10|Holding rock (start)|1.00|0.50|Once (4)|30|
|29|10|Holding rock (start)|1.00|0.50|Once (4)|30|
|30|10|Holding rock (loop)|0.25|0.0625|Loop (3)|30|
|31|11|Walking with rock 2|1.00|0.12|Use input, slow (9)|31|
|32|10|Holding rock again|1.00|0.50|Loop (3)|32|
|33|18|Pull|0.30|0.12|Loop (3)|33|
|34|17|Shake tree|0.50|0.12|Loop (3)|34|
|35|21|Grab (start)|1.00|0.25|Once (4)|36|
|36|22|Grab|0.25|0.50|Loop (3)|36|
|37|5|Hang|1.00|0.25|Loop (3)|37|
|38|6|Flight with rock|1.00|0.25|Once (4)|39|
|39|7|Fall with rock|1.00|0.25|Loop (3)|39|
|40|8|Land with rock|1.00|0.25|Once (4)|30|
|41|19|Throw rock|1.00|0.50|Once (4)|0|
|42|20|Put rock|1.00|0.50|Once (4)|0|
|43|19|Throw rock (air)|1.00|0.50|Once (4)|14|
|44|20|Put rock (air)|1.00|0.50|Once (4)|14|
|45|12|Hold rock (start)|0.25|1.00|Reverse (6)|0|
|46|25|Ladder|0.50|1.00|Manual (12)|46|
|47|28|Launched? Swimming?|0.30|1.00|Loop (3)|47|
|48|27|Win|0.50|0.50|Loop (3)|48|
|49|0|Rod attack|1.00|1.00|Once (4)|0|
|50|4|Fish start|1.00|1.00|Once -> stop (5)|0|
|51|4|Fishing|1.00|1.00|Manual (12)|0|
|52|29|Launch line (start)|1.00|1.00|Once -> stop (5)|53|
|53|30|Launch line > start fishing|1.00|1.00|Once (4)|50|
|54|30|Launch line > can't fish|1.00|1.00|Once (4)|0|
|55|31|Fishing, shake up|0.50|1.00|Once (4)|51|
|56|32|Fishing, shake left|0.50|1.00|Once (4)|51|
|57|33|Fishing, shake right|0.50|1.00|Once (4)|51|
|58|34|Fishing, go left|0.50|1.00|Once (4)|51|
|59|35|Fishing, go right|0.50|1.00|Once (4)|51|
|60|36|Caught fish|0.50|1.00|Loop (3)|60|
|61|37|Caught big fish|0.50|1.00|Loop (3)|61|
|62|38|Win|0.50|1.00|Loop (3)|62|
|63|57|Lost start|0.50|1.00|Once (4)|64|
|64|58|Lost|0.50|1.00|Loop (3)|0|
|65|59|Lost recover (unused?)|1.00|1.00|Loop (3)|0|
|66|55|Launch line while floating (start)|0.50|1.00|Once -> stop (5)|67|
|67|56|Launch line while floating  (end)|0.50|1.00|Once -> stop (5)|92|
|68|56|Fishing on water|0.50|1.00|Manual (12)|92|
|69|39|Fishing on water, shake up|0.50|0.12|Once (4)|68|
|70|40|Fishing on water, shake left|0.50|0.12|Once (4)|68|
|71|41|Fishing on water, shake right|0.50|0.12|Once (4)|68|
|72|42|Fishing on water, go left|0.50|0.12|Once (4)|68|
|73|43|Fishing on water, go right|0.50|0.12|Once (4)|68|
|74|44|Hold object|0.30|0.0625|Loop (3)|74|
|75|45|Walk with object|1.00|0.12|Use input, slow (9)|75|
|76|46|Walk with object 2|0.60|0.12|Use input, slow (9)|76|
|77|None|Unused|1.00|1.00|Loop (3)|0|
|78|48|Pick up object|0.25|0.12|Once (4)|74|
|79|None|Unused|1.00|1.00|Loop (3)|0|
|80|48|Put down object|0.25|1.00|Reverse (6)|0|
|81|None|Unused|1.00|1.00|Loop (3)|0|
|82|None|Unused|1.00|1.00|Loop (3)|0|
|83|None|Unused|1.00|1.00|Loop (3)|0|
|84|None|Unused|1.00|1.00|Loop (3)|0|
|85|None|Unused|1.00|1.00|Loop (3)|0|
|86|64|Start swimming|0.50|0.12|Once (4)|87|
|87|67|Swimming on water|0.50|1.00|Loop (3)|87|
|88|65|Float -> Dive|1.00|0.12|Once (4)|89|
|89|66|Diving|0.30|1.00|Loop (3)|89|
|90|68|Diving -> swim up|1.00|0.12|Once (4)|91|
|91|69|Swim up|0.30|1.00|Loop (3)|91|
|92|70|Float on water|0.30|0.0625|Loop (3)|92|
|93|74|Shake object (start)|0.50|0.50|Once (4)|94|
|94|75|Shake object (loop)|0.50|0.50|Loop (3)|94|
|95|76|Shake object (stop)|0.50|0.50|Once (4)|74|
|96|sonic.exe 0x3C5D520|Bumper Car|0.30|0.25|Once -> stop (5)|96|
|97|63|Dive -> Touched seabed|1.00|1.00|Once (4)|0|
|98|77|Drown|0.50|1.00|Once -> stop (5)|98|
|99|60|Hurt again?|1.00|1.00|Once -> stop (5)|99|
|100|62|Death|1.00|1.00|Once -> stop (5)|100|
|101|86|Pet chao (start)|1.00|1.00|Once (4)|102|
|102|87|Pet chao (loop)|0.50|1.00|Loop (3)|102|
|103|88|Pet chao (stop)|1.00|1.00|Once (4)|0|
|104|89|Whistle|1.00|1.00|Once (4)|0|

### Other animations

| CHRMODELS | Description |
|-|-|
|78|Bumping stomach (start)|
|79|Bumping stomach (loop)|
|80|Bumping stomach (stop)|

### Character Select
Table at `0x3C5FFC4`.

| ID | Location | Description |
|-|-|-|
|0|CHRMODELS 16|Walk|
|1|CHRMODELS 29|Launch line (start)|
|2|CHRMODELS 30|Launch line (end)|
|3|sonic.exe 0x3C5E87C|Fishing stance|

## Properties
Here is the list of animation properties with more details than in the tables above. <br>Exceeding 12 will crash the game when the animation is called.

| ID | Description |
|-|-|
|0|Always the first frame|
|1|Always the first frame|
|2|Skip animation, puts the player in its default pose|
|3|Loop animation|
|4|Play once, smooth transition|
|5|Play once, then stop at last frame|
|6|Play reverse from last frame|
|7|Play reverse from last frame then stop at first frame|
|8|Play once, hard transition|
|9|Directional input (slow)|
|10|Directional input (normal)|
|11|Directional input (fast)|
|12|Manually controlled in code (first frame otherwise)|